# Boot and Startup: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What does the firmware do? | Power-on self-test, then find a boot device (BIOS or UEFI) |
| What does the bootloader do? | Picks an OS and loads the kernel and initramfs (GRUB, Windows Boot Manager, systemd-boot) |
| What does the kernel set up? | Memory, drivers, scheduler, root file system (Linux, NT, XNU) |
| What is PID 1? | The init system, which starts services in dependency order (systemd, launchd) |
| Why is there an initramfs? | It holds the drivers and tools needed to reach the real root file system |
| MBR vs GPT? | MBR: 4 primary partitions, about 2 TiB; GPT: many partitions, huge disks, checksums and a backup |
| Secure Boot vs measured boot? | Secure Boot blocks untrusted code; measured boot records what ran |
| Ordering vs requirement? | `After=` sets the order; `Requires=` says the other unit is needed |
| How is a service stopped? | `SIGTERM`, a grace period, then `SIGKILL` |

## Pitfalls

- Overwriting the MBR or EFI partition, or editing the bootloader without a rescue plan.
- Mixing up BIOS/MBR and UEFI/GPT layouts; Secure Boot rejecting an unsigned kernel or module.
- Blaming the kernel when the initramfs cannot find the root device (wrong UUID).
- Service units with missing dependencies or ordering.
- Not reading `journalctl -b` and `dmesg` first.
- Writing `Requires=` and expecting it to order the start: add `After=` as well.
- Treating "the process started" as "the service is ready".
- Ignoring `SIGTERM`, so every deploy waits the full timeout and then kills mid-request.

## Self-check

- **List the stages from power-on to a login prompt.** Firmware (POST, find boot device), bootloader, kernel (and initramfs), init/service manager (PID 1), services and login.
- **What is in the first 512 bytes of a BIOS boot disk?** The MBR: 446 bytes of boot code, a 64-byte table of four partition entries and the 2-byte `55 AA` signature.
- **How do UEFI and GPT differ from BIOS and MBR?** UEFI runs 32/64-bit firmware that reads files from a FAT32 EFI System Partition and supports Secure Boot; GPT supports disks over 2 TiB, up to 128 partitions, checksums and a backup table; BIOS runs the 512-byte MBR code and MBR is limited to 2 TiB and four primary partitions.
- **What is the initramfs for?** A small temporary root file system in RAM containing the drivers and scripts needed to find, unlock and mount the real root file system.
- **What does PID 1 do, and how does systemd start things faster than sequential scripts?** It is the first user process; it starts all services and adopts orphans. systemd builds a dependency graph and starts independent units in parallel.
- **How does measured boot detect a tampered bootloader?** Each stage's hash is folded into a TPM register with `H(old || H(component))`; changing any component (or the order) changes the final value, which no longer matches the expected fingerprint.
- **What are the four jobs of an init system?** Start services in order, supervise and restart them, collect their logs, stop them at shutdown.
- **What is the difference between `Requires=` and `After=`?** `Requires=` says the other unit must be started too; `After=` says only that it must be started first.
- **Which signal cannot be caught?** `SIGKILL` (also `SIGSTOP`).
- **What is the usual stop sequence?** `SIGTERM`, wait a grace period, then `SIGKILL`.
- **Why use backoff and a start limit?** To stop a broken service from crash looping: wasting CPU and flooding logs.
- **Why is "started" different from "ready"?** A launched process may still be loading and unable to serve requests.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Boot Process and Bootloaders](01-boot-process-and-bootloaders.md) · [Init Systems and Service Supervision](02-init-systems-and-service-supervision.md)
