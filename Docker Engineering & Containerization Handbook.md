
# Docker Engineering

## Definitive Technical Reference, Linux Internals, Containerization, AWS, NVIDIA GPU and Interview Preparation

> A consolidated engineering handbook covering Docker from fundamentals to practical implementation. Designed for beginners, developers, DevOps engineers, cloud engineers and candidates preparing for technical interviews.

**Learning philosophy:** Understand the architecture → Understand the underlying technology → Execute commands → Build applications → Troubleshoot failures → Explain the implementation.

---

# Table of Contents

- 1. Understanding Docker
- 2. Containerization vs Virtualization
- 3. Docker Architecture
- 4. Docker CLI, API and Daemon
- 5. containerd, containerd-shim and runc
- 6. How Docker Works Internally
- 7. Linux Kernel Fundamentals
- 8. Linux Namespaces
- 9. Linux Control Groups
- 10. Container Filesystems and Image Layers
- 11. Images, Containers and Registries
- 12. Dockerfile and Image Building
- 13. BuildKit and Buildx
- 14. Multi-Stage Builds
- 15. Docker Networking
- 16. Docker Storage and Volumes
- 17. Docker Compose
- 18. Container Security
- 19. Resource Management and Monitoring
- 20. Docker Deployment on AWS
- 21. NVIDIA GPU Containerization
- 22. AI and Machine Learning Containerization
- 23. Troubleshooting and Debugging
- 24. Hands-on Training Environment
- 25. Five Core Hands-on Labs
- 26. AWS Deployment Exercises
- 27. NVIDIA GPU Exercises
- 28. Docker Interview Preparation
- 29. Command Reference Cheat Sheet
- 30. Knowledge Assessment
- 31. Official Documentation and References

---

# 1. Understanding Docker

## 1.1 What is Docker?

Docker is a containerization platform used to package, distribute and execute applications in isolated environments called containers.

A Docker container contains the application, its dependencies, libraries, configuration and runtime requirements.

The primary purpose is to ensure that an application behaves consistently across development, testing and production environments.

For example, imagine developing a Python application requiring:

- Python 3.12.
- FastAPI.
- Specific Python packages.
- Application configuration.
- System-level libraries.

Without containerization, these dependencies must be installed and maintained separately on every machine.

With Docker, these requirements are packaged into an image, which can be used to create containers across compatible environments.

## 1.2 Why Docker?

Traditional application deployment introduces several challenges:

|Challenge|Docker solution|
|---|---|
|Different software versions|Package dependencies with the application|
|Environment inconsistencies|Standardized container images|
|Dependency conflicts|Isolated execution environments|
|Complex installation|Repeatable image-based deployment|
|Difficult application distribution|Container registries|
|Scaling application instances|Run multiple containers|
|Deployment differences|Consistent runtime configuration|

Docker does not eliminate every infrastructure or compatibility problem. Kernel compatibility, CPU architecture, external dependencies, networking and configuration must still be considered.

## 1.3 Where Docker is used

Docker is commonly used for:

- Web application deployment.
- Microservices.
- API development.
- Databases and supporting services.
- CI/CD pipelines.
- Development environments.
- Machine learning applications.
- AI inference services.
- Testing and integration environments.

## 1.4 Basic Docker example

bash

```
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx
```

What happens?

1. Docker checks whether the Nginx image is available locally.
2. If unavailable, it downloads the image.
3. Docker creates a container.
4. The container receives its isolated execution environment.
5. Nginx starts inside the container.
6. Host port 8080 is mapped to container port 80.

Test:

bash

```
curl http://localhost:8080
```

---

# 2. Containerization vs Virtualization

## 2.1 Virtual Machines

A virtual machine uses a hypervisor to virtualize hardware resources.

Each VM generally contains:

- Virtual CPU.
- Virtual memory.
- Virtual disk.
- Guest operating system.
- Application and dependencies.

The guest operating system has its own kernel.

Examples of hypervisors include VMware, Hyper-V and KVM.

## 2.2 Containers

Containers use operating-system-level virtualization.

On Linux, containers are isolated processes that share the host kernel.

They do not normally contain an independent operating system kernel.

They use Linux kernel capabilities such as namespaces and cgroups to provide isolation and resource management.

## 2.3 Architectural comparison

mermaid

```
flowchart TB
    subgraph VM["Virtual Machine Architecture"]
        H1[Physical Hardware]
        HV[Hypervisor]
        VM1[Virtual Machine 1]
        VM2[Virtual Machine 2]
        OS1[Guest OS 1]
        OS2[Guest OS 2]
        A1[Application 1]
        A2[Application 2]

        H1 --> HV
        HV --> VM1
        HV --> VM2
        VM1 --> OS1 --> A1
        VM2 --> OS2 --> A2
    end

    subgraph CT["Container Architecture"]
        H2[Physical Hardware]
        K[Host Operating System and Kernel]
        D[Container Runtime]
        C1[Container 1]
        C2[Container 2]
        P1[Application 1]
        P2[Application 2]

        H2 --> K --> D
        D --> C1 --> P1
        D --> C2 --> P2
    end
```

## 2.4 Comparison

|Feature|Container|Virtual Machine|
|---|---|---|
|Virtualization|OS-level|Hardware-level|
|Kernel|Shared host kernel|Independent guest kernel|
|Startup|Generally faster|Generally slower|
|Resource overhead|Generally lower|Generally higher|
|Isolation|Process/kernel isolation|Hardware virtualization|
|OS flexibility|Requires compatible kernel|Supports different guest OS kernels|
|Portability|Image-based|VM-image-based|
|Common usage|Application deployment|Full OS environments|

## 2.5 Advantages of containers

- Faster application startup.
- Lower overhead in many workloads.
- Consistent application packaging.
- Efficient resource utilization.
- Easier deployment automation.
- Repeatable development environments.
- Simplified application distribution.

## 2.6 Important limitations

Containers are not lightweight VMs with independent kernels.

A Linux container requires a compatible Linux kernel environment.

On Windows and macOS, Docker Desktop generally uses a Linux virtual machine to run Linux containers.

Containers also share the host kernel attack surface, so appropriate security controls remain essential.

---

# 3. Docker Architecture

Docker follows a client-server architecture.

The major components are:

1. Docker CLI.
2. Docker API.
3. Docker daemon.
4. containerd.
5. containerd-shim.
6. runc.
7. Linux kernel.

## 3.1 Architecture diagram

mermaid

```
flowchart TD
    U[Developer]
    CLI[Docker CLI]
    API[Docker Engine API]
    D[dockerd]
    C[containerd]
    S[containerd-shim]
    R[runc]
    K[Linux Kernel]
    P[Container Process]

    U --> CLI
    CLI --> API
    API --> D
    D --> C
    C --> S
    S --> R
    R --> K
    K --> P
```

This is a conceptual representation. Exact process interactions and runtime implementations can vary by Docker and containerd version.

## 3.2 Docker CLI

The Docker CLI is the interface through which users interact with Docker.

Examples:

bash

```
docker run nginx
docker ps
docker images
docker stop container-name
docker logs container-name
```

The CLI itself does not create Linux namespaces or directly manage container processes.

It communicates with the Docker Engine API.

## 3.3 Docker API

The Docker Engine API provides an interface for interacting with Docker.

The CLI uses this API to request operations such as:

- Image creation.
- Container creation.
- Container execution.
- Network management.
- Volume management.

The API can also be used by automation tools and other applications.

## 3.4 Docker daemon

The Docker daemon is the background process called:

bash

```
dockerd
```

It manages Docker resources, including:

- Images.
- Containers.
- Networks.
- Volumes.
- Build operations.

Check the daemon:

bash

```
systemctl status docker
```

Inspect the process:

bash

```
ps aux | grep dockerd
```

## 3.5 Docker socket

On typical Linux installations, Docker CLI communicates with the daemon through:

text

```
/var/run/docker.sock
```

Inspect:

bash

```
ls -l /var/run/docker.sock
```

The Docker socket is security-sensitive.

Access to it can allow a user to create privileged containers or mount host filesystems. Consequently, access can effectively grant root-equivalent control over the host.

---

# 4. Docker CLI, API and Daemon

## 4.1 How communication works

When a user executes:

bash

```
docker run nginx
```

The following happens:

1. Docker CLI parses the command.
2. CLI constructs an API request.
3. Request is sent to the Docker daemon.
4. The daemon checks image availability.
5. The daemon retrieves the image if required.
6. The daemon coordinates container creation through containerd.
7. The runtime prepares the container.
8. The Linux kernel creates the isolated process environment.
9. The container process starts.
10. Docker reports the resulting status.

## 4.2 Communication methods

Docker CLI can communicate with the daemon through:

- Unix domain sockets.
- TCP connections.
- SSH-based Docker contexts.

Example:

bash

```
docker context ls
```

Inspect current context:

bash

```
docker context show
```

The default Linux socket is commonly:

text

```
unix:///var/run/docker.sock
```

Remote TCP access must be appropriately secured, preferably using authenticated and encrypted connections.

---

# 5. containerd, containerd-shim and runc

This is one of the most important architectural topics.

## 5.1 What is containerd?

containerd is an industry-standard container runtime daemon responsible for managing container lifecycle operations.

It handles:

- Image transfer.
- Image management.
- Container lifecycle.
- Filesystem snapshots.
- Runtime integration.
- Container execution management.

Docker Engine uses containerd as part of its container execution architecture.

containerd is also used independently by other container platforms.

## 5.2 What is containerd-shim?

The shim process sits between containerd and the container process.

It helps manage the container process independently of the containerd daemon's lifecycle.

Responsibilities include:

- Managing the container process.
- Maintaining process lifecycle information.
- Handling process I/O.
- Reporting exit status.
- Supporting runtime management.

This separation means the container process does not need to be directly owned by the long-running containerd daemon.

## 5.3 What is runc?

runc is a low-level OCI-compatible runtime.

It implements operations for creating and starting containers according to the Open Container Initiative Runtime Specification.

It works with Linux kernel facilities to establish the container execution environment.

These include:

- Namespaces.
- Cgroups.
- Mount configuration.
- Process execution.
- Security-related settings.

runc is generally involved in initial container creation and startup rather than continuously supervising the running application.

## 5.4 Comparison

|Component|Main responsibility|
|---|---|
|Docker CLI|User interface|
|Docker API|Communication interface|
|dockerd|Docker resource management|
|containerd|Container lifecycle management|
|containerd-shim|Container process supervision|
|runc|OCI container creation and startup|
|Linux kernel|Process isolation and resource enforcement|

## 5.5 Why separate these components?

Separation provides:

- Modularity.
- Reusable runtime components.
- Independent lifecycle management.
- Integration with different container management platforms.
- Standardized runtime interfaces.

**Important:** containerd and runc are not competing products. They operate at different levels of the container execution stack.

---

# 6. How Docker Works Internally

Consider the following command:

bash

```
docker run -d --name my-nginx -p 8080:80 nginx
```

## 6.1 Execution lifecycle

### Stage 1: Command submission

The CLI parses the command and sends an API request to Docker daemon.

### Stage 2: Image resolution

Docker checks the local image store.

If the image is unavailable, Docker retrieves the required image from the configured registry.

### Stage 3: Container configuration

Docker prepares the container configuration, including:

- Environment variables.
- Command and arguments.
- Network settings.
- Storage mounts.
- Resource restrictions.
- Security configuration.

### Stage 4: Container creation

Docker delegates container lifecycle operations through containerd.

containerd prepares the necessary image snapshot and container metadata.

### Stage 5: Runtime execution

The runtime receives the OCI configuration and creates the container process environment.

### Stage 6: Linux kernel isolation

Linux provides the mechanisms required to isolate and manage the process.

### Stage 7: Application execution

The Nginx process starts.

### Stage 8: Networking

Docker configures the requested port publishing and associated network rules.

### Stage 9: Monitoring

Docker can retrieve container status, logs and resource statistics.

## 6.2 Execution flow

mermaid

```
sequenceDiagram
    participant U as User
    participant CLI as Docker CLI
    participant D as dockerd
    participant C as containerd
    participant R as Runtime
    participant K as Linux Kernel

    U->>CLI: docker run nginx
    CLI->>D: API request
    D->>D: Resolve image
    D->>C: Container lifecycle request
    C->>C: Prepare snapshot and configuration
    C->>R: Create container
    R->>K: Configure isolation and execute process
    K-->>R: Process started
    R-->>C: Execution result
    C-->>D: Container status
    D-->>CLI: Operation result
```

---

# 7. Linux Kernel Fundamentals

Understanding Linux is essential for understanding containers.

Docker does not independently implement operating-system-level isolation. It relies heavily on Linux kernel features.

The most important concepts are:

|Linux mechanism|Purpose|
|---|---|
|Namespaces|Resource isolation|
|Cgroups|Resource control and accounting|
|Capabilities|Fine-grained privileges|
|Seccomp|System-call filtering|
|LSM|Mandatory access control frameworks|
|Overlay filesystems|Layered filesystem implementation|
|Virtual Ethernet|Container network connectivity|
|Netfilter|Packet filtering and NAT|

## 7.1 Linux process model

A container is fundamentally a collection of processes running with an isolated configuration.

The container's main application process is commonly PID 1 inside its PID namespace.

Inspect processes:

bash

```
ps aux
```

Inspect process information:

bash

```
cat /proc/1/status
```

Inspect namespaces:

bash

```
ls -l /proc/1/ns/
```

## 7.2 Why Linux knowledge matters

When a container fails, the underlying cause might be:

- A process failure.
- A namespace configuration issue.
- A cgroup resource restriction.
- A filesystem permission issue.
- A missing capability.
- A network routing issue.
- A kernel compatibility problem.

Understanding these mechanisms makes troubleshooting significantly easier.

---

# 8. Linux Namespaces

Namespaces provide isolation by making global system resources appear different to processes belonging to different namespaces.

They are one of the fundamental mechanisms used to implement Linux containers.

## 8.1 Types of namespaces

|Namespace|Purpose|
|---|---|
|PID|Process ID isolation|
|NET|Network stack isolation|
|MNT|Mount point isolation|
|UTS|Hostname and domain isolation|
|IPC|Inter-process communication isolation|
|USER|User and group ID isolation|
|CGROUP|Cgroup namespace view|
|TIME|Time namespace isolation|

## 8.2 PID namespace

Provides isolated process ID visibility.

A process can appear as PID 1 inside a container while having a different PID on the host.

## 8.3 NET namespace

Provides an isolated network environment.

A container can have its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- Network rules.
- Socket namespace.

## 8.4 MNT namespace

Provides an isolated view of mount points.

This allows containers to have their own filesystem mount configuration.

## 8.5 UTS namespace

Allows a container to have its own hostname.

Example:

bash

```
docker run --rm ubuntu hostname
```

## 8.6 USER namespace

Maps user and group IDs between the container and host.

This can help reduce the privileges available to container processes.

## 8.7 Practical inspection

bash

```
lsns
```

Inspect a container:

bash

```
docker inspect <container>
```

Find the host PID:

bash

```
docker inspect -f '{{.State.Pid}}' <container>
```

Inspect its namespaces:

bash

```
sudo ls -l /proc/<host-pid>/ns/
```

---

# 9. Linux Control Groups

Cgroups are Linux kernel mechanisms for organizing processes and managing their resource consumption.

While namespaces provide isolation, cgroups provide resource control and accounting.

## 9.1 Resources managed by cgroups

- CPU.
- Memory.
- I/O.
- Process counts.
- Other supported kernel resources.

## 9.2 CPU limits

bash

```
docker run -d \
  --name cpu-limited \
  --cpus=1 \
  nginx
```

This configures a CPU quota equivalent to approximately one CPU's worth of execution capacity.

## 9.3 Memory limits

bash

```
docker run -d \
  --name memory-limited \
  --memory=512m \
  nginx
```

## 9.4 Process limits

bash

```
docker run -d \
  --name process-limited \
  --pids-limit=100 \
  nginx
```

## 9.5 Inspect resource configuration

bash

```
docker inspect memory-limited
```

Monitor:

bash

```
docker stats
```

## 9.6 Cgroups v1 vs v2

Linux supports two major cgroup implementations.

|Feature|Cgroups v1|Cgroups v2|
|---|---|---|
|Hierarchy|Multiple hierarchies|Unified hierarchy|
|Resource controllers|Separate arrangements|Unified model|
|Configuration|More fragmented|More consistent|
|Modern Linux|Legacy compatibility|Preferred modern implementation|

Inspect:

bash

```
stat -fc %T /sys/fs/cgroup
```

A `cgroup2fs` result indicates cgroups v2.

---

# 10. Container Filesystems and Image Layers

## 10.1 What is a container filesystem?

A container uses a filesystem assembled from image layers and a writable layer.

Image layers are generally immutable.

When a container is created, Docker provides a writable layer on top of the image.

text

```
          Container
              |
      Writable Layer
              |
      Image Layer 3
              |
      Image Layer 2
              |
      Image Layer 1
              |
         Base Image
```

## 10.2 Copy-on-write

Copy-on-write allows multiple containers to reuse the same read-only image layers.

When a container modifies a file, the storage implementation handles the modification in its writable layer.

This avoids independently copying the entire image for every container.

## 10.3 OverlayFS

OverlayFS is a union filesystem that combines multiple directories into a unified filesystem view.

Traditional Docker installations commonly use `overlay2`.

However, newer Docker Engine installations can use the containerd image store and snapshotters.

Do not assume every Docker installation uses the same storage backend.

## 10.4 Important distinction

There are two separate storage concepts:

1. Image and container layer storage.
2. Application data persistence.

Storage drivers or snapshotters manage image and container filesystem layers.

Volumes and bind mounts provide persistent application storage.

Inspect:

bash

```
docker info
```

---

# 11. Images, Containers and Registries

## 11.1 Docker image

An image is an immutable template used to create containers.

It includes the filesystem layers and configuration required to run an application.

## 11.2 Docker container

A container is an instance created from an image.

It includes:

- Image filesystem.
- Writable layer.
- Process configuration.
- Network configuration.
- Resource configuration.
- Runtime state.

## 11.3 Docker registry

A registry stores and distributes container images.

Examples include:

- Docker Hub.
- Amazon ECR.
- GitHub Container Registry.
- Private container registries.

## 11.4 Image lifecycle

mermaid

```
flowchart LR
    A[Application Source]
    B[Dockerfile]
    C[Docker Build]
    D[Docker Image]
    E[Container Registry]
    F[Deployment Machine]
    G[Running Container]

    A --> B --> C --> D --> E --> F --> G
```

## 11.5 Important commands

bash

```
docker images

docker pull nginx

docker inspect nginx

docker history nginx

docker image ls

docker tag nginx my-nginx:v1
```

## 11.6 Image tags and digests

Tags are human-readable identifiers.

Digests identify image content using a cryptographic hash.

For production deployments, immutable digest references can provide stronger reproducibility than mutable tags such as `latest`.

---

# 12. Dockerfile and Image Building

A Dockerfile contains instructions used to construct a container image.

## 12.1 Important instructions

|Instruction|Purpose|
|---|---|
|FROM|Select base image|
|RUN|Execute build-time commands|
|COPY|Copy files|
|ADD|Copy files or extract supported archives|
|WORKDIR|Set working directory|
|ENV|Define environment variables|
|ARG|Define build-time arguments|
|EXPOSE|Document application port|
|USER|Select execution user|
|CMD|Define default command|
|ENTRYPOINT|Define primary executable|
|HEALTHCHECK|Configure health checking|
|VOLUME|Declare a mount point|

## 12.2 Example Python Dockerfile

dockerfile

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

Build:

bash

```
docker build -t python-api:v1 .
```

Run:

bash

```
docker run -d \
  --name python-api \
  -p 8000:8000 \
  python-api:v1
```

## 12.3 CMD vs ENTRYPOINT

`CMD` specifies a default command or default arguments.

`ENTRYPOINT` defines the primary executable.

They can be combined.

Example:

dockerfile

```
ENTRYPOINT ["python"]
CMD ["app.py"]
```

The default execution becomes:

bash

```
python app.py
```

The JSON or exec form is generally preferred because it avoids introducing an unnecessary shell process and supports correct signal handling.

## 12.4 COPY vs ADD

`COPY` is primarily used to copy files and directories.

`ADD` provides additional functionality, including extraction of supported local tar archives and supported remote-source behavior.

Use `COPY` unless the additional functionality of `ADD` is specifically needed.

## 12.5 Build context

The build context is the collection of files made available to the build process.

Example:

bash

```
docker build -t myapp .
```

The current directory is the build context.

Use `.dockerignore` to exclude unnecessary files.

Example:

text

```
.git
.env
node_modules
__pycache__
venv
*.log
```

Never include credentials unnecessarily in the build context.

---

# 13. BuildKit and Buildx

## 13.1 What is BuildKit?

BuildKit is Docker's modern build backend.

It improves:

- Build performance.
- Caching.
- Parallel execution.
- Build dependency management.
- Build secret handling.
- Advanced build workflows.

## 13.2 What is Buildx?

Buildx is a Docker CLI plugin that provides advanced build functionality through BuildKit.

It supports:

- Multi-platform builds.
- Build cache management.
- Multiple builder configurations.
- Advanced build output options.

## 13.3 Example

bash

```
docker buildx build \
  --platform linux/amd64 \
  -t myapp:v1 .
```

Multi-platform example:

bash

```
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myapp:v1 \
  --push .
```

The build environment must support the requested target platforms, through native builders or appropriate emulation.

---

# 14. Multi-Stage Builds

Multi-stage builds separate compilation or build dependencies from the final runtime image.

## 14.1 Why use them?

A development environment may contain:

- Compilers.
- Build tools.
- SDKs.
- Package managers.
- Development dependencies.

The final application may require only:

- Compiled application.
- Runtime libraries.
- Configuration.

Including every build dependency in the production image increases image size and potentially increases the attack surface.

## 14.2 Example: Go application

dockerfile

```
FROM golang:1.24 AS builder

WORKDIR /src

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN CGO_ENABLED=0 go build -o app .

FROM scratch

COPY --from=builder /src/app /app

ENTRYPOINT ["/app"]
```

## 14.3 How it works

1. The builder stage contains the Go compiler.
2. Application dependencies are downloaded.
3. Source code is compiled.
4. The runtime stage starts from a separate base.
5. Only the compiled executable is copied.
6. The final image does not include the compiler.

## 14.4 Benefits

- Smaller runtime images.
- Reduced unnecessary dependencies.
- Improved security posture.
- Better separation of build and execution.
- Cleaner production deployment.

## 14.5 Important considerations

A minimal runtime image must still contain everything required by the application.

For example, dynamically linked binaries require their runtime libraries.

Certificates, timezone data and configuration files may also be necessary.

---

# 15. Docker Networking

Docker networking allows containers to communicate with one another, the host and external systems.

## 15.1 Networking architecture

On Linux, Docker commonly uses:

- Network namespaces.
- Virtual Ethernet pairs.
- Linux bridges.
- Routing.
- NAT.
- Netfilter rules.

## 15.2 Bridge networking

Bridge is the common default network driver.

A Linux bridge acts like a virtual network switch.

Containers attached to the bridge communicate using their container network interfaces.

Create a network:

bash

```
docker network create app-network
```

Run containers:

bash

```
docker run -d \
  --name web \
  --network app-network \
  nginx
```

Inspect:

bash

```
docker network inspect app-network
```

User-defined bridge networks support automatic DNS resolution between containers.

## 15.3 Default bridge vs user-defined bridge

|Feature|Default bridge|User-defined bridge|
|---|---|---|
|Automatic DNS|Limited|Supported|
|Network isolation|Yes|Yes|
|Container communication|IP-based by default|Name-based|
|Configuration|Default|Customizable|

## 15.4 Host networking

bash

```
docker run --network host nginx
```

On Linux, the container shares the host network namespace.

There is no conventional isolated container network stack or separate port publishing in this mode.

## 15.5 Overlay networking

Overlay networking provides connectivity across multiple Docker hosts.

It is commonly associated with Docker Swarm.

It allows services running on different hosts to communicate over a logical network.

## 15.6 Port mapping

bash

```
docker run -d -p 8080:80 nginx
```

This maps:

text

```
Host Port:      8080
Container Port: 80
```

To restrict access to the host itself:

bash

```
docker run -d -p 127.0.0.1:8080:80 nginx
```

This is useful when an application should not be publicly exposed.

## 15.7 Docker DNS

User-defined networks use Docker's embedded DNS service.

Containers can resolve other containers using their service or container names.

Example:

text

```
web -> database
```

An application can connect to:

text

```
database:5432
```

It does not need to know the database container's IP address.

## 15.8 Networking troubleshooting

bash

```
docker network ls

docker network inspect app-network

docker port <container>

docker inspect <container>

ip addr

ip route

ss -tulpn
```

---

# 16. Docker Storage and Volumes

Containers are replaceable execution environments.

Application data should not depend on the lifetime of a container.

## 16.1 Container writable layer

Data written into the writable container layer is normally lost when the container is removed.

This layer is suitable for temporary application changes, not critical persistent data.

## 16.2 Docker volumes

Volumes are managed by Docker and persist independently of containers.

Create:

bash

```
docker volume create app-data
```

Use:

bash

```
docker run -d \
  --name database \
  -v app-data:/var/lib/postgresql/data \
  postgres
```

## 16.3 Bind mounts

Bind mounts connect a specific host filesystem path to a container.

Example:

bash

```
docker run -d \
  -v "$(pwd)/app:/app" \
  python:3.12
```

Commonly used for development and sharing files between the host and container.

## 16.4 tmpfs

tmpfs provides temporary memory-backed storage on supported Linux environments.

Example:

bash

```
docker run --tmpfs /tmp nginx
```

## 16.5 Comparison

|Feature|Volume|Bind mount|tmpfs|
|---|---|---|---|
|Managed by Docker|Yes|No|Docker-managed mount|
|Host path selection|Docker-managed|User-defined|Memory-backed|
|Persistence|Yes|Yes|No|
|Common usage|Databases|Development files|Temporary data|

## 16.6 Storage troubleshooting

bash

```
docker volume ls

docker volume inspect app-data

docker inspect <container>

df -h

du -sh /var/lib/docker
```

---

# 17. Docker Compose

Docker Compose is used to define and manage multi-container applications through YAML configuration.

Instead of starting each service manually, Compose describes the entire application environment.

## 17.1 Why Compose?

Consider an application containing:

- Nginx.
- FastAPI.
- PostgreSQL.
- Redis.

Each service has its own image, configuration, networking and storage requirements.

Compose allows these services to be managed together.

## 17.2 Architecture

mermaid

```
flowchart TD
    Y[compose.yaml]
    C[Docker Compose CLI]
    A[Docker Engine API]
    D[Docker Engine]
    N[Nginx]
    F[FastAPI]
    P[PostgreSQL]
    R[Redis]

    Y --> C --> A --> D
    D --> N
    D --> F
    D --> P
    D --> R
```

## 17.3 Example Compose configuration

yaml

```
services:
  web:
    image: nginx:stable
    ports:
      - "8080:80"
    depends_on:
      - api

  api:
    build: .
    environment:
      DATABASE_HOST: database
    depends_on:
      database:
        condition: service_healthy

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: appdb
    volumes:
      - database-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  database-data:
```

The database password should be supplied through an appropriate secret-management mechanism rather than committed to source control.

## 17.4 Compose networking

Compose creates an application network by default.

Services can communicate using service names.

For example:

text

```
api -> database:5432
```

This avoids manually configuring container IP addresses.

## 17.5 depends_on

`depends_on` controls service startup ordering.

However, simply specifying a dependency does not necessarily mean that the dependent application is ready to accept requests.

Use health checks and appropriate dependency conditions when readiness matters.

Applications should also implement connection retries because dependencies can fail or restart after startup.

## 17.6 Environment variables

Compose supports variable substitution.

Example:

yaml

```
services:
  api:
    environment:
      APP_ENV: production
```

Values can also be loaded from an environment file.

Do not treat ordinary environment variables or committed `.env` files as secure secret storage.

## 17.7 Compose secrets

Compose supports secrets that are explicitly granted to services.

They are typically mounted under:

text

```
/run/secrets/
```

For production deployments, consider an external secret manager such as AWS Secrets Manager.

## 17.8 Essential commands

bash

```
docker compose up -d

docker compose ps

docker compose logs -f

docker compose exec api sh

docker compose restart

docker compose down

docker compose config

docker compose build
```

---

# 18. Container Security

Containerization does not automatically make applications secure.

Security depends on image construction, privileges, runtime configuration, host protection and deployment practices.

## 18.1 Run as non-root

Avoid running applications as root unless necessary.

Dockerfile:

dockerfile

```
RUN useradd -m appuser

USER appuser
```

## 18.2 Linux capabilities

Linux capabilities divide traditional root privileges into smaller individual permissions.

Docker drops several capabilities by default.

Avoid granting additional capabilities without a clear requirement.

## 18.3 Seccomp

Seccomp restricts the system calls available to a process.

Docker uses a default seccomp profile on supported Linux configurations.

## 18.4 Read-only filesystem

bash

```
docker run --read-only nginx
```

This reduces the ability of an application to modify its container filesystem.

Applications requiring temporary writes may need explicitly configured writable mounts.

## 18.5 Privileged containers

Avoid:

bash

```
docker run --privileged ...
```

Privileged containers receive extensive additional access to host resources.

Use narrowly scoped permissions instead.

## 18.6 Other security practices

- Use trusted base images.
- Scan images for vulnerabilities.
- Pin important dependencies.
- Avoid storing credentials in images.
- Restrict Docker socket access.
- Apply resource limits.
- Keep Docker and host systems updated.
- Use appropriate network segmentation.
- Prefer immutable image references in production.

---

# 19. Resource Management and Monitoring

## 19.1 CPU limits

bash

```
docker run -d --cpus=1 nginx
```

## 19.2 Memory limits

bash

```
docker run -d --memory=512m nginx
```

## 19.3 Process limits

bash

```
docker run -d --pids-limit=100 nginx
```

## 19.4 Monitoring

bash

```
docker stats

docker top <container>

docker inspect <container>

docker logs <container>
```

## 19.5 Logging

Docker supports different logging drivers.

Common examples include:

- `json-file`.
- `local`.
- `journald`.
- `syslog`.
- `fluentd`.

Applications should generally write logs to standard output and standard error so that the container logging system can collect them.

Production deployments should also consider log rotation, retention and centralized log collection.

---

# 20. Docker Deployment on AWS

Docker can run on an AWS EC2 instance like any other compatible Linux host.

For this learning environment, EC2 provides a practical way to understand cloud deployment without introducing Kubernetes or additional orchestration complexity.

## 20.1 AWS architecture

mermaid

```
flowchart TD
    D[Developer]
    B[Docker Build]
    ECR[Amazon ECR]
    EC2[Amazon EC2]
    DOCKER[Docker Engine]
    APP[Application Container]
    SG[Security Group]

    D --> B
    B --> ECR
    ECR --> EC2
    SG --> EC2
    EC2 --> DOCKER --> APP
```

## 20.2 Important AWS concepts

|Service|Purpose|
|---|---|
|EC2|Virtual machine hosting|
|EBS|Persistent block storage|
|Security Groups|Network access control|
|IAM|Identity and permissions|
|ECR|Container image registry|
|CloudWatch|Monitoring and logging|

## 20.3 Installing Docker

Use an Ubuntu EC2 instance and follow the official Docker Engine installation instructions.

Validate:

bash

```
docker version

docker info

docker run hello-world
```

## 20.4 Deploying an application

bash

```
docker run -d \
  --name web \
  -p 80:80 \
  nginx
```

Configure the EC2 Security Group to permit the required inbound traffic.

Do not expose unnecessary ports.

## 20.5 Amazon ECR

Amazon Elastic Container Registry is AWS's managed container image registry.

Typical workflow:

1. Build an image.
2. Create an ECR repository.
3. Authenticate Docker.
4. Tag the image.
5. Push the image.
6. Pull it on EC2.
7. Deploy the container.

Authenticate:

bash

```
aws ecr get-login-password --region <region> |
docker login \
  --username AWS \
  --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

Tag:

bash

```
docker tag myapp:v1 \
  <account-id>.dkr.ecr.<region>.amazonaws.com/myapp:v1
```

Push:

bash

```
docker push \
  <account-id>.dkr.ecr.<region>.amazonaws.com/myapp:v1
```

Use an EC2 IAM instance role with the necessary ECR pull permissions rather than embedding AWS access keys on the machine.

---

# 21. NVIDIA GPU Containerization

This section connects traditional containerization with modern AI infrastructure.

## 21.1 Why GPU containers?

AI and machine learning workloads frequently require specialized hardware acceleration.

Examples include:

- Model inference.
- Deep learning.
- Computer vision.
- Natural language processing.
- Model training.
- Scientific computing.

NVIDIA GPUs provide hardware acceleration through CUDA-compatible software.

## 21.2 GPU container architecture

mermaid

```
flowchart TD
    A[AI Application]
    B[Docker Container]
    C[NVIDIA Container Toolkit]
    D[NVIDIA Driver]
    E[Linux Host]
    F[NVIDIA GPU]

    A --> B --> C
    C --> D
    D --> E
    E --> F
```

The diagram is conceptual: the toolkit integrates GPU devices and required driver components into the container execution environment.

## 21.3 NVIDIA driver

The host machine needs an appropriate NVIDIA driver.

Validate:

bash

```
nvidia-smi
```

This displays GPU information, driver version, memory usage and utilization where supported.

## 21.4 CUDA

CUDA is NVIDIA's parallel computing platform and programming model.

Important components include:

- CUDA driver API.
- CUDA runtime API.
- CUDA libraries.
- CUDA Toolkit.
- GPU compute architecture.

## 21.5 CUDA Toolkit vs NVIDIA driver

These are different components.

The NVIDIA driver provides the host-side interface to GPU hardware.

The CUDA Toolkit provides development tools, libraries and compiler components.

A CUDA container generally needs a compatible host NVIDIA driver, but the host does not necessarily need the full CUDA Toolkit installed.

The CUDA runtime and application libraries can be provided by the container image.

## 21.6 NVIDIA Container Toolkit

The NVIDIA Container Toolkit enables GPU integration with container runtimes.

Its responsibilities include configuring GPU access and making appropriate devices and driver components available inside containers.

Installation reference:

https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

After installation, configure Docker according to NVIDIA's current installation instructions.

Example:

bash

```
sudo nvidia-ctk runtime configure --runtime=docker

sudo systemctl restart docker
```

## 21.7 Running a GPU container

bash

```
docker run --rm \
  --gpus all \
  <compatible-cuda-image> \
  nvidia-smi
```

The machine must have:

- NVIDIA GPU hardware.
- Compatible NVIDIA drivers.
- Docker Engine.
- NVIDIA Container Toolkit.
- Compatible container runtime and CUDA components.

## 21.8 GPU visibility

Docker supports selecting which GPUs are exposed to a container.

For example:

bash

```
docker run --rm --gpus all <cuda-image> nvidia-smi
```

Or select an individual GPU:

bash

```
docker run --rm --gpus '"device=0"' <cuda-image> nvidia-smi
```

## 21.9 GPU compatibility

GPU compatibility involves multiple layers:

1. GPU hardware architecture.
2. Host NVIDIA driver.
3. CUDA runtime.
4. Framework version.
5. Application dependencies.

A container image cannot compensate for an incompatible host driver or missing physical GPU.

---

# 22. AI and Machine Learning Containerization

## 22.1 AI deployment architecture

A typical AI inference service contains:

- API layer.
- Application logic.
- Model loading.
- Inference engine.
- CPU or GPU execution.
- Monitoring.

mermaid

```
flowchart TD
    A[Client Request]
    B[Nginx]
    C[FastAPI]
    D[Model Loader]
    E[Inference Engine]
    F[CPU]
    G[NVIDIA GPU]
    H[Prediction Response]

    A --> B --> C --> D --> E
    E --> F
    E --> G
    F --> H
    G --> H
```

## 22.2 PyTorch

PyTorch is a machine learning framework used for model development and inference.

It can run on CPU or compatible NVIDIA GPU environments.

Basic device selection:

python

```
import torch

device = (
    "cuda" if torch.cuda.is_available()
    else "cpu"
)

print(f"Execution device: {device}")
```

## 22.3 CPU deployment

A standard Linux VM can run CPU-based AI inference.

Example architecture:

text

```
EC2 / Linux VM
      |
Docker Engine
      |
FastAPI Container
      |
PyTorch CPU
      |
AI Model
```

This allows the application architecture and API to be developed before GPU hardware becomes available.

## 22.4 GPU deployment

With suitable hardware:

text

```
GPU-enabled EC2
       |
Docker Engine
       |
NVIDIA Container Toolkit
       |
AI Inference Container
       |
CUDA Runtime
       |
NVIDIA GPU
```

## 22.5 Important NVIDIA container images

Research and understand:

- NVIDIA CUDA images.
- NVIDIA NGC catalog.
- NVIDIA PyTorch containers.
- TensorRT containers.
- Framework-specific inference images.

The correct image depends on the framework, CUDA compatibility, hardware and deployment requirements.

## 22.6 GPU monitoring

bash

```
nvidia-smi

watch -n 1 nvidia-smi

docker stats
```

CPU and container memory metrics alone are insufficient for understanding GPU utilization.

---

# 23. Troubleshooting and Debugging

Troubleshooting should follow a structured process rather than random command execution.

## 23.1 Container not starting

Investigate:

bash

```
docker ps -a

docker logs <container>

docker inspect <container>
```

Possible causes:

- Application startup failure.
- Incorrect command.
- Missing dependencies.
- Incorrect configuration.
- Permission problems.

## 23.2 Container keeps restarting

Investigate:

- Exit code.
- Application logs.
- Health check.
- Restart policy.
- Dependency availability.

## 23.3 Container cannot communicate with another container

Investigate:

bash

```
docker network ls

docker network inspect <network>

docker inspect <container>
```

Check:

- Whether both containers share a network.
- DNS resolution.
- Application listening address.
- Container port.
- Firewall and routing rules.

## 23.4 Application inaccessible externally

Investigate:

- Docker port publishing.
- Host firewall.
- Cloud Security Groups.
- Application listening interface.
- Host port conflicts.

## 23.5 Database data disappears

Investigate:

- Whether a volume was mounted.
- Whether the correct data directory was mounted.
- Volume configuration.
- Permissions.
- Container recreation behavior.

## 23.6 Container memory exhaustion

Investigate:

bash

```
docker stats

docker inspect <container>

dmesg
```

Look for:

- Memory limits.
- OOM events.
- Application memory leaks.
- Excessive concurrency.

## 23.7 GPU unavailable

Investigate:

bash

```
nvidia-smi

docker info

docker run --rm --gpus all <cuda-image> nvidia-smi
```

Check hardware, host driver, toolkit installation, runtime configuration and CUDA compatibility.

---

# 24. Hands-on Training Environment

The learning environment should be designed around a standard Linux VM.

This avoids making GPU hardware or AWS access a prerequisite for understanding Docker.

## 24.1 Recommended environment

|Component|Recommendation|
|---|---|
|Hypervisor|VirtualBox, VMware or another VM platform|
|Operating system|Ubuntu Server LTS|
|CPU|2–4 vCPUs|
|RAM|4–8 GB|
|Storage|30–50 GB|
|Container runtime|Docker Engine|
|Orchestration|Docker Compose|
|Development|Python and FastAPI|
|Database|PostgreSQL|
|Cache|Redis|

Actual resource requirements depend on the number and size of containers.

## 24.2 Three execution environments

### Environment A: Standard Linux VM

Used for:

- Docker fundamentals.
- Linux namespaces.
- Cgroups.
- Docker networking.
- Volumes.
- Dockerfiles.
- Multi-stage builds.
- Docker Compose.
- Security.
- CPU-based AI inference.

### Environment B: AWS EC2

Used for:

- Cloud deployment.
- Security Groups.
- IAM.
- ECR.
- Remote image distribution.
- Application deployment.

### Environment C: NVIDIA GPU VM

Used later for:

- GPU driver validation.
- NVIDIA Container Toolkit.
- CUDA containers.
- PyTorch GPU inference.
- GPU monitoring.

**Important:** A standard VM can be used to learn the NVIDIA installation workflow and understand the configuration, but it cannot validate actual GPU execution without compatible GPU hardware.

---

# 25. Five Core Hands-on Labs

These five labs form the main learning and interview preparation track.

Each lab should have a scenario, implementation, validation, troubleshooting and final explanation.

## Lab 1 – Docker Fundamentals and Linux Internals

**Scenario:** You have been assigned a Linux machine and need to deploy an application using Docker.

Tasks:

1. Install Docker Engine.
2. Verify the Docker daemon.
3. Run hello-world.
4. Start an Nginx container.
5. Inspect container configuration.
6. Identify the container's host PID.
7. Inspect namespaces.
8. Investigate cgroups.
9. Inspect Docker processes.
10. Stop and remove the container.

Key commands:

bash

```
docker version

docker info

docker run hello-world

docker run -d --name web nginx

docker ps

docker inspect web

docker top web

docker logs web

docker stop web

docker rm web
```

**Expected learning:** Explain how a Docker command results in an isolated Linux process.

## Lab 2 – Dockerfile, Image Optimization and Multi-Stage Builds

**Scenario:** A developer has a Python or Go application that needs to be packaged for deployment.

Tasks:

1. Create an application.
2. Write a Dockerfile.
3. Build the image.
4. Run the application.
5. Inspect image layers.
6. Implement multi-stage builds.
7. Compare image sizes.
8. Optimize the build context.
9. Configure a non-root user.
10. Validate the final application.

Key commands:

bash

```
docker build -t application:v1 .

docker images

docker history application:v1

docker inspect application:v1

docker run -d -p 8000:8000 application:v1
```

**Expected learning:** Understand how images are built, cached, optimized and distributed.

## Lab 3 – Docker Networking and Persistent Storage

**Scenario:** A web application needs to communicate with a database while preserving application data.

Tasks:

1. Create a user-defined bridge network.
2. Start a database container.
3. Start an application container.
4. Connect both containers to the network.
5. Test DNS resolution.
6. Test service connectivity.
7. Publish an application port.
8. Create a persistent volume.
9. Restart the database container.
10. Verify data persistence.

Key commands:

bash

```
docker network create backend

docker volume create database-data

docker network ls

docker volume ls

docker network inspect backend

docker volume inspect database-data
```

**Expected learning:** Explain container networking, DNS, port mapping and persistent storage.

## Lab 4 – Multi-Container Applications Using Docker Compose

**Scenario:** Deploy a complete application containing Nginx, FastAPI, PostgreSQL and Redis.

Tasks:

1. Create the application.
2. Write a Dockerfile.
3. Create `compose.yaml`.
4. Configure services.
5. Configure environment variables.
6. Configure internal networking.
7. Configure database persistence.
8. Add health checks.
9. Configure startup dependencies.
10. Start and troubleshoot the application.

Key commands:

bash

```
docker compose config

docker compose build

docker compose up -d

docker compose ps

docker compose logs -f

docker compose exec api sh

docker compose down
```

**Expected learning:** Understand how multi-container applications are configured, deployed and managed.

## Lab 5 – Production Troubleshooting and Container Security

**Scenario:** You are responsible for an application that works in development but fails after deployment.

Introduce controlled failures such as:

- Incorrect port mapping.
- Missing environment variables.
- Application startup failure.
- Incorrect database hostname.
- Missing volume mount.
- Incorrect filesystem permissions.
- Memory exhaustion.
- Unhealthy application dependency.

Tasks:

1. Identify the failure.
2. Inspect container state.
3. Review logs.
4. Inspect container configuration.
5. Inspect networking.
6. Investigate resource limits.
7. Identify root cause.
8. Apply a correction.
9. Validate application recovery.
10. Document the incident.

**Expected learning:** Demonstrate systematic debugging and production-level operational understanding.

---

# 26. AWS Deployment Exercises

These exercises extend the five core labs.

## Exercise 1 – EC2 deployment

Deploy the application on an Ubuntu EC2 instance.

Understand:

- Instance configuration.
- SSH access.
- Docker installation.
- Security Groups.
- Port publishing.
- Application access.

## Exercise 2 – ECR integration

Push the locally built application image to Amazon ECR.

Understand:

- Repository creation.
- IAM permissions.
- Authentication.
- Image tagging.
- Image pushing.
- Image pulling.

## Exercise 3 – Remote deployment

Pull the image from ECR onto EC2 and deploy it using Docker Compose.

Validate application connectivity and inspect logs.

---

# 27. NVIDIA GPU Exercises

These are optional extensions of the core learning track.

## Exercise 1 – Understand the GPU execution environment

On a standard VM:

- Understand NVIDIA drivers.
- Understand CUDA.
- Study NVIDIA Container Toolkit.
- Review GPU container configuration.
- Inspect Docker GPU options.

Actual hardware execution is not possible without compatible GPU hardware.

## Exercise 2 – CPU inference deployment

Build a FastAPI inference application using CPU-compatible PyTorch.

Validate:

python

```
import torch

print(torch.cuda.is_available())
```

Expected result on a standard VM:

text

```
False
```

The application should still execute using CPU.

## Exercise 3 – GPU inference deployment

On a compatible NVIDIA GPU host:

1. Install the NVIDIA driver.
2. Validate `nvidia-smi`.
3. Install NVIDIA Container Toolkit.
4. Configure Docker.
5. Test GPU visibility.
6. Deploy the AI application.
7. Validate CUDA execution.
8. Monitor GPU memory and utilization.

Expected result:

text

```
True
```

The result assumes the container has compatible CUDA-enabled PyTorch dependencies and actual GPU access.

---

# 28. Docker Interview Preparation

## 28.1 Top 30 interview questions

|No.|Question|Key concept|
|---|---|---|
|1|What is Docker?|Containerization|
|2|Why do we need Docker?|Portability|
|3|Containers vs VMs?|Kernel sharing|
|4|Explain Docker architecture.|Client-server|
|5|What is Docker daemon?|dockerd|
|6|How does Docker CLI communicate with daemon?|Docker API|
|7|What is containerd?|Lifecycle management|
|8|What is runc?|OCI runtime|
|9|What is containerd-shim?|Process supervision|
|10|What are namespaces?|Isolation|
|11|What are cgroups?|Resource control|
|12|What is an image?|Immutable template|
|13|What is a container?|Image instance|
|14|What are image layers?|Layered filesystem|
|15|What is OverlayFS?|Union filesystem|
|16|What is Dockerfile?|Image construction|
|17|COPY vs ADD?|File operations|
|18|CMD vs ENTRYPOINT?|Process execution|
|19|What is build context?|Build input|
|20|What is BuildKit?|Build backend|
|21|What is multi-stage build?|Build optimization|
|22|What is bridge networking?|Container networking|
|23|Bridge vs host networking?|Network isolation|
|24|What is overlay networking?|Multi-host networking|
|25|Volumes vs bind mounts?|Persistence|
|26|What is Docker Compose?|Multi-container management|
|27|How do you troubleshoot a failed container?|Debugging|
|28|How do you limit container resources?|cgroups|
|29|How do you secure Docker containers?|Runtime security|
|30|How do you deploy Docker on AWS?|EC2 and ECR|

## 28.2 Ten deeper technical questions

1. Explain the complete execution lifecycle of `docker run`.
2. How does Docker use Linux namespaces to isolate processes?
3. How do cgroups enforce memory and CPU limits?
4. What happens when a container modifies a file from an image layer?
5. How does Docker configure bridge networking and port forwarding?
6. Why does containerd use shims?
7. How do multi-stage builds reduce production image size?
8. How does Docker Compose handle service dependencies and health checks?
9. How does NVIDIA Container Toolkit expose GPU resources to containers?
10. How would you design a CPU/GPU-compatible AI inference deployment?

## 28.3 Ten scenario-based questions

1. A container is running, but the application is not accessible. How would you troubleshoot it?
2. A container exits immediately after starting. What would you investigate?
3. Two containers cannot communicate. What could be wrong?
4. Database data disappears after container recreation. Why?
5. Your Docker image is excessively large. How would you optimize it?
6. Docker builds are taking too long. How would you improve them?
7. Your application gets killed unexpectedly. How would you investigate memory usage?
8. Your application works locally but fails on EC2. What would you check?
9. An application cannot connect to PostgreSQL through Docker Compose. How would you troubleshoot it?
10. A GPU works on the host but is unavailable inside the container. What would you investigate?

## 28.4 Five architecture questions

1. Explain the interaction between Docker CLI, dockerd, containerd and runc.
2. Explain the relationship between namespaces, cgroups and container security.
3. Design a multi-container application using Compose.
4. Design a Docker-based deployment architecture on AWS.
5. Design an AI inference service supporting both CPU and NVIDIA GPU execution.

---

# 29. Command Reference Cheat Sheet

## 29.1 Docker fundamentals

|Command|Purpose|
|---|---|
|`docker version`|Version information|
|`docker info`|Engine configuration|
|`docker ps`|Running containers|
|`docker ps -a`|All containers|
|`docker images`|List images|
|`docker pull nginx`|Download image|
|`docker run nginx`|Create and run container|
|`docker create nginx`|Create container|
|`docker start <id>`|Start container|
|`docker stop <id>`|Stop container|
|`docker restart <id>`|Restart container|
|`docker rm <id>`|Remove container|
|`docker rmi <id>`|Remove image|
|`docker logs <id>`|View logs|
|`docker inspect <id>`|Inspect resource|
|`docker exec -it <id> sh`|Enter container|
|`docker stats`|Resource usage|
|`docker top <id>`|View container processes|

## 29.2 Image commands

bash

```
docker build -t app:v1 .

docker images

docker history app:v1

docker inspect app:v1

docker tag app:v1 app:v2

docker save -o app.tar app:v1

docker load -i app.tar

docker push repository/app:v1

docker pull repository/app:v1
```

## 29.3 Networking commands

bash

```
docker network ls

docker network create app-network

docker network inspect app-network

docker network connect app-network container

docker network disconnect app-network container

docker network rm app-network

docker port container
```

## 29.4 Volume commands

bash

```
docker volume ls

docker volume create app-data

docker volume inspect app-data

docker volume rm app-data

docker volume prune
```

## 29.5 Compose commands

bash

```
docker compose up -d

docker compose down

docker compose ps

docker compose logs -f

docker compose build

docker compose pull

docker compose restart

docker compose config

docker compose exec api sh
```

## 29.6 Linux commands

bash

```
ps aux

lsns

findmnt

mount

ip addr

ip route

ss -tulpn

systemctl status docker

journalctl -u docker

df -h

free -h

cat /proc/1/status
```

## 29.7 AWS commands

bash

```
aws sts get-caller-identity

aws ecr describe-repositories

aws ecr create-repository \
  --repository-name myapp \
  --region <region>

aws ecr get-login-password \
  --region <region>

docker push <ecr-uri>

docker pull <ecr-uri>
```

## 29.8 NVIDIA commands

bash

```
nvidia-smi

watch -n 1 nvidia-smi

lspci | grep -i nvidia

docker info

docker run --rm --gpus all <cuda-image> nvidia-smi
```

---

# 30. Knowledge Assessment

Use these checkpoints to verify understanding.

## Fundamentals

- [ ] Can explain Docker and containerization.
- [ ] Can compare containers and VMs.
- [ ] Can explain Docker's advantages and limitations.

## Architecture

- [ ] Can explain Docker CLI and API.
- [ ] Can explain dockerd.
- [ ] Can explain containerd.
- [ ] Can explain containerd-shim.
- [ ] Can explain runc.
- [ ] Can describe the container creation lifecycle.

## Linux internals

- [ ] Can explain Linux namespaces.
- [ ] Can explain PID and network namespaces.
- [ ] Can explain cgroups.
- [ ] Can distinguish namespaces and cgroups.
- [ ] Can explain layered filesystems.

## Image engineering

- [ ] Can write a Dockerfile.
- [ ] Can explain image layers.
- [ ] Can explain build context.
- [ ] Can use BuildKit.
- [ ] Can create multi-stage builds.
- [ ] Can optimize image size.

## Networking and storage

- [ ] Can create custom bridge networks.
- [ ] Can explain DNS resolution.
- [ ] Can explain port publishing.
- [ ] Can configure volumes.
- [ ] Can troubleshoot connectivity.

## Compose and security

- [ ] Can deploy multi-container applications.
- [ ] Can configure health checks.
- [ ] Can manage dependencies.
- [ ] Can configure persistent storage.
- [ ] Can explain container security.

## Cloud and AI

- [ ] Can deploy Docker on EC2.
- [ ] Can push and pull images using ECR.
- [ ] Can explain IAM integration.
- [ ] Can explain CUDA and NVIDIA drivers.
- [ ] Can configure NVIDIA Container Toolkit.
- [ ] Can deploy CPU-based AI inference.
- [ ] Can explain GPU inference deployment.

---

# 31. Official Documentation and References

The following documentation should be treated as the primary technical reference when implementing the concepts in this handbook.

## Docker

- [Docker Engine Architecture](https://docs.docker.com/engine/)
- Docker Installation
- Docker CLI Reference
- [Docker Networking](https://docs.docker.com/engine/network/)
- Docker Storage
- Docker BuildKit
- [Docker Build Best Practices](https://docs.docker.com/build/building/best-practices/)
- [Docker Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)
- Docker Compose
- Docker Security

## Linux and Container Internals

- Linux Kernel Documentation
- Linux Namespaces
- Linux Cgroups
- Linux Capabilities
- Linux Seccomp

## OCI and Container Runtimes

- Open Container Initiative
- OCI Runtime Specification
- OCI Image Specification
- containerd
- runc

## AWS

- Amazon EC2 Documentation
- Amazon ECR Documentation
- AWS IAM Documentation
- AWS CLI Documentation

## NVIDIA and AI

- NVIDIA Container Toolkit
- NVIDIA CUDA Documentation
- CUDA Compatibility
- NVIDIA NGC Catalog
- NVIDIA PyTorch Containers
- PyTorch Documentation

---

# Final Objective

By completing this handbook and its practical exercises, the learner should be able to understand Docker beyond simply remembering commands.

The intended outcome is the ability to:

1. Explain Docker architecture from the client to the Linux kernel.
2. Understand how containerd and runc participate in container execution.
3. Explain how Linux namespaces and cgroups provide container isolation and resource management.
4. Understand images, layers, filesystems and container lifecycle.
5. Build efficient images using Dockerfiles and multi-stage builds.
6. Design container networking and persistent storage.
7. Deploy complete applications using Docker Compose.
8. Apply container security and troubleshooting practices.
9. Deploy applications using AWS EC2 and Amazon ECR.
10. Understand NVIDIA GPU integration and CUDA-based containers.
11. Package AI applications for CPU and GPU inference.
12. Confidently answer conceptual, architectural and scenario-based interview questions.

**The ultimate goal is not just to know Docker commands. It is to understand what Docker is doing underneath, why it works, how to build applications with it and how to troubleshoot it in real engineering environments.**