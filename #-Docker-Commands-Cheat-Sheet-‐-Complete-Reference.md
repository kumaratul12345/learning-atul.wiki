# Docker Commands Cheat Sheet - Complete Reference

## Part 0: Docker Fundamentals - High Level Design

### What is Docker?

Docker is a platform for developing, shipping, and running applications in **containers**. A container packages an application with all its dependencies, libraries, and configuration files needed to run it, making it portable and consistent across different environments.

**Key Concept**: "Build once, run anywhere" - A Docker container that works on your laptop will work exactly the same way in production.

---

### Docker Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                           │
│  │ Docker Client│  (CLI: docker build, docker run, etc.)    │
│  │  (Terminal)  │                                           │
│  └──────┬───────┘                                           │
│         │ REST API / Commands                               │
│         ▼                                                   │
│  ┌──────────────┐                                           │
│  │Docker Daemon │  (dockerd - the Docker engine)            │
│  │  (Server)    │                                           │
│  └──────┬───────┘                                           │
│         │                                                   │
│    ┌────┴────┬────────┬─────────┐                          │
│    ▼         ▼        ▼         ▼                          │
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐                        │
│  │Image│  │Image│  │Image│  │Image│  (Read-only templates)  │
│  └──┬──┘  └──┬──┘  └──┬──┘  └─────┘                        │
│     │        │        │                                     │
│     ▼        ▼        ▼                                     │
│  ┌─────┐  ┌─────┐  ┌─────┐                                 │
│  │ C1  │  │ C2  │  │ C3  │  (Running containers)            │
│  └─────┘  └─────┘  └─────┘                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Components**:
1. **Docker Client**: The interface (CLI) you use to interact with Docker
2. **Docker Daemon**: The background service that manages containers, images, networks, volumes
3. **Docker Images**: Read-only templates used to create containers
4. **Docker Containers**: Running instances of images
5. **Docker Registry**: Storage for Docker images (Docker Hub, private registries)

---

### Images vs Containers - The Critical Difference

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  IMAGE (Read-only Template)                                  │
│  ┌────────────────────────────────────────────────┐          │
│  │ Layer 5: CMD ["node", "server.js"]            │          │
│  │ Layer 4: COPY . .                             │          │
│  │ Layer 3: RUN npm install                       │          │
│  │ Layer 2: COPY package.json                     │          │
│  │ Layer 1: FROM node:18-alpine                   │          │
│  └────────────────────────────────────────────────┘          │
│                      │                                       │
│                      │ docker run                            │
│                      ▼                                       │
│  CONTAINER (Running Instance)                                │
│  ┌────────────────────────────────────────────────┐          │
│  │ Writable Layer (Container changes)            │          │
│  ├────────────────────────────────────────────────┤          │
│  │ Layer 5: CMD ["node", "server.js"]            │          │
│  │ Layer 4: COPY . .                             │          │
│  │ Layer 3: RUN npm install                       │          │
│  │ Layer 2: COPY package.json                     │          │
│  │ Layer 1: FROM node:18-alpine                   │          │
│  └────────────────────────────────────────────────┘          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Image**:
- Blueprint/template (like a class in programming)
- Read-only
- Created by `docker build`
- Stored on disk
- Can be shared via registries

**Container**:
- Running instance of an image (like an object in programming)
- Has a thin writable layer on top
- Created by `docker run`
- Isolated process with its own filesystem, network, process tree
- Multiple containers can run from the same image

**Analogy**:
- Image = Recipe for a cake
- Container = Actual cake you baked from that recipe
- You can bake multiple cakes (containers) from one recipe (image)

---

### Docker Layers - The Most Important Concept

Docker images are built in **layers**. Each instruction in a Dockerfile creates a new layer. Understanding layers is crucial for:
- Debugging build failures
- Optimizing image size
- Speeding up builds with caching

#### How Layers Work

```
Dockerfile:                      Resulting Image Layers:

FROM node:18-alpine       ───►   ┌──────────────────────────┐
                                 │ Layer 1: node:18-alpine  │ 50 MB
                                 │ (Base OS + Node.js)      │
WORKDIR /app              ───►   ├──────────────────────────┤
                                 │ Layer 2: mkdir /app      │ 0 MB
                                 │                          │
COPY package.json ./      ───►   ├──────────────────────────┤
                                 │ Layer 3: package.json    │ 1 KB
                                 │                          │
RUN npm install           ───►   ├──────────────────────────┤
                                 │ Layer 4: node_modules/   │ 150 MB
                                 │                          │
COPY . .                  ───►   ├──────────────────────────┤
                                 │ Layer 5: app source code │ 10 MB
                                 │                          │
CMD ["node", "server.js"] ───►   ├──────────────────────────┤
                                 │ Layer 6: metadata (CMD)  │ 0 MB
                                 └──────────────────────────┘
                                 Total: ~210 MB
```

**Key Points**:
1. Each layer is **read-only** after creation
2. Each layer only stores the **differences** from the previous layer
3. Layers are **cached** and **reusable**
4. Layers are **shared** between images that have common base layers

#### Layer Caching - Why Order Matters

**BAD Example (cache broken on every code change)**:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .              # Copies ALL files (changes frequently)
RUN npm install       # Runs EVERY TIME you change code
CMD ["node", "app.js"]
```

**Build sequence on code change**:
```
Step 1: FROM node:18-alpine     ──► Cache HIT (reused)
Step 2: WORKDIR /app            ──► Cache HIT (reused)
Step 3: COPY . .                ──► Cache MISS (code changed)
Step 4: RUN npm install         ──► Cache MISS (re-runs, takes 2 min)
Step 5: CMD ["node", "app.js"]  ──► Cache MISS
Total build time: ~2 minutes
```

**GOOD Example (cache leveraged)**:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json ./  # Only package.json (changes rarely)
RUN npm install       # Only re-runs when dependencies change
COPY . .              # Copy source (changes frequently)
CMD ["node", "app.js"]
```

**Build sequence on code change**:
```
Step 1: FROM node:18-alpine     ──► Cache HIT (reused)
Step 2: WORKDIR /app            ──► Cache HIT (reused)
Step 3: COPY package.json ./    ──► Cache HIT (package.json unchanged)
Step 4: RUN npm install         ──► Cache HIT (reused, instant!)
Step 5: COPY . .                ──► Cache MISS (code changed)
Step 6: CMD ["node", "app.js"]  ──► Cache MISS
Total build time: ~5 seconds
```

**Caching Rule**:
- If a layer changes, **all subsequent layers are invalidated**
- Order instructions from **least frequently changed** to **most frequently changed**

---

### Viewing Layers with docker history

```bash
$ docker history myapp:latest

IMAGE          CREATED        CREATED BY                                      SIZE
abc123def456   2 mins ago     CMD ["node" "server.js"]                        0B
def456abc789   2 mins ago     COPY . .                                        10MB
ghi789jkl012   10 mins ago    RUN npm install                                 150MB
jkl012mno345   10 mins ago    COPY package.json ./                            1KB
mno345pqr678   10 mins ago    WORKDIR /app                                    0B
pqr678stu901   1 day ago      /bin/sh -c #(nop) ENV NODE_VERSION=18.20.5      0B
stu901vwx234   1 day ago      <missing>                                       50MB
```

**Reading the output**:
- Newest layers at the top
- Each line = one Dockerfile instruction
- SIZE column shows layer size
- `<missing>` = layer from base image (not built locally)

---

### Why Layers Matter for Debugging

When a build fails, Docker tells you **which layer failed**:

```
Step 4/8 : RUN npm install
 ---> Running in abc123def456
npm ERR! code ENOENT
npm ERR! syscall open
npm ERR! path /app/package.json
ERROR: Command failed: npm install
```

**What this tells you**:
1. **Step 4/8**: Failed at step 4 out of 8 total steps
2. **RUN npm install**: The exact command that failed
3. **Running in abc123def456**: A temporary container was created for this layer
4. **Error details**: npm couldn't find package.json

**Common cause**: `package.json` wasn't copied before running `npm install`

**Fix**: Add `COPY package.json ./` before the RUN instruction

---

### Docker Container Lifecycle

```
┌─────────────────────────────────────────────────────────┐
│                Container Lifecycle                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  docker build    docker run       docker stop           │
│     ───►           ───►              ───►               │
│  [Image]  ───►  [Created]  ───►  [Running]  ───►  [Stopped] │
│                     │               │                   │
│                     │               │ docker pause      │
│                     │               └────►  [Paused]    │
│                     │                                   │
│                     │ docker rm                         │
│                     └────────────────────► [Deleted]    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**States**:
1. **Created**: Container created but not started
2. **Running**: Container is executing
3. **Paused**: Container processes are frozen
4. **Stopped**: Container has exited (can be restarted)
5. **Deleted**: Container removed (cannot be recovered)

**Important**: When you stop a container, changes in the writable layer persist until you delete the container.

---

### Build Context - What Gets Sent to Docker

When you run `docker build .`, the `.` is the **build context** - all files in that directory are sent to Docker daemon.

```
Project Directory:
/my-app/
  ├── Dockerfile
  ├── package.json
  ├── src/
  │   └── server.js
  ├── node_modules/      ← Should NOT be sent!
  │   └── (1000+ files)
  ├── .git/              ← Should NOT be sent!
  │   └── (history)
  └── .dockerignore      ← Tells Docker what to exclude
```

**Without .dockerignore**:
```
$ docker build -t myapp .
Sending build context to Docker daemon  500MB  ← BAD! Slow!
```

**With .dockerignore**:
```
# .dockerignore file
node_modules
.git
.env
*.log
```

```
$ docker build -t myapp .
Sending build context to Docker daemon  2MB  ← GOOD! Fast!
```

**Build context rules**:
- Only files in build context can be COPY/ADD into image
- Smaller context = faster builds
- Use .dockerignore to exclude unnecessary files

---

### Namespaces and Isolation - How Containers Work

Containers use Linux **namespaces** to create isolation:

```
┌─────────────────────────────────────────────────────────┐
│                     Host Machine                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────┐         ┌──────────────────┐     │
│  │  Container 1     │         │  Container 2     │     │
│  │                  │         │                  │     │
│  │  PID Namespace   │         │  PID Namespace   │     │
│  │  ├─ PID 1: node  │         │  ├─ PID 1: python│     │
│  │  └─ PID 2: npm   │         │  └─ PID 2: pip   │     │
│  │                  │         │                  │     │
│  │  Network NS      │         │  Network NS      │     │
│  │  ├─ eth0         │         │  ├─ eth0         │     │
│  │  └─ IP: 172.17.2 │         │  └─ IP: 172.17.3 │     │
│  │                  │         │                  │     │
│  │  Filesystem NS   │         │  Filesystem NS   │     │
│  │  └─ /app/        │         │  └─ /app/        │     │
│  └──────────────────┘         └──────────────────┘     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Namespace types**:
1. **PID**: Process isolation (each container has its own PID 1)
2. **Network**: Network isolation (own IP, ports, routing table)
3. **Mount**: Filesystem isolation (own filesystem view)
4. **UTS**: Hostname isolation (own hostname)
5. **IPC**: Inter-process communication isolation
6. **User**: User ID isolation

**Result**: Containers think they're the only process on the machine!

---

### Docker vs Virtual Machines

```
┌─────────────────────────────────────────────────────────┐
│         Virtual Machines          │       Docker        │
├───────────────────────────────────┼─────────────────────┤
│                                   │                     │
│  ┌──────────┐    ┌──────────┐     │  ┌────┐  ┌────┐    │
│  │   App1   │    │   App2   │     │  │App1│  │App2│    │
│  ├──────────┤    ├──────────┤     │  ├────┤  ├────┤    │
│  │  Bins/   │    │  Bins/   │     │  │Bins│  │Bins│    │
│  │  Libs    │    │  Libs    │     │  └─┬──┘  └─┬──┘    │
│  ├──────────┤    ├──────────┤     │    │       │       │
│  │  Guest   │    │  Guest   │     │    └───┬───┘       │
│  │   OS     │    │   OS     │     │  ┌─────▼──────┐    │
│  │ (1-2 GB) │    │ (1-2 GB) │     │  │Docker Engine│   │
│  └────┬─────┘    └────┬─────┘     │  └─────┬──────┘    │
│       └──────┬─────────┘           │        │           │
│           ┌──▼─────┐               │  ┌─────▼──────┐    │
│           │Hypervisor              │  │  Host OS   │    │
│           └──┬─────┘               │  └─────┬──────┘    │
│         ┌────▼────┐                │  ┌─────▼──────┐    │
│         │Host OS  │                │  │ Hardware   │    │
│         └────┬────┘                │  └────────────┘    │
│        ┌─────▼─────┐               │                    │
│        │ Hardware  │               │                    │
│        └───────────┘               │                    │
└─────────────────────────────────────┴─────────────────────┘
```

**Key Differences**:

| Aspect | Virtual Machine | Docker Container |
|--------|----------------|------------------|
| **OS** | Each VM has full guest OS | Shares host OS kernel |
| **Size** | GBs (includes OS) | MBs (just app + dependencies) |
| **Startup** | Minutes | Seconds |
| **Resource Usage** | Heavy (full OS overhead) | Light (process-level isolation) |
| **Isolation** | Hardware-level (stronger) | Process-level (lighter) |
| **Portability** | Less portable | Highly portable |

**When to use what**:
- **VMs**: Need different OS kernels, stronger isolation, legacy apps
- **Docker**: Modern apps, microservices, CI/CD, development consistency

---

### Common Misconceptions

❌ **WRONG**: "Containers are mini virtual machines"
✅ **RIGHT**: Containers are isolated processes that share the host kernel

❌ **WRONG**: "Each container has its own operating system"
✅ **RIGHT**: Containers share the host OS kernel, only have their own filesystem

❌ **WRONG**: "Docker images contain the entire OS"
✅ **RIGHT**: Images contain app + dependencies, not the kernel

❌ **WRONG**: "Layers add to image size cumulatively"
✅ **RIGHT**: Layers store only differences (deltas) from previous layers

❌ **WRONG**: "You can modify an image after building"
✅ **RIGHT**: Images are immutable; rebuild to change

---

### Quick Visual Summary

```
┌─────────────────────────────────────────────────────────┐
│              Docker Component Hierarchy                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Registry (Docker Hub)                                  │
│       │                                                 │
│       │ docker pull                                     │
│       ▼                                                 │
│  Image (Read-only template)                             │
│       │                                                 │
│       │ docker run                                      │
│       ▼                                                 │
│  Container (Running instance)                           │
│       │                                                 │
│       │ docker commit (not recommended)                 │
│       ▼                                                 │
│  New Image (with changes)                               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Recommended workflow**:
1. Write Dockerfile
2. Build image (`docker build`)
3. Run container (`docker run`)
4. If changes needed, modify Dockerfile and rebuild (don't use `docker commit`)

---

## Part 1: Dockerfile Instructions

### Essential Build Instructions

#### FROM
```dockerfile
FROM node:18-alpine
FROM ubuntu:22.04
FROM scratch  # Empty base image
```
- **Purpose**: Specifies the base image for your build
- **Common Issues**:
  - Invalid image name/tag causes immediate failure
  - Architecture mismatch (amd64 vs arm64)
- **Best Practice**: Use specific tags, not `latest`

#### WORKDIR
```dockerfile
WORKDIR /app
WORKDIR /usr/src/app
```
- **Purpose**: Sets the working directory for subsequent instructions
- **Behavior**: Creates directory if it doesn't exist
- **Common Issues**: Relative paths can cause confusion
- **Best Practice**: Use absolute paths

#### COPY
```dockerfile
COPY package.json ./
COPY . .
COPY --chown=node:node . .
COPY src/ /app/src/
```
- **Purpose**: Copies files/directories from build context to image
- **Syntax**: `COPY <src> <dest>`
- **Common Issues**:
  - Source path outside build context
  - Missing files (check .dockerignore)
  - Permission issues
- **Best Practice**: Copy package files first for better layer caching

#### ADD
```dockerfile
ADD https://example.com/file.tar.gz /tmp/
ADD archive.tar.gz /app/
```
- **Purpose**: Like COPY but with extra features (URL download, auto-extract tar)
- **Common Issues**: Overwrites existing files, less predictable than COPY
- **Best Practice**: Prefer COPY unless you need ADD's special features

#### RUN
```dockerfile
RUN apt-get update && apt-get install -y curl
RUN npm install
RUN pip install -r requirements.txt
RUN mkdir -p /app/logs && chmod 755 /app/logs
```
- **Purpose**: Executes commands during build (creates new layer)
- **Two Forms**:
  - Shell form: `RUN command` (runs in `/bin/sh -c`)
  - Exec form: `RUN ["executable", "param1", "param2"]`
- **Common Issues**:
  - Command not found (missing package)
  - Permission denied
  - Network timeouts
  - Missing dependencies
- **Best Practice**: Chain commands with `&&` to reduce layers

#### CMD
```dockerfile
CMD ["node", "server.js"]
CMD npm start
CMD ["python", "app.py"]
```
- **Purpose**: Default command when container starts (runtime, not build)
- **Important**: Only last CMD in Dockerfile is used
- **Forms**:
  - Exec form (preferred): `CMD ["executable", "param"]`
  - Shell form: `CMD command param`
- **Common Issues**: Overridden by docker run arguments

#### ENTRYPOINT
```dockerfile
ENTRYPOINT ["docker-entrypoint.sh"]
ENTRYPOINT ["python"]
CMD ["app.py"]  # Default arg to ENTRYPOINT
```
- **Purpose**: Configures container to run as executable
- **Difference from CMD**: ENTRYPOINT is not easily overridden
- **Best Practice**: Use ENTRYPOINT for main command, CMD for default args

#### ENV
```dockerfile
ENV NODE_ENV=production
ENV PATH="/app/bin:$PATH"
ENV PORT=3000 \
    HOST=0.0.0.0
```
- **Purpose**: Sets environment variables (available at build & runtime)
- **Syntax**: `ENV KEY=value` or `ENV KEY value`
- **Common Issues**: Variables not expanding in shell commands
- **Best Practice**: Group related ENV statements

#### ARG
```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}
ARG BUILD_DATE
RUN echo "Built on ${BUILD_DATE}"
```
- **Purpose**: Build-time variables (not available at runtime)
- **Scope**: Only available after declaration
- **Passing Values**: `docker build --build-arg NODE_VERSION=20`
- **Common Issues**: Confused with ENV, lost between stages

#### EXPOSE
```dockerfile
EXPOSE 3000
EXPOSE 8080/tcp
EXPOSE 53/udp
```
- **Purpose**: Documents which ports the container listens on
- **Important**: Does NOT actually publish ports (use `-p` flag)
- **Best Practice**: Always document exposed ports

#### VOLUME
```dockerfile
VOLUME ["/data"]
VOLUME /var/log /var/db
```
- **Purpose**: Creates mount point for external volumes
- **Behavior**: Data persists outside container lifecycle
- **Best Practice**: Use for data that should persist

#### USER
```dockerfile
USER node
USER 1001:1001
RUN whoami  # Runs as specified user
```
- **Purpose**: Sets user/group for subsequent RUN, CMD, ENTRYPOINT
- **Security**: Don't run as root in production
- **Common Issues**: Permission denied errors after switching users

#### LABEL
```dockerfile
LABEL version="1.0"
LABEL description="My application"
LABEL maintainer="dev@example.com"
```
- **Purpose**: Adds metadata to image
- **Best Practice**: Use for versioning and documentation

#### SHELL
```dockerfile
SHELL ["/bin/bash", "-c"]
RUN echo "Now using bash"
```
- **Purpose**: Changes default shell for RUN commands
- **Default**: `["/bin/sh", "-c"]` on Linux

#### HEALTHCHECK
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/ || exit 1
```
- **Purpose**: Tells Docker how to test container health
- **Options**: `--interval`, `--timeout`, `--start-period`, `--retries`

#### ONBUILD
```dockerfile
ONBUILD COPY . /app
ONBUILD RUN npm install
```
- **Purpose**: Trigger that executes when image is used as base
- **Use Case**: Base images for teams

---

## Part 2: Multi-Stage Builds

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

**Benefits**:
- Smaller final image
- Separate build and runtime dependencies
- Better security (no build tools in production)

**Common Pattern**:
```dockerfile
FROM base AS deps
# Install dependencies

FROM base AS builder
# Build application

FROM base AS production
# Copy only what's needed
```

---

## Part 3: Docker CLI Commands

### Build Commands

#### docker build
```bash
# Basic build
docker build -t myapp:latest .

# With build args
docker build --build-arg NODE_VERSION=18 -t myapp .

# Specify Dockerfile
docker build -f Dockerfile.prod -t myapp .

# No cache
docker build --no-cache -t myapp .

# Target specific stage
docker build --target builder -t myapp:builder .

# Show build output
docker build --progress=plain -t myapp .
```

**Common Flags**:
- `-t, --tag`: Name and tag (format: `name:tag`)
- `-f, --file`: Dockerfile path
- `--build-arg`: Set build-time variables
- `--no-cache`: Build without cache
- `--target`: Build specific stage
- `--progress`: Output format (`auto`, `plain`, `tty`)
- `--platform`: Target platform (linux/amd64, linux/arm64)

### Image Commands

#### docker images
```bash
docker images
docker images myapp
docker images --filter "dangling=true"
docker images --format "{{.Repository}}:{{.Tag}}"
```

#### docker rmi
```bash
docker rmi myapp:latest
docker rmi $(docker images -q -f "dangling=true")  # Remove dangling
```

#### docker tag
```bash
docker tag myapp:latest myapp:v1.0.0
docker tag myapp:latest registry.example.com/myapp:latest
```

#### docker history
```bash
docker history myapp:latest
docker history --no-trunc myapp:latest  # Full commands
```
- **Purpose**: Shows layer history and size
- **Debug Use**: Identify which layer added size/failed

#### docker inspect
```bash
docker inspect myapp:latest
docker inspect --format='{{.Config.Env}}' myapp:latest
```

### Container Commands

#### docker run
```bash
# Basic run
docker run myapp:latest

# Interactive with TTY
docker run -it myapp:latest /bin/bash

# Detached mode
docker run -d myapp:latest

# Port mapping
docker run -p 3000:3000 myapp:latest

# Environment variables
docker run -e NODE_ENV=production myapp:latest

# Volume mount
docker run -v $(pwd):/app myapp:latest

# Name container
docker run --name my-container myapp:latest

# Remove after exit
docker run --rm myapp:latest

# Override CMD
docker run myapp:latest npm test
```

**Common Flags**:
- `-d, --detach`: Run in background
- `-it`: Interactive terminal
- `-p, --publish`: Port mapping (host:container)
- `-e, --env`: Set environment variables
- `-v, --volume`: Mount volume
- `--name`: Assign container name
- `--rm`: Remove container after exit
- `--network`: Connect to network
- `--entrypoint`: Override ENTRYPOINT

#### docker ps
```bash
docker ps                    # Running containers
docker ps -a                 # All containers
docker ps --filter "status=exited"
docker ps --format "{{.Names}}: {{.Status}}"
```

#### docker logs
```bash
docker logs container_name
docker logs -f container_name           # Follow logs
docker logs --tail 100 container_name   # Last 100 lines
docker logs --since 30m container_name  # Last 30 minutes
```

#### docker exec
```bash
docker exec container_name ls /app
docker exec -it container_name /bin/bash
docker exec -u root container_name apt-get update
```

#### docker stop/start/restart
```bash
docker stop container_name
docker start container_name
docker restart container_name
docker kill container_name  # Force stop
```

#### docker rm
```bash
docker rm container_name
docker rm -f container_name              # Force remove
docker rm $(docker ps -a -q)             # Remove all
```

### System Commands

#### docker system
```bash
docker system df              # Show disk usage
docker system prune           # Remove unused data
docker system prune -a        # Remove all unused images
docker system prune --volumes # Include volumes
```

#### docker volume
```bash
docker volume ls
docker volume create my-volume
docker volume inspect my-volume
docker volume rm my-volume
docker volume prune  # Remove unused volumes
```

#### docker network
```bash
docker network ls
docker network create my-network
docker network inspect my-network
docker network connect my-network container_name
docker network disconnect my-network container_name
```

---

## Part 4: Debugging Build Failures

### Reading Build Logs

**Key Sections to Look For**:

1. **Step Numbers**:
```
Step 5/12 : RUN npm install
```
- Shows which instruction failed
- Total steps tells you how far along

2. **Error Messages**:
```
ERROR [stage-1 5/8] RUN npm install
npm ERR! code ENOENT
npm ERR! syscall open
npm ERR! path /app/package.json
npm ERR! errno -2
```
- Look for `ERROR`, `ENOENT` (file not found), `EACCES` (permission denied)

3. **Build Context**:
```
Sending build context to Docker daemon  150MB
```
- Large context = slow builds
- Check .dockerignore

4. **Cache Usage**:
```
---> Using cache
---> Running in abc123def456
```
- `Using cache` = layer from cache
- `Running in` = new layer being created

### Common Error Patterns

#### File Not Found (ENOENT)
```
COPY package.json ./
ERROR: file not found in build context
```
**Fix**:
- Check file exists in build context
- Check .dockerignore doesn't exclude it
- Use correct relative path

#### Permission Denied (EACCES)
```
RUN npm install
npm ERR! Error: EACCES: permission denied
```
**Fix**:
- Use `--chown` in COPY
- Switch to appropriate USER
- Run command with sudo (not recommended)

#### Command Not Found
```
RUN python3 app.py
/bin/sh: python3: not found
```
**Fix**:
- Install package first: `RUN apt-get install -y python3`
- Use correct base image

#### Network Timeout
```
RUN npm install
npm ERR! network timeout
```
**Fix**:
- Check internet connectivity
- Use `--network=host` in build
- Configure proxy if needed

#### Out of Space
```
ERROR: failed to solve: no space left on device
```
**Fix**:
- Run `docker system prune`
- Reduce image size
- Increase Docker disk space

---

## Part 5: Best Practices for Assessment

### Analyzing Failed Builds

1. **Identify the failing step**:
   - Look for `ERROR [stage X Y/Z]`
   - Note the step number and command

2. **Read the error message**:
   - `ENOENT` = file not found
   - `EACCES` = permission issue
   - `command not found` = missing dependency
   - `npm ERR!` = Node.js specific error

3. **Check prerequisites**:
   - Were dependencies installed?
   - Are files copied before use?
   - Is WORKDIR set correctly?

4. **Verify build context**:
   - Are required files in the directory?
   - Is .dockerignore excluding needed files?

### Reconstructing Dockerfile

**Step-by-step approach**:

1. **Start with base image** (FROM)
2. **Set working directory** (WORKDIR)
3. **Copy dependency files** (package.json, requirements.txt)
4. **Install dependencies** (RUN npm install, pip install)
5. **Copy application code** (COPY . .)
6. **Build if needed** (RUN npm run build)
7. **Set runtime config** (USER, EXPOSE, CMD)

**Example reconstruction**:
```dockerfile
# Base image
FROM node:18-alpine

# Working directory
WORKDIR /app

# Copy dependency files (for caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Non-root user
USER node

# Expose port
EXPOSE 3000

# Start command
CMD ["node", "server.js"]
```

### Common Fixes

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `package.json not found` | COPY before WORKDIR | Set WORKDIR first |
| `npm: command not found` | Wrong base image | Use node:* image |
| `Permission denied` | Running as wrong user | Use `--chown` or correct USER |
| `No such file` in RUN | File copied after use | Reorder COPY instructions |
| `Cannot connect to network` | Build-time network issue | Check connectivity, use mirrors |

### Layer Optimization

**Bad**:
```dockerfile
COPY package.json ./
RUN npm install
COPY src/ ./src/
RUN npm install  # Redundant
```

**Good**:
```dockerfile
COPY package.json ./
RUN npm install
COPY src/ ./src/
```

**Best** (with caching):
```dockerfile
# Cache dependencies
COPY package*.json ./
RUN npm ci

# Copy source (changes often)
COPY src/ ./src/
```

---

## Part 6: Quick Reference Table

| Category | Command | Purpose |
|----------|---------|---------|
| **Build** | `docker build -t name .` | Build image |
| | `docker build --no-cache` | Build without cache |
| | `docker build --target stage` | Build specific stage |
| **Run** | `docker run -it name` | Interactive container |
| | `docker run -d -p 80:80 name` | Detached with port |
| | `docker run --rm name` | Remove after exit |
| **Debug** | `docker logs container` | View logs |
| | `docker exec -it container bash` | Enter container |
| | `docker history image` | View layer history |
| | `docker inspect image` | View metadata |
| **Clean** | `docker system prune` | Remove unused data |
| | `docker rmi $(docker images -q)` | Remove all images |
| | `docker rm $(docker ps -aq)` | Remove all containers |

---

## Part 7: Error Code Reference

### Common Error Codes

| Error Code | Meaning | Common Causes |
|------------|---------|---------------|
| `ENOENT` | No such file or directory | File not found, wrong path |
| `EACCES` | Permission denied | User lacks permissions |
| `EEXIST` | File already exists | Duplicate file creation |
| `ENOTDIR` | Not a directory | Trying to use file as directory |
| `EISDIR` | Is a directory | Trying to use directory as file |
| `ECONNREFUSED` | Connection refused | Service not running, wrong port |
| `ETIMEDOUT` | Connection timeout | Network issue, firewall |
| `EADDRINUSE` | Address already in use | Port already bound |

### Exit Codes

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Misuse of shell command |
| 126 | Command cannot execute |
| 127 | Command not found |
| 130 | Terminated by Ctrl+C |
| 137 | Killed (SIGKILL) |
| 143 | Terminated (SIGTERM) |

---

## Part 8: Dockerfile Best Practices Summary

### Security
1. Don't run as root (use USER)
2. Use specific image tags, not `latest`
3. Scan images for vulnerabilities
4. Don't include secrets in images
5. Use multi-stage builds to exclude build tools

### Performance
1. Order instructions from least to most frequently changed
2. Combine RUN commands with `&&`
3. Use `.dockerignore` to exclude unnecessary files
4. Leverage build cache effectively
5. Use multi-stage builds for smaller images

### Maintainability
1. Use LABEL for metadata
2. Document exposed ports with EXPOSE
3. Use meaningful image names and tags
4. Keep Dockerfiles in version control
5. Comment complex instructions

### Common Patterns

**Node.js Application**:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

**Python Application**:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER nobody
EXPOSE 8000
CMD ["python", "app.py"]
```

**Go Application (Multi-stage)**:
```dockerfile
# Build stage
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server

# Production stage
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/server .
USER nobody
EXPOSE 8080
CMD ["./server"]
```

---

## Part 9: Troubleshooting Checklist

### Before Building
- [ ] Dockerfile exists in build context
- [ ] Required files exist (package.json, etc.)
- [ ] .dockerignore configured correctly
- [ ] Base image is available and correct

### During Build
- [ ] Build context size is reasonable
- [ ] Each step completes successfully
- [ ] Dependencies install without errors
- [ ] Files are copied in correct order
- [ ] Commands run in correct working directory

### After Build Failure
- [ ] Read error message completely
- [ ] Identify failing step number
- [ ] Check if files exist before use
- [ ] Verify command syntax
- [ ] Check user permissions
- [ ] Review instruction order
- [ ] Test commands locally if possible

### Testing Fixes
- [ ] Build with `--no-cache` to verify
- [ ] Run container to test runtime behavior
- [ ] Check logs for runtime errors
- [ ] Verify exposed ports work
- [ ] Test with production-like data

---

## Assessment-Specific Tips

### 1. Read Logs Systematically
- Start from the beginning to understand context
- Identify the failing step number
- Read the complete error message
- Look for patterns (ENOENT, EACCES, etc.)

### 2. Reconstruct the Dockerfile
- Infer base image from commands (npm → node, pip → python)
- Note the working directory
- Identify dependencies being installed
- Determine application files being copied
- Find the startup command

### 3. Identify Root Cause
- Is it a missing file? (ENOENT)
- Is it a permission issue? (EACCES)
- Is it a missing dependency? (command not found)
- Is it an ordering issue? (using file before copying)
- Is it a network issue? (timeout)

### 4. Fix and Explain
- Make minimal changes to fix the issue
- Explain why the original failed
- Explain why your fix works
- Consider best practices in your solution

### 5. Document Reasoning
- State what you observed in logs
- Explain your diagnosis
- Justify your fix
- Show understanding of Docker concepts

---

## Quick Command Reference for Terminal

```bash
# Build and debug
docker build -t test .
docker build --progress=plain -t test .
docker build --no-cache -t test .

# Inspect image
docker history test
docker inspect test

# Run and debug
docker run --rm test
docker run -it --rm test /bin/sh
docker logs container_name

# Cleanup
docker system prune -f
docker rmi test
```

---

## Final Tips for Success

1. **Stay Calm**: Read logs methodically, don't rush
2. **Be Systematic**: Follow a logical debugging process
3. **Document Everything**: Write down your observations and reasoning
4. **Test Your Fix**: Ensure the corrected Dockerfile actually builds
5. **Apply Best Practices**: Show you understand Docker principles
6. **Explain Clearly**: Make your reasoning easy to follow

**Good luck with your assessment!**
