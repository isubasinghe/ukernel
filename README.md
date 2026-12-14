# ukernel

A small RISC-V kernel, written for fun.

TODO: interrupts, timers, IPC fast path, memory manager, multicore, UMP.

## Initramfs

```sh
make initramfs                    # build/initramfs.cpio (newc)
python3 tests/initramfs-build.py
```

- `initramfsCrates` in `Config.hs` lists the userspace crates. The default is empty.
- Each crate must be a freestanding `no_std` executable.
- Tools: GHC with `shake`, GNU cpio, Cargo.
- Target: `riscv64imac-unknown-none-elf`. Trap entry does not save floating-point state.
- Cargo does not load a crate-local `.cargo/config.toml`. Use `cargoExtraArgs`.
- The kernel does not load the archive yet.

## U-Boot image

```sh
make boot-config                  # boot.its, boot.cmd
make uboot                        # build/uboot/boot.itb, boot.scr
make image                        # build/ukernel.img
python3 tests/boot-image-build.py
```

- `bootImage` in `Config.hs` sets the ELF, DTB, addresses, and partitions. The defaults are for QEMU.
- Tools: `llvm-objcopy`, `mkimage`, `dtc`, `dd`, `sfdisk`, `mkfs.ext2`.
- Packaging does not build the kernel. Build `os.elf` with `make all`.
- The Rust target and the toolchain are not compatible at this time.
- The ELF addresses must agree with `kernelLoad` and `kernelEntry`.
- `ukernel.img` is a raw MBR disk image with one ext2 partition. It contains no firmware.
- The kernel does not read the DTB or the initramfs yet. Thus `supervisorBootReady = False` stops `boot.scr`.
- There is no proof yet that the kernel boots through U-Boot.

## Startup

`_start` reads `mstatus` to find the entry mode. Then it calls `kmain(hart_id, dtb_address, entry_mode)`.

- M-mode (`entry_mode` 3): all harts except hart 0 park.
- S-mode (`entry_mode` 1): the read traps and startup skips the machine setup.
- The S-mode probe needs firmware that sends the illegal-instruction exception to S-mode. OpenSBI does this. With other firmware, enter at `_start_s`.
- In S-mode, firmware must start only one hart.
- For OpenSBI, link with `--defsym=KERNEL_BASE=0x80200000` before `-T`. The default is `0x80000000`.

```sh
tests/supervisor-smoke.sh
```
