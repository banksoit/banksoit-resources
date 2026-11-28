<div align="center">

# 🐳 Docker & Containerization Interview Questions — Part 1 (Day 1)

**Real-World Interview Q&As, Production Dockerfiles & Security Best Practices for Corporate MNCs & Banking SO IT Roles**

[![Channel](https://img.shields.io/badge/YouTube-@banksoit-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@banksoit)
[![Website](https://img.shields.io/badge/Website-banksoit.com-0EA5E9?style=for-the-badge&logo=google-chrome&logoColor=white)](https://banksoit.com)
[![Telegram](https://img.shields.io/badge/Telegram-t.me/banksoitt-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/banksoitt)
[![Repository](https://img.shields.io/badge/Repo-banksoit--resources-1E293B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/banksoit/banksoit-resources)

</div>

---

## 📋 Session Index

| # | Interview Question | Core Concepts Tested |
| :-: | :--- | :--- |
| **Q1** | [What is a Dockerfile & how does image building work?](#q1-what-is-a-dockerfile-and-how-does-image-building-work) | Build context, layer caching, `.dockerignore`, non-root `USER` |
| **Q2** | [What is the difference between a Docker Image and a Container?](#q2-what-is-the-difference-between-a-docker-image-and-a-container) | Read-only layers vs. thin writable layer, container states, immutability |
| **Q3** | [Write a Dockerfile and explain what each instruction does.](#q3-can-you-write-a-dockerfile-and-explain-what-each-instruction-does) | `FROM`, `WORKDIR`, lockfile caching, `USER`, `EXPOSE`, `ENTRYPOINT`, `CMD` |
| **Q4** | [What is the difference between `ADD` and `COPY` in a Dockerfile?](#q4-what-is-the-difference-between-add-and-copy-in-a-dockerfile) | Tar extraction, remote URL security risks, `--from`, `--chown` |
| **Q5** | [What is the difference between `CMD` and `ENTRYPOINT`?](#q5-what-is-the-difference-between-cmd-and-entrypoint-instructions) | Exec vs. Shell form, CLI argument overrides, PID 1 `SIGTERM` trap |
| **Q6** | [How do you reduce the size of a Docker image in production?](#q6-how-do-you-reduce-the-size-of-a-docker-image-in-production) | Multi-stage builds, `distroless` / `-slim` bases, same-layer cache cleanup |

---

## Q1. What is a Dockerfile and how does image building work?

A **Dockerfile** is a plain-text file containing sequential instructions that the Docker builder executes in order to produce an immutable image.

### 🔍 Key Technical Breakdown
* **Build Context & Execution:** `docker build` reads the Dockerfile and the build context (the directory passed to the command) and executes each instruction sequentially.
* **Filesystem Layers vs. Metadata:** Instructions like `FROM`, `COPY`, `ADD`, and `RUN` create read-only filesystem layers, whereas `ENV`, `ARG`, `EXPOSE`, `USER`, `ENTRYPOINT`, and `CMD` update image metadata configuration (`ARG` is build-time only; `ENV` persists into the running container).
* **BuildKit Layer Caching:** When an instruction and its inputs are unchanged, BuildKit reuses the cached layer. Always copy dependency manifests (`requirements.txt`, `package.json`) before copying application source code so dependency installation stays cached across code edits.
* **Context Hygiene:** A `.dockerignore` file prevents `.git`, local virtual environments, build artifacts, and sensitive credentials from entering the build context.

### 💻 Production Example (`Dockerfile`)

```dockerfile
FROM python:3.13-slim
WORKDIR /app

# Copy manifest first to leverage Docker layer caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source and drop root privileges
COPY . .
USER 65532

CMD ["python", "app.py"]
```

---

## Q2. What is the difference between a Docker Image and a Container?

An **image** is an immutable build artifact at rest, while a **container** is a running (or stopped) runtime instance created from that image with its own writable layer and isolated process lifecycle.

### 🔍 Key Technical Breakdown

| Dimension | Docker Image | Docker Container |
| :--- | :--- | :--- |
| **State & Nature** | Immutable, static template at rest | Live or stopped runtime instance (`created`, `running`, `paused`, `exited`) |
| **Storage Layer** | Stack of read-only layers + config metadata | Image read-only layers + thin **read-write layer** on top |
| **Isolation** | None (no active process or network stack) | Dedicated Linux namespaces (PID, network, mount) & cgroups |
| **Creation / Lifecycle** | Built via `docker build` or fetched via `docker pull` | Instantiated via `docker run`; multiple containers can share one image |

> **Production Best Practice:** Deleting a container removes only its writable layer while leaving the base image intact. Never snapshot manual container changes using `docker commit` in production—always update the `Dockerfile` and rebuild a versioned image so changes remain auditable in Git.

### 💻 CLI Reference

```bash
# List local immutable images
docker image ls

# Launch a detached container instance from an image
docker run -d --name api payments:1.4

# Inspect both running and exited containers
docker ps -a
```

---

## Q3. Can you write a Dockerfile and explain what each instruction does?

### 💻 Production Node.js Example (`Dockerfile`)

```dockerfile
FROM node:22-bookworm-slim
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY server.js .
USER node
EXPOSE 3000

ENTRYPOINT ["node"]
CMD ["server.js"]
```

### 🔍 Instruction-by-Instruction Breakdown
1. **`FROM node:22-bookworm-slim`:** Selects the base OS and Node runtime filesystem. Pinning the major version (`22-bookworm-slim`) ensures reproducible builds and avoids unexpected breaking upgrades.
2. **`WORKDIR /app`:** Creates `/app` if it does not exist and sets it as the active working directory for all subsequent instructions.
3. **`COPY package.json package-lock.json ./`:** Copies only the dependency lockfiles first so `npm ci` remains cached when only `server.js` changes.
4. **`RUN npm ci --omit=dev && npm cache clean --force`:** Installs exact production dependencies and purges the npm tarball cache within the **same layer** so temporary cache files are not committed into the image.
5. **`COPY server.js .`:** Copies the application source code into `/app`.
6. **`USER node`:** Switches execution from `root` to the non-privileged `node` user shipped with the official image (essential for enterprise and banking container security policies).
7. **`EXPOSE 3000`:** Documents that the containerized process listens on TCP port `3000` for operators, Compose, and orchestrators.
8. **`ENTRYPOINT ["node"]` & `CMD ["server.js"]`:** Fixes `node` as the container executable while supplying `server.js` as the default overridable argument.

### 💻 Build & Run Commands

```bash
docker build -t demo:1 .
docker run --rm -p 3000:3000 demo:1
```

---

## Q4. What is the difference between `ADD` and `COPY` in a Dockerfile?

Both instructions copy files from the build context into the container image, honor `.dockerignore`, create a new filesystem layer, and invalidate the build cache when source content changes—but `ADD` includes extra implicit behaviors.

### 🔍 Key Technical Breakdown
* **`COPY` (Default & Recommended):** Strictly copies local files and directories from the build context into the image. It does one predictable job, making security and code reviews straightforward.
* **`ADD` (Extended Capabilities):** Copies files **plus** automatically unpacks local `.tar` / `.tar.gz` archives into the destination directory and supports fetching remote URLs.
* **Why Avoid `ADD` for Remote URLs:** `ADD <url>` downloads files without checksum verification or cleanup flexibility, leaving uninspected artifacts in layers. Prefer an explicit `RUN curl` / `RUN wget` step with checksum verification and cleanup in the same layer.
* **Useful Flags:** Use `COPY --from=<stage>` in multi-stage builds to copy compiled artifacts, and `COPY --chown=user:group --chmod=755` to set ownership and permissions without adding an extra `RUN chmod/chown` layer.

### 💻 Usage Comparison

```dockerfile
# Standard source & dependency copy (Preferred)
COPY package.json package-lock.json ./
COPY --chown=node:node src/ ./src/

# Auto-extract local tar archive (Valid ADD use case)
ADD rootfs.tar.gz /opt/app/

# Multi-stage artifact copy
COPY --from=build /out/app /usr/local/bin/app
```

---

## Q5. What is the difference between `CMD` and `ENTRYPOINT` instructions?

`ENTRYPOINT` sets the primary executable that runs when a container starts, whereas `CMD` sets default arguments for `ENTRYPOINT` (or acts as the default command if `ENTRYPOINT` is omitted).

### 🔍 Key Technical Breakdown
* **CLI Override Behavior:**
  * **Only `CMD` present:** Arguments passed to `docker run <image> <args>` replace `CMD` entirely.
  * **Only `ENTRYPOINT` present:** Arguments passed to `docker run` are appended to `ENTRYPOINT`.
  * **Both `ENTRYPOINT` and `CMD` present:** Arguments passed to `docker run` replace `CMD` and append to `ENTRYPOINT`. To override `ENTRYPOINT` itself, use `docker run --entrypoint <binary>`.
* **Exec Form vs. Shell Form (Critical Production Rule):**
  * Always prefer the JSON array **exec form** (`ENTRYPOINT ["python", "app.py"]`).
  * The **shell form** (`ENTRYPOINT python app.py`) wraps the command in `/bin/sh -c`, making `/bin/sh` **PID 1**. Standard shells do not forward `SIGTERM` signals to child processes, causing `docker stop` or Kubernetes pod termination to hang for 10 seconds before issuing an ungraceful `SIGKILL`.
* **Single Instruction Precedence:** Only the last `CMD` and last `ENTRYPOINT` in a Dockerfile take effect.

### 💻 Override & Execution Examples

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

```bash
# 1. Default execution -> runs: python app.py --port 8080
docker run img

# 2. Override CMD args -> runs: python app.py --port 9090
docker run img --port 9090

# 3. Override ENTRYPOINT binary -> runs: /bin/sh
docker run --entrypoint /bin/sh img
```

---

## Q6. How do you reduce the size of a Docker image in production?

The largest image size and vulnerability reductions come from **multi-stage builds**, **minimal runtime base images (`distroless` or `-slim`)**, and **strict layer hygiene**.

### 🔍 Key Optimization Techniques
1. **Multi-Stage Builds:** Compile code or install build dependencies in a full SDK stage (`golang:1.25`, `maven`, `node`), then use `COPY --from=build` to copy only the compiled binary or production bundle into a minimal runtime stage.
2. **Minimal / Distroless Runtime Images:** Base the final stage on `gcr.io/distroless/static-debian12` or `-slim` variants. Removing shells (`/bin/sh`), compilers, and package managers drastically reduces image footprint and CVE attack surface.
3. **Same-Layer Cache Cleanup:** Always remove package manager caches (`rm -rf /var/lib/apt/lists/*`, `npm cache clean --force`, `--no-cache-dir`) in the **same `RUN` instruction** that installs packages—deleting files in a later layer never shrinks an earlier layer.
4. **Exclude Unneeded Files via `.dockerignore`:** Keep `.git`, unit tests, docs, and local virtual environments out of the build context.
5. **Audit Layer Sizes:** Inspect layer-by-layer disk usage with `docker history <image>` or `dive`, and pin image tags/digests for reproducibility.

### 💻 Production Multi-Stage Go + Distroless Example

```dockerfile
# Stage 1: Full SDK Build Environment
FROM golang:1.25 AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o /out/app

# Stage 2: Minimal Distroless Runtime (No shell, no package manager)
FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER nonroot:nonroot

ENTRYPOINT ["/app"]
```

---

## 🔗 Watch & Practice More

* 📺 **Full Video Walkthrough:** [YouTube — `@banksoit`](https://youtube.com/@banksoit)
* 🌐 **Mock Quizzes & Roadmaps:** [banksoit.com](https://banksoit.com)
* 📲 **PDF Notes & Updates:** [Telegram — `t.me/banksoitt`](https://t.me/banksoitt)

---

## ⚖️ Copyright & Educational Notice

**© 2026 Bank SO IT (`@banksoit`). All Rights Reserved.**  
Shared strictly for educational and interview preparation purposes under the [`banksoit-resources`](https://github.com/banksoit/banksoit-resources) repository.