# Init Systems and Service Supervision

**Prerequisites:** [the boot process](01-boot-process-and-bootloaders.md), [processes in practice](../processes-threads/01-processes-in-practice.md), [graph algorithms](../../02-data-structures/graphs/02-graph-algorithms.md). **You will learn:** what **PID 1** does after the kernel hands over; the difference between **requiring** a service and **ordering** after it; how **signals** ask a program to stop and what happens when it does not; how a **supervisor** restarts crashed services without looping for ever; and why "started" is not the same as "ready".

## 1. In plain words

Think of a restaurant manager opening for the day. The ovens must be on before the chef starts, the chef must be in before the doors open, the bar can be set up at the same time, and if the dishwasher walks out mid-shift somebody has to replace them. At closing time the order reverses: doors first, ovens last.

An **init system** is that manager. It is the first program the kernel starts (**PID 1**), and it:

1. starts services in a sensible **order**, in parallel where it can;
2. **supervises** them: notices when one exits and decides whether to restart it;
3. **collects their output** into logs;
4. **stops** them cleanly at shutdown.

A **service** (or **daemon**) is just a long-running background process: a web server, a database, a log collector.

## 2. Two questions: "do I need it?" and "must it go first?"

A common confusion is that "depends on" means one thing. In systemd it is two separate settings:

| Setting | Question it answers | If the other unit fails |
|---------|---------------------|-------------------------|
| `Wants=X` | please also start X | carry on anyway |
| `Requires=X` | X must be started too | do not start me (when also ordered after X) |
| `After=X` | if both are starting, start me after X | nothing: ordering only |

`Requires=` without `After=` starts both **at the same time**. Here is a small model of those rules. `graphlib` in the standard library does the [topological sorting](../../02-data-structures/graphs/02-graph-algorithms.md).

```python
from graphlib import TopologicalSorter, CycleError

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
print(waves)
# [['metrics', 'network'], ['database'], ['webapp']]
print(state)
# {'metrics': 'running', 'network': 'running', 'database': 'running', 'webapp': 'running'}
```

Now break things. `metrics` is only wanted, `database` is required:

```python
for broken in ("metrics", "network"):
    _, state = boot(UNITS, broken={broken})
    print(broken, "->", dict(sorted(state.items())))
# metrics -> {'database': 'running', 'metrics': 'failed', 'network': 'running', 'webapp': 'running'}
# network -> {'database': 'skipped', 'metrics': 'running', 'network': 'failed', 'webapp': 'skipped'}
```

A broken optional service does no harm; a broken required one takes its dependants with it. And a **cycle** (A after B, B after A) has no valid order at all:

```python
try:
    boot({"a": ([], [], ["b"]), "b": ([], [], ["a"])})
except CycleError as error:
    print("cycle among:", sorted(set(error.args[1])))
# cycle among: ['a', 'b']
```

Real systemd does not hang here: it reports the cycle and breaks it by dropping one start job, so a unit silently may not start. `systemd-analyze verify` helps find these.

## 3. A unit file (reference)

On Linux with systemd, a service is described in a small text file such as `/etc/systemd/system/myapp.service`. This is reference material, not run here:

```ini
[Unit]
Description=My web app
Requires=postgresql.service
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
User=myapp
ExecStart=/usr/local/bin/myapp --port 8000
Restart=on-failure
RestartSec=2
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

`systemctl daemon-reload` re-reads unit files, `systemctl enable --now myapp` starts it now and at every boot, and `journalctl -u myapp` shows its output. Note the two different verbs: **enable** means "start at boot", **start** means "start now".

## 4. Signals: how services are asked to stop

A **signal** is a tiny message the kernel delivers to a process. The ones an init system uses:

| Signal | Meaning | Can the program catch it? |
|--------|---------|---------------------------|
| `SIGTERM` | "please finish and exit" | yes |
| `SIGINT` | Ctrl+C in a terminal | yes |
| `SIGHUP` | terminal closed; by convention "reload config" for daemons | yes |
| `SIGKILL` | die now | **no** |
| `SIGCHLD` | one of your children exited | yes |

The standard stop sequence is: send `SIGTERM`, wait for a **grace period**, then send `SIGKILL`. The next experiment does exactly that with real child processes (Unix only):

```python
import signal, subprocess, sys

POLITE = '''
import signal, sys, time
def finish(signum, frame):
    print("flushing and closing", flush=True)
    sys.exit(0)
signal.signal(signal.SIGTERM, finish)
print("ready", flush=True)
while True:
    time.sleep(0.05)
'''
STUBBORN = '''
import signal, time
signal.signal(signal.SIGTERM, signal.SIG_IGN)
print("ready", flush=True)
while True:
    time.sleep(0.05)
'''
DEFAULT = '''
import time
print("ready", flush=True)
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

print(stop(POLITE, grace=10))
# (0, False, 'flushing and closing')
print(stop(DEFAULT, grace=10))
# (-15, False, '')
print(stop(STUBBORN))
# (-9, True, '')
```

Read the return codes: Python reports death by signal as a negative number (`-15` is `SIGTERM`, `-9` is `SIGKILL`). A shell reports the same thing as `128 + N`, so `143` and `137`.

- **Polite** caught the signal, cleaned up and exited `0`.
- **Default** had no handler, so the kernel simply ended it: no cleanup ran.
- **Stubborn** ignored the request and was killed. Anything unsaved is lost.

The clean pattern inside a long-running program is to set a flag in the handler and let the main loop finish the current unit of work:

```python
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

print(work([1, 2, 3, 4, 5], stop_after=3))
# [1, 2, 3]
```

## 5. Supervision: restart, but not for ever

A **supervisor** waits for its children and reacts when one exits. Three common policies (systemd's `Restart=`):

| Policy | Restarts after exit code 0 | after a failure | Good for |
|--------|----------------------------|-----------------|----------|
| `no` | no | no | one-off jobs |
| `on-failure` | no | yes | most services |
| `always` | yes | yes | things that must never be absent |

Restarting instantly and endlessly is dangerous: a service with a bad config would burn CPU and flood the logs (a **crash loop**). Two defences: **back off** (wait longer each time) and a **start limit** (give up after too many starts). This model uses a pretend clock, so it is exact and instant:

```python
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

print(supervise([1, 1, 0]))
# ([(0, 1), (1, 1), (3, 0)], 'stopped')
print(supervise([1] * 10))
# ([(0, 1), (1, 1), (3, 1), (7, 1), (15, 1)], 'gave up')
print(supervise([0, 0], policy="always")[1], supervise([1], policy="no")[1])
# running stopped
```

systemd expresses the limit as "at most N starts within a time window" (`StartLimitBurst=`, `StartLimitIntervalSec=`), and `RestartSec=` sets the pause. The model above counts all starts, which is simpler. Kubernetes applies the same idea and shows it as `CrashLoopBackOff` ([containers](../containers/02-images-networking-and-orchestration.md)).

## 6. Started is not ready

A database process exists a few milliseconds after it is launched, but may need much longer before it accepts connections. If the web app starts "after" it merely in the sense of *launched*, its first connection is refused. A **readiness** signal fixes this: with `Type=notify`, the service tells systemd when it is ready.

```python
def first_request(app_waits_for, launched_at=0, ready_after=5):
    db_ready = launched_at + ready_after
    app_start = launched_at if app_waits_for == "launched" else db_ready
    return "ok" if app_start >= db_ready else "connection refused"

print(first_request("launched"))   # connection refused
print(first_request("ready"))      # ok
```

Even with readiness, a dependency can restart later, so a robust client **retries with backoff** as well. Another approach is **socket activation**: the init system opens the listening socket itself, clients queue on it, and the service is started (or finishes starting) behind it.

## 7. Shutdown is boot in reverse

To stop cleanly, stop the users of a thing before the thing itself:

```python
order = [name for wave in boot(UNITS)[0] for name in wave]
print("start:", order)
# start: ['metrics', 'network', 'database', 'webapp']
print("stop: ", order[::-1])
# stop:  ['webapp', 'database', 'network', 'metrics']
```

A real shutdown stops units in parallel where ordering allows, sends `SIGTERM`, waits up to the stop timeout, kills what is left, flushes and unmounts file systems, then asks the firmware to power off or reboot. Pulling the plug skips all of this, which is why databases and file systems keep **journals** ([file systems](../file-systems-io/01-file-systems-in-depth.md)).

## 8. What changes in real systems

- **systemd** also puts each service in its own **cgroup**, so stopping it can reach every process it spawned, not just the first.
- **launchd** (macOS) and the **Windows Service Control Manager** do the same jobs with different file formats and commands.
- Lighter supervisors (runit, s6, supervisord, OpenRC) are used where systemd is not wanted.
- Inside a container your program is often PID 1 itself. The kernel does not apply default signal actions to PID 1 of a PID namespace, so a program with no `SIGTERM` handler may ignore `docker stop` until it is killed. PID 1 must also **reap** orphaned children ([processes](../processes-threads/01-processes-in-practice.md)).

## 9. Common mistakes

- Writing `Requires=` and expecting it to order the start: add `After=` as well.
- Treating "the process started" as "the service is ready".
- Ignoring `SIGTERM`, so every deploy waits the full timeout and then kills mid-request.
- Doing heavy work inside a signal handler.
- `Restart=always` with no thought for crash loops, or restarting a service that exits `0` on purpose.
- Enabling a service (`enable`) and wondering why it is not running yet (`start`).
- A wrapper shell script that runs the program as a child and does not forward signals: end it with `exec`.

## 10. Two real-world examples

**Example 1: the web app that failed only after a reboot.** On a running machine a deploy worked, but after a reboot the app crashed with "connection refused". The unit had no `After=` for the database, so both started together. Adding the ordering, a readiness notification and connection retries fixed it.

**Example 2: slow deploys.** Each rolling restart took the whole stop timeout per instance. The start script ran the server as a child of a shell, which never forwarded `SIGTERM`. Changing the last line to `exec server` made the server receive the signal and exit promptly.

## 11. Practice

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

## 12. Check yourself

1. What are the four jobs of an init system?
2. What is the difference between `Requires=` and `After=`?
3. Which signal cannot be caught?
4. What is the usual stop sequence?
5. Why use backoff and a start limit?
6. Why is "started" different from "ready"?
7. In what order are services stopped, and why?

<details>
<summary>Answers</summary>

1. Start services in order, supervise and restart them, collect their logs, stop them at shutdown.
2. `Requires=` says the other unit must be started too; `After=` says only that it must be started first.
3. `SIGKILL` (also `SIGSTOP`).
4. `SIGTERM`, wait a grace period, then `SIGKILL`.
5. To stop a broken service from crash looping: wasting CPU and flooding logs.
6. A launched process may still be loading and unable to serve requests.
7. Reverse of the start order, so nothing loses a dependency it is still using.

</details>

[Back to Operating systems](../README.md)
