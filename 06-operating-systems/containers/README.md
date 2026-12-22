# Containers

A container is an ordinary process with a restricted view (namespaces) and restricted resources (cgroups), started from a layered image.

## Detailed lessons

- [Containers, namespaces and cgroups](01-containers-and-namespaces.md): namespaces, cgroups, resource-limit experiments, copy-on-write layers, Dockerfile and Docker commands, security
- [Images, networking and orchestration](02-images-networking-and-orchestration.md): the build cache, image size, tags and digests, container networking, scheduling and the reconciliation loop

The rest of this page is the concept overview and quick reference.

## 1. The idea

"It works on my machine" happens because programs depend on libraries, settings and files around them. A container ships the program **with** those surroundings, and runs it walled off from its neighbours.

Analogy: flats in one building. Each has its own front door and its own meter, but all share the foundations and plumbing. The shared part is the **kernel**.

## 2. The three ingredients

| Ingredient | Answers | Example |
|------------|---------|---------|
| Namespaces | what can the process **see**? | its own process IDs, network, mounts, hostname, users |
| cgroups | what can it **use**? | memory, CPU, number of processes, disk I/O |
| Image | what files does it start with? | a stack of read-only layers |

Put simply, `docker run` does roughly this:

1. Fetch the image layers that are not already on the machine.
2. Combine them into one file system and add an empty writable layer.
3. Create new namespaces and a cgroup with the requested limits.
4. Start your program in them. Inside, it is process number 1.

When that process exits, the container stops.

## 3. Containers and virtual machines

| | Virtual machine | Container |
|---|-----------------|-----------|
| Has its own kernel | yes | no, shares the host's |
| Start time | seconds or more (boots an OS) | typically well under a second plus the app's own start |
| Size | usually gigabytes | often megabytes |
| Isolation | stronger | weaker: a kernel bug can be an escape |

On macOS and Windows, Linux containers run inside a small Linux virtual machine.

## 4. Images, layers and copy-on-write

Layers are read-only and shared. A running container adds a thin writable layer; changing a file copies it there first. Removing the container discards that layer, so keep data in a **volume**.

```python
from collections import ChainMap

image = {"/etc/motd": "welcome", "/app/main.py": "v1"}
first, second = ChainMap({}, image), ChainMap({}, image)
first["/etc/motd"] = "changed"
print(first["/etc/motd"], "|", second["/etc/motd"], "|", image["/etc/motd"])   # changed | welcome | welcome
print(first.maps[0])                                                          # {'/etc/motd': 'changed'}
```

`ChainMap` reads through several dictionaries and writes only to the first, a fair picture of layered file systems (without deletion markers).

## 5. Building and naming images

- Order Dockerfile steps from rarely changed to often changed, so the cache helps.
- A later layer cannot remove bytes from an earlier one: use **multi-stage builds**.
- A **tag** can move; a **digest** always means the same content.

A typical recipe (reference):

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER 10001
CMD ["python", "app.py"]
```

A digest is a hash of content, so any change produces a different name:

```python
import hashlib

def digest(content):
    return hashlib.sha256(content).hexdigest()[:12]

print(digest(b"app v1") == digest(b"app v1"))   # True
print(digest(b"app v1") == digest(b"app v2"))   # False
```

## 6. Networking and storage

| Need | Use |
|------|-----|
| Reach a neighbour container | its name, on a shared network (not `localhost`) |
| Reach a container from outside | publish a port: `-p 8080:8000` |
| Keep data | a named volume or bind mount |
| Pass configuration | environment variables or mounted files; secrets through a secrets mechanism |

## 7. Orchestration

Many containers on many machines need placement, restarts and updates. An **orchestrator** (Kubernetes is the best known) takes a **desired state** and keeps correcting reality towards it.

```python
desired, actual = 3, ["web-1"]
while len(actual) != desired:
    if len(actual) < desired:
        actual.append(f"web-{len(actual) + 1}")
    else:
        actual.pop()
print(actual)   # ['web-1', 'web-2', 'web-3']
```

The same loop handles a crashed copy, a scale-up and a new version. You change the description, not the running machines.

| Term | Meaning |
|------|---------|
| Request | capacity reserved when choosing a machine |
| Limit | the ceiling enforced while running |
| Liveness check | restart it if it is stuck |
| Readiness check | send traffic only when it can serve |

## 8. Security in brief

The kernel is shared, so limit what a compromised process can do: run as a non-root user, drop capabilities, keep the system-call filter (seccomp) on, avoid `--privileged` and mounting the Docker socket, keep images small and patched, and never bake secrets into an image. For untrusted code, add a stronger boundary such as a small virtual machine.

## 9. Where you meet this

Local development environments, CI pipelines, microservice deployments, serverless platforms (which run your code in isolated sandboxes) and batch jobs.

## 10. Common mistakes

- Thinking of a container as a small virtual machine.
- Losing data by writing it into the container instead of a volume.
- Running as root or using `--privileged` to silence a permission error.
- No memory or CPU limits.
- A program that ignores `SIGTERM`, so stopping is slow and abrupt ([signals](../boot-and-startup/02-init-systems-and-service-supervision.md)).
- Deploying the `latest` tag.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What isolates what a process *sees*? | namespaces (PID, NET, MNT, UTS, IPC, USER) |
| What limits what it *uses*? | cgroups (memory, CPU, pids, I/O) |
| Exit code 137? | killed by `SIGKILL`, often the OOM killer |
| Where does data go when a container is removed? | the writable layer is discarded: use volumes |
| Container vs VM? | shared kernel and fast start, versus its own kernel behind a hypervisor |
| Why order Dockerfile steps? | a change rebuilds that step and every step after it |
| Tag vs digest? | a tag can be moved; a digest names exact content |
| How do containers reach each other? | by name on a shared network; `localhost` is the container itself |
| What does an orchestrator do? | schedules containers and reconciles actual state with desired state |

Back to [operating systems](../README.md).
