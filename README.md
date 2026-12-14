# ukernel

A small RISC-V kernel, written for fun. The first version was for x86_64.

## TODO

- Interrupts
- Timers
- Fast path for local IPC
- Memory manager
- Multicore support
- UMP

## Initramfs

`initramfsCrates` in `Config.hs` lists the userspace crates to include:

```haskell
initramfsCrates =
    [ Crate { manifest = "userspace/init/Cargo.toml"
            , binary = "init"
            , destination = "sbin/init"
            , features = []
            }
    ]
```

```sh
make initramfs                    # or: runghc Shakefile.hs initramfs
python3 tests/initramfs-build.py  # test
```

Output: `build/initramfs.cpio`, a newc CPIO archive that is not compressed.

- Tools: GHC with `shake`, GNU cpio, Cargo.
- The list is empty by default. An empty list gives a valid empty archive.
- Each crate must be a freestanding `no_std` executable with its own entry point and linker setup.
- `cargoTarget` defaults to `riscv64imac-unknown-none-elf`. Trap entry does not save floating-point state.
- `cargoToolchain = Nothing` uses the active rustup toolchain.
- Cargo runs outside the repository. Cargo does not load a crate-local `.cargo/config.toml`. Put Cargo options in `cargoExtraArgs`.
- Do not set the target, target directory, profile, or binary in `cargoExtraArgs`.
- The build does not load the archive and does not start a program.

## U-Boot bundle and disk image

`bootImage` in `Config.hs` sets the kernel ELF, DTB, load and entry addresses, boot device, and partitions. The defaults are a packaging template for QEMU. They are not a port to a physical board.

```sh
make boot-config                  # boot.its and boot.cmd, no kernel necessary
make uboot                        # package os.elf, initramfs, and DTB
make image                        # also build/ukernel.img
python3 tests/boot-image-build.py # test the package format only
```

- Tools: `llvm-objcopy`, `mkimage`, `dtc`, GNU `dd`, `sfdisk`, `mkfs.ext2`.
- The test also uses Clang/LLD, `dumpimage`, `fdtget`, `debugfs`, `e2fsck`.
- Packaging does not build the kernel. Build `os.elf` with `make all`, or set a different ELF in `Config.hs`.
- The linked addresses of the ELF must agree with `kernelLoad` and `kernelEntry`.
- The Rust target and the toolchain are not compatible at this time. Correct this before you build the kernel.

```text
build/uboot/
    kernel.bin   raw kernel bytes
    board.dtb
    boot.its     FIT source: kernel, ramdisk, DTB, each with SHA-256
    boot.itb     FIT bundle
    boot.cmd     U-Boot script source
    boot.scr     U-Boot script
build/ukernel.img
    MBR, 1 MiB reserved prefix (no firmware)
    partition 1: ext2, 64 MiB, label UKERNEL
        /boot/boot.itb, /boot/boot.scr, /boot/boot.cmd
```

`ukernel.img` is a raw disk image. It is not an ISO, an EFI image, or a BootROM image. The build does not flash devices, does not mount filesystems, and does not use root.

U-Boot must have ext2, FIT/`bootm`, SHA-256, and script support. If U-Boot does not find the script, load it manually:

```text
load virtio 0:1 ${scriptaddr} /boot/boot.scr
source ${scriptaddr}
```

### Boot handoff (not complete)

The FIT uses `os = "linux"` to select the Linux boot protocol of U-Boot. The payload is not Linux.

Planned handoff from S-mode U-Boot/OpenSBI:

- `a0` is the hart ID.
- `a1` is the DTB address.
- `/chosen` gives the initramfs location in `linux,initrd-start` and `linux,initrd-end`.

The kernel does not read the DTB or the initramfs yet. Thus `supervisorBootReady = False` stops `boot.scr` with a message. Set it to `True` only after the handoff is complete and the load and entry addresses are correct. A direct `bootm` command bypasses this check.

A physical board also needs the correct DTB, RAM addresses, boot device, and firmware. There is no proof yet that the kernel boots through U-Boot.

References: [U-Boot FIT format](https://docs.u-boot.org/en/latest/usage/fit/source_file_format.html), [RISC-V handoff](https://docs.u-boot.org/en/latest/arch/riscv.html).

## M-mode and S-mode startup

`_start` reads `mstatus` to find the entry mode.

- M-mode: the read succeeds. Machine initialization runs. All harts except hart 0 park.
- S-mode: the read traps to a temporary supervisor vector. Startup skips the machine CSR, PMP, and delegation setup.
- The S-mode probe needs firmware that sends the illegal-instruction exception to S-mode. OpenSBI does this. With other firmware, enter at `_start_s`.
- In S-mode, firmware must start only one hart. There is no SMP startup.
- U-mode entry and entry with address translation on are not supported.

The two paths set up BSS, the stacks, and `stvec`. Then they call `kmain(hart_id, dtb_address, entry_mode)`. `entry_mode` is 3 for M-mode and 1 for S-mode. Supervisor interrupts and floating point stay off.

For OpenSBI, link the kernel outside the firmware RAM. Put `--defsym=KERNEL_BASE=0x80200000` before `-T` in the linker arguments. The default is `0x80000000`, for QEMU `-bios none`. Set `kernelLoad` and `kernelEntry` to the same address.

```sh
tests/supervisor-smoke.sh   # M-mode, S-mode through OpenSBI, and _start_s
```
