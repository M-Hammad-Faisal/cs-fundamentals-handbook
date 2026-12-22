# Boot and Startup

What happens between pressing the power button and a login prompt, and how the services that follow are started, watched and stopped.

## Detailed lessons

- [The boot process and bootloaders](01-boot-process-and-bootloaders.md): firmware (BIOS/UEFI), MBR and GPT, bootloaders, the kernel and initramfs, systemd, Secure Boot, troubleshooting
- [Init systems and service supervision](02-init-systems-and-service-supervision.md): ordering and requirements, signals, restarts, readiness and shutdown

The rest of this page is the concept overview and quick reference.

## 1. The problem

A CPU can only run instructions that are in memory, and RAM is empty at power-on. So a tiny program stored on the motherboard must load a bigger one, which loads a bigger one still, until the whole operating system is running. This is **bootstrapping**, shortened to "booting".

Analogy: a relay race. Each runner only has to carry the baton far enough to hand it to the next, stronger runner.

## 2. The four stages

```text
power on -> firmware -> bootloader -> kernel (+ initramfs) -> init (PID 1) -> services -> login
```

| Stage | Where it lives | Its one job |
|-------|----------------|-------------|
| Firmware (BIOS or UEFI) | chip on the motherboard | test the hardware, find something bootable |
| Bootloader | disk | choose an OS, copy the kernel and initramfs into RAM |
| Kernel | loaded from disk | set up memory, drivers and scheduling; mount the root file system |
| Init | root file system | start every other program |

## 3. Firmware and disks

The firmware runs a **power-on self-test**, then looks for a boot program.

| | BIOS (legacy) | UEFI (modern) |
|---|---------------|---------------|
| Finds the bootloader | first 512-byte sector (the MBR) | a file on the EFI System Partition |
| Partition table | MBR: 4 primary partitions, about 2 TiB | GPT: 128 partitions by default, far larger disks, backup copy |
| Signature checks | none | Secure Boot |

## 4. Kernel and initramfs

The kernel may not yet be able to read the disk it needs: the driver, RAID or decryption tool could be on that very disk. The **initramfs** is a small temporary file system loaded into RAM with the kernel. It contains just enough to find and unlock the real root, then hands over.

## 5. Init and services

The kernel starts one user program, **PID 1**. On most Linux distributions this is **systemd**. It starts services in parallel where their ordering allows, which is a topological sort:

```python
from graphlib import TopologicalSorter

after = {"network": [], "database": ["network"], "ssh": ["network"], "webapp": ["database"]}
sorter = TopologicalSorter(after)
sorter.prepare()
waves = []
while sorter.is_active():
    ready = sorted(sorter.get_ready())
    waves.append(ready)
    sorter.done(*ready)
print(waves)   # [['network'], ['database', 'ssh'], ['webapp']]
```

Ordering ("start me after X") and requirement ("I need X") are separate settings. See [lesson 2](02-init-systems-and-service-supervision.md).

A small unit file says what to run and how it relates to other units (reference):

```ini
[Unit]
Requires=postgresql.service
After=postgresql.service

[Service]
ExecStart=/usr/local/bin/myapp
Restart=on-failure
```

## 6. Running and stopping services

| Idea | Meaning |
|------|---------|
| Supervision | notice when a service exits and apply a restart policy |
| Backoff and start limit | do not restart a broken service endlessly |
| Readiness | "launched" is not the same as "able to serve" |
| Graceful stop | `SIGTERM`, wait, then `SIGKILL` |
| Shutdown | stop in the reverse of the start order, then unmount and power off |

A program asked to stop can catch `SIGTERM` and tidy up. It cannot catch `SIGKILL`, so anything it had not saved is lost.

```python
def backoff(failures, first=1, cap=30):
    return [min(first * 2 ** n, cap) for n in range(failures)]

print(backoff(7))   # [1, 2, 4, 8, 16, 30, 30]
```

The delays grow so that a broken service does not spin, and the cap keeps recovery reasonably quick.

## 7. Trusting what booted

If someone replaces the bootloader, their code runs before the operating system and any antivirus.

- **Secure Boot** checks a signature before running each stage and **refuses** what is not trusted.
- **Measured boot** hashes each stage into a security chip (the TPM) so that changes can be **detected** later.

```python
import hashlib

def chain(stages):
    value = bytes(32)
    for stage in stages:
        value = hashlib.sha256(value + hashlib.sha256(stage).digest()).digest()
    return value

good = chain([b"loader", b"kernel"])
print(chain([b"loader", b"kernel"]) == good)     # True
print(chain([b"loader", b"kernel!"]) == good)    # False
print(chain([b"kernel", b"loader"]) == good)     # False
```

## 8. When it will not boot

Ask: which stage was the last to succeed?

| What you see | Look at |
|--------------|---------|
| Nothing, or beeps | firmware and hardware |
| "No bootable device" | boot order, bootloader, EFI System Partition |
| `grub rescue>` | bootloader configuration or partitions |
| "unable to mount root fs" | `root=` setting, initramfs drivers |
| Slow or stuck after the kernel | services: `systemd-analyze blame`, `journalctl -b` |

## 9. Where you meet this

- Installing or dual-booting an operating system.
- A server that does not come back after an update or reboot.
- Cloud machines, which boot the same way on virtual hardware and then run first-boot setup.
- Containers, which **do not boot**: they start a process on a kernel that is already running ([containers](../containers/README.md)).

## 10. Common mistakes

- Thinking the operating system starts the computer: firmware and bootloader run first.
- Mixing BIOS/MBR and UEFI/GPT repair steps.
- Deleting the EFI System Partition.
- Forgetting to regenerate the initramfs after changing storage or encryption.
- Writing a requirement without an ordering and expecting one service to wait for another.
- Ignoring `SIGTERM` in a service, so every stop ends in a kill.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to [operating systems](../README.md).
