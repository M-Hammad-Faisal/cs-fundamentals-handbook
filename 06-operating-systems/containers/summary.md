# Containers: One-Page Summary

## Key facts

- A **container** is an ordinary process (tree) with a restricted view and restricted resources, started from a layered image. It shares the host kernel, so it starts in milliseconds.
- **Namespaces** limit what it **sees**: PID (processes), NET (network), MNT (mounts), UTS (hostname), IPC, USER (user ids).
- **cgroups** limit what it **uses**: memory, CPU, process count, I/O. Over the memory limit: the process is killed (exit code 137, `OOMKilled`).
- **Images:** a stack of read-only layers addressed by the hash of their content (identical layers are stored once) plus a thin writable layer per container (copy-on-write). Removing the container discards that layer: persist data with **volumes**.
- **Dockerfile:** `FROM` base, `COPY`/`RUN`/`ADD` create layers, `ENV`/`CMD`/`ENTRYPOINT` set metadata. Order for the cache: rarely changing steps first (dependencies), changing steps last (source code).
- **Everyday commands:** `docker build -t name .`, `docker run --rm -p 8080:80 name`, `docker ps`, `docker logs`, `docker exec -it id sh`, `docker stop`.
- **Security:** a container is **not** a VM-grade boundary. Run as non-root, drop capabilities, read-only root filesystem, pin and scan base images, never bake secrets into layers, keep the host kernel patched.
- **Container versus VM:** shared kernel and fast start versus own kernel behind a hypervisor and stronger isolation.

## Pitfalls

- Treating a container as a VM-grade security boundary: avoid root, `--privileged` and mounting the Docker socket.
- Baking secrets into image layers or `ENV` (they show in `docker history`).
- Copying the whole source before installing dependencies, which defeats the layer cache.
- No memory limit (the host can run out), or ignoring exit code 137 (killed for memory).
- Keeping data in the writable layer: it disappears with the container, use a volume.
- Using the `latest` tag.
- `COPY . .` before installing dependencies, so every code change reinstalls them.
- Expecting `RUN rm` to shrink an image or remove a secret.
- Deploying `latest`.

## Self-check

- **When is a build step taken from the cache?** When the instruction, the files it uses and all earlier steps are unchanged.
- **Why does deleting a file in a later layer not shrink the image?** Earlier layers are immutable; the deletion is only a marker that hides the file.
- **What does a multi-stage build achieve?** Build tools stay in the builder image; only the results are copied into a small final image.
- **What does `localhost` mean inside a container?** The container itself, not the host or a neighbour.
- **What two steps does a scheduler perform?** Filter machines that can fit the container, then score them and pick one.
- **What is a reconciliation loop?** A controller that repeatedly compares desired with actual state and acts to close the gap.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Containers, Namespaces and cgroups](01-containers-and-namespaces.md) · [Images, Networking and Orchestration](02-images-networking-and-orchestration.md)
