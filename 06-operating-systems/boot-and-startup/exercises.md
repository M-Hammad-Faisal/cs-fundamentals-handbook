# Boot and Startup: Exercises

These problems go with the [Boot and Startup lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import struct

SECTOR = 512

def build_mbr(partitions, boot_code=b""):
    """partitions: list of (bootable, type_code, first_lba, sector_count), at most 4."""
    code = boot_code.ljust(446, b"\x00")
    table = b""
    for bootable, ptype, lba, count in partitions:
        # status, CHS start (3 bytes, unused), type, CHS end (3 bytes, unused), LBA start, sector count
        table += struct.pack("<B3sB3sII", 0x80 if bootable else 0, b"\x00\x00\x00", ptype, b"\x00\x00\x00", lba, count)
    table = table.ljust(64, b"\x00")
    return code + table + b"\x55\xAA"

def parse_mbr(sector):
    if len(sector) != SECTOR or sector[510:512] != b"\x55\xAA":
        raise ValueError("not a valid MBR (missing 0x55AA signature)")
    names = {0x83: "Linux", 0x82: "Linux swap", 0x07: "NTFS/exFAT", 0x0B: "FAT32", 0x0C: "FAT32 (LBA)", 0xEE: "GPT protective", 0x00: "empty"}
    entries = []
    for i in range(4):
        status, _, ptype, _, lba, count = struct.unpack("<B3sB3sII", sector[446 + i * 16: 446 + (i + 1) * 16])
        if ptype:
            entries.append({"index": i + 1, "bootable": status == 0x80, "type": names.get(ptype, hex(ptype)),
                            "start_sector": lba, "sectors": count, "size_mib": count * SECTOR / 2**20})
    return entries

UNITS = {                                                   # unit -> units it must wait for
    "local-fs.target": [],
    "network.target": ["local-fs.target"],
    "sshd.service": ["network.target"],
    "database.service": ["local-fs.target", "network.target"],
    "webapp.service": ["database.service", "network.target"],
    "multi-user.target": ["sshd.service", "webapp.service"],
}

def startup_waves(units):
    """Group units into parallel 'waves': everything in a wave can start together."""
    waiting = {u: set(deps) for u, deps in units.items()}
    started, waves = set(), []
    while waiting:
        ready = sorted(u for u, deps in waiting.items() if deps <= started)
        if not ready:
            raise ValueError("dependency cycle: boot would hang")
        waves.append(ready)
        started.update(ready)
        for u in ready:
            del waiting[u]
    return waves
```

</details>

## Problems

1. How many bytes of the MBR hold the partition table, and how many entries fit? Why does the table end with `55 AA`?
2. Build an MBR with one bootable FAT32-LBA partition (type `0x0C`) starting at sector 2048 with 1,048,576 sectors, then parse it and report its size in MiB.
3. How large can a partition be if its sector count is a 32-bit number and the sector size is 512 bytes? What about 4096-byte sectors?
4. Why does GPT store a backup header at the end of the disk?
5. Give the boot order of services for `UNITS` if `sshd.service` also required `database.service`.
6. What is the difference between Secure Boot and measured boot?
7. A VM boots straight to a shell, with no bootloader menu. Name two reasons that can be true.
8. Why can the kernel not simply mount the root file system without an initramfs on some systems?

<details>
<summary>Solutions</summary>

1. 64 bytes, four 16-byte entries. The two-byte signature `0x55AA` marks a sector as bootable: BIOS refuses to run a first sector without it, a cheap sanity check against random data.
2. ```python
   one = build_mbr([(True, 0x0C, 2048, 1_048_576)])
   print(parse_mbr(one))
   # [{'index': 1, 'bootable': True, 'type': 'FAT32 (LBA)', 'start_sector': 2048, 'sectors': 1048576, 'size_mib': 512.0}]
   ```
3. `2^32 * 512` bytes is 2 TiB; with 4096-byte sectors it is 16 TiB.
4. If the primary header or table at the start of the disk is damaged, the firmware or tools can restore from the backup copy and the checksums tell them which copy is good.
5. Wave 4 would hold `sshd.service` together with `webapp.service`, after `database.service` (wave 3):
   ```python
   units2 = dict(UNITS); units2["sshd.service"] = ["network.target", "database.service"]
   for i, wave in enumerate(startup_waves(units2), 1): print(i, wave)
   # 1 ['local-fs.target']
   # 2 ['network.target']
   # 3 ['database.service']
   # 4 ['sshd.service', 'webapp.service']
   # 5 ['multi-user.target']
   ```
6. Secure Boot **prevents** unsigned or tampered code from running by verifying signatures at each stage; measured boot **records** hashes of each stage into the TPM so a later check (disk-key release, remote attestation) can detect what ran.
7. The VM may use **direct kernel boot** (the hypervisor loads the kernel and initramfs itself and skips firmware and bootloader), or the bootloader's menu timeout is 0 / hidden. Containers skip booting entirely.
8. The drivers and tools needed to reach the root disk (a storage controller, RAID, LVM, encryption) may live *on* that disk; the initramfs, loaded into RAM by the bootloader, carries them so the kernel can reach the real root file system.

</details>

### Init Systems and Service Supervision

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from graphlib import TopologicalSorter, CycleError
import signal, subprocess, sys
import signal, sys, time
import signal, time
import time

UNITS = {                      # name: (requires, wants, after)
    "network": ([], [], []),
    "database": (["network"], [], ["network"]),
    "metrics": ([], [], []),
    "webapp": (["database"], ["metrics"], ["database", "metrics"]),
}

def boot(units, broken=()):
    """Start every unit in waves. A unit is skipped if something it Requires (and is ordered after) is not running."""
    sorter = TopologicalSorter({name: set(u[2]) for name, u in units.items()})
    sorter.prepare()
    state, waves = {}, []
    while sorter.is_active():
        ready = sorted(sorter.get_ready())
        waves.append(ready)
        for name in ready:
            requires, _, after = units[name]
            missing = [r for r in requires if r in after and state.get(r) != "running"]
            if missing:
                state[name] = "skipped"
            else:
                state[name] = "failed" if name in broken else "running"
            sorter.done(name)
    return waves, state

waves, state = boot(UNITS)
# [['metrics', 'network'], ['database'], ['webapp']]
# {'metrics': 'running', 'network': 'running', 'database': 'running', 'webapp': 'running'}

for broken in ("metrics", "network"):
    _, state = boot(UNITS, broken={broken})
    print(broken, "->", dict(sorted(state.items())))
# metrics -> {'database': 'running', 'metrics': 'failed', 'network': 'running', 'webapp': 'running'}
# network -> {'database': 'skipped', 'metrics': 'running', 'network': 'failed', 'webapp': 'skipped'}

try:
    boot({"a": ([], [], ["b"]), "b": ([], [], ["a"])})
except CycleError as error:
    print("cycle among:", sorted(set(error.args[1])))
# cycle among: ['a', 'b']

POLITE = '''
def finish(signum, frame):
    print("flushing and closing", flush=True)
    sys.exit(0)
signal.signal(signal.SIGTERM, finish)
while True:
    time.sleep(0.05)
'''
STUBBORN = '''
signal.signal(signal.SIGTERM, signal.SIG_IGN)
while True:
    time.sleep(0.05)
'''
DEFAULT = '''
while True:
    time.sleep(0.05)
'''

def stop(code, grace=1.0):
    child = subprocess.Popen([sys.executable, "-c", code], stdout=subprocess.PIPE, text=True)
    child.stdout.readline()                        # wait until the child says "ready"
    child.send_signal(signal.SIGTERM)
    try:
        rest, _ = child.communicate(timeout=grace)
        killed = False
    except subprocess.TimeoutExpired:
        child.kill()                               # SIGKILL
        rest, _ = child.communicate()
        killed = True
    return child.returncode, killed, rest.strip()

# (0, False, 'flushing and closing')
# (-15, False, '')
# (-9, True, '')

stopping = False

def request_stop(signum, frame):
    global stopping
    stopping = True                                # do almost nothing inside a handler

def work(jobs, stop_after):
    global stopping
    stopping, done = False, []
    for job in jobs:
        if stopping:
            break
        if job == stop_after:
            request_stop(signal.SIGTERM, None)     # stands in for a signal arriving mid-job
        done.append(job)                           # the current job still completes
    return done

# [1, 2, 3]

def supervise(exit_codes, policy="on-failure", base_delay=1, max_delay=8, limit=5):
    """exit_codes: how each successive run ends. Returns a log of (start_time, exit_code)."""
    clock, delay, log = 0, base_delay, []
    for starts, code in enumerate(exit_codes, 1):
        log.append((clock, code))
        if policy == "no" or (policy == "on-failure" and code == 0):
            return log, "stopped"
        if starts == limit:
            return log, "gave up"
        clock += delay
        delay = min(delay * 2, max_delay)
    return log, "running"

# ([(0, 1), (1, 1), (3, 0)], 'stopped')
# ([(0, 1), (1, 1), (3, 1), (7, 1), (15, 1)], 'gave up')
# running stopped

def first_request(app_waits_for, launched_at=0, ready_after=5):
    db_ready = launched_at + ready_after
    app_start = launched_at if app_waits_for == "launched" else db_ready
    return "ok" if app_start >= db_ready else "connection refused"

order = [name for wave in boot(UNITS)[0] for name in wave]
# start: ['metrics', 'network', 'database', 'webapp']
# stop:  ['webapp', 'database', 'network', 'metrics']
```

</details>

1. Add a `proxy` unit that requires and is ordered after `webapp`. Print the waves.
2. With `proxy` added, break `database`. Which units are skipped?
3. A unit has `Requires=db` but no `After=db`. In the `boot` model, what happens if `db` is broken, and why?
4. How would the shell report a process killed by `SIGKILL`? And by `SIGTERM`?
5. Use `supervise` with `base_delay=2`, `max_delay=5`, `limit=4` on a service that always fails. When does each start happen?
6. A service exits with code 0 when its work is finished. Which restart policy would you choose, and what goes wrong with `always`?

<details>
<summary>Solutions</summary>

1. ```python
   more = dict(UNITS, proxy=(["webapp"], [], ["webapp"]))
   print(boot(more)[0])   # [['metrics', 'network'], ['database'], ['webapp'], ['proxy']]
   ```
2. ```python
   print(sorted(n for n, s in boot(more, broken={"database"})[1].items() if s == "skipped"))   # ['proxy', 'webapp']
   ```
3. ```python
   loose = {"db": ([], [], []), "app": (["db"], [], [])}
   print(boot(loose, broken={"db"}))   # ([['app', 'db']], {'app': 'running', 'db': 'failed'})
   ```
   They start together, so the model cannot know `db` will fail when it starts `app`. Ordering is what makes the requirement check possible.
4. `137` (128 + 9) and `143` (128 + 15).
5. ```python
   print(supervise([1] * 9, base_delay=2, max_delay=5, limit=4))   # ([(0, 1), (2, 1), (6, 1), (11, 1)], 'gave up')
   ```
6. `on-failure` (or `no`). With `always` the finished job is started again, repeating its work.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Boot Process and Bootloaders](01-boot-process-and-bootloaders.md) · [Init Systems and Service Supervision](02-init-systems-and-service-supervision.md)
