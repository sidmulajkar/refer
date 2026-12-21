# Docker Engineering

## Definitive Technical Reference, Linux Internals, Containerization, AWS, NVIDIA GPU, CUDA and Interview Preparation

> A consolidated engineering handbook covering Docker from fundamentals to practical implementation. Designed for beginners, developers, DevOps engineers, cloud engineers and candidates preparing for technical interviews.

**Learning philosophy:** Understand the architecture → Understand the underlying technology → Execute commands → Build applications → Troubleshoot failures → Explain the implementation.

---

# Table of Contents

## Part I – Docker Foundations

1. Understanding Docker
2. Containerization vs Virtualization
3. Docker Architecture
4. Docker CLI, API and Daemon
5. containerd, containerd-shim and runc
6. How Docker Works Internally

## Part II – Linux and Container Internals

7. Linux Kernel Fundamentals
8. Linux Namespaces
9. Linux Control Groups
10. Container Filesystems and Image Layers

## Part III – Docker Engineering

11. Images, Containers and Registries
12. Dockerfile and Image Building
13. BuildKit and Buildx
14. Multi-Stage Builds
15. Docker Networking
16. Docker Storage and Volumes
17. Docker Compose
18. Container Security
19. Resource Management, Monitoring and Logging

## Part IV – Deployment and Advanced Applications

20. Docker Deployment on AWS
21. NVIDIA GPU Containerization
22. AI and Machine Learning Containerization
23. Troubleshooting and Debugging

## Part V – Hands-on Training

24. Hands-on Training Environment
25. Five Core Hands-on Labs
26. AWS Deployment Exercises
27. NVIDIA GPU Exercises

## Part VI – Interview and Reference

28. Docker Interview Preparation
29. Command Reference Cheat Sheet
30. Knowledge Assessment
31. Official Documentation and References

---

# Part I – Docker Foundations

# 1. Understanding Docker

## 1.1 What is Docker?

Docker is a containerization platform used to package, distribute and execute applications in isolated environments called containers.

A container packages an application together with its dependencies, libraries, configuration and runtime requirements.

The primary objective is to make application execution consistent across different environments.

Consider a Python application requiring:

- Python 3.x.
- FastAPI.
- Specific Python packages.
- System-level libraries.
- Application configuration.

Without containerization, these dependencies must be installed and maintained separately on every machine.

With Docker, the application environment can be described through a Dockerfile, built into an image and distributed through a container registry.

That image can subsequently be used to create containers on compatible systems.

## 1.2 Why do we need Docker?

Traditional application deployment introduces several challenges.

|Challenge|Docker solution|
|---|---|
|Different software versions|Package dependencies with the application|
|Environment inconsistencies|Standardized container images|
|Dependency conflicts|Isolated execution environments|
|Complex installation|Repeatable image-based deployment|
|Difficult distribution|Container registries|
|Scaling application instances|Run multiple containers|
|Deployment differences|Consistent application packaging|

Docker does not eliminate every infrastructure problem.

Kernel compatibility, CPU architecture, external services, networking, configuration and resource availability must still be considered.

## 1.3 Where is Docker used?

Common applications include:

- Web application deployment.
- Microservices.
- REST APIs.
- Databases and supporting services.
- CI/CD pipelines.
- Development environments.
- Testing and integration environments.
- Machine learning applications.
- AI inference services.

## 1.4 Docker's fundamental building blocks

|Component|Meaning|
|---|---|
|Dockerfile|Instructions for building an image|
|Image|Packaged application filesystem and configuration|
|Container|Running or stopped instance created from an image|
|Registry|Repository for storing and distributing images|
|Volume|Persistent storage managed by Docker|
|Network|Communication environment for containers|
|Docker Engine|Platform responsible for managing Docker resources|
|Docker Compose|Tool for defining and managing multi-container applications|

## 1.5 First Docker application

Execute:

bash

```
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx
```

What happens?

1. Docker CLI receives the command.
2. The CLI sends a request to the Docker Engine API.
3. Docker checks whether the Nginx image is available locally.
4. If necessary, Docker downloads the image.
5. Docker creates the container configuration.
6. Docker coordinates container creation through containerd.
7. The runtime establishes the container execution environment.
8. Nginx starts as the container's main process.
9. Docker configures the requested port publishing.

Test:

bash

```
curl http://localhost:8080
```

Inspect:

bash

```
docker ps
docker logs web-server
docker inspect web-server
```

**Important:** An image is not a running application. It is the template from which a container is created.

---

# 2. Containerization vs Virtualization

## 2.1 Virtual Machines

A virtual machine uses a hypervisor to virtualize hardware resources.

Each VM generally contains:

- Virtual CPU.
- Virtual memory.
- Virtual disk.
- Guest operating system.
- Independent guest kernel.
- Application and dependencies.

Examples of hypervisors include:

- VMware.
- Microsoft Hyper-V.
- KVM.

## 2.2 Containers

Containers use operating-system-level virtualization.

On Linux, containers are isolated processes that share the host kernel.

They do not normally contain an independent operating-system kernel.

They rely on Linux kernel features such as:

- Namespaces.
- Cgroups.
- Capabilities.
- Seccomp.
- Filesystem isolation.

## 2.3 Architectural comparison

mermaid

```
flowchart TB
    subgraph VM["Virtual Machine Architecture"]
        H1[Physical Hardware]
        HV[Hypervisor]
        VM1[Virtual Machine 1]
        VM2[Virtual Machine 2]
        OS1[Guest OS 1 and Kernel]
        OS2[Guest OS 2 and Kernel]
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
        K[Host OS and Shared Kernel]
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
|Isolation|Process and kernel isolation|Hardware virtualization|
|OS flexibility|Requires compatible kernel environment|Supports different guest OS kernels|
|Portability|Image-based|VM-image-based|
|Typical usage|Application deployment|Full OS environments|

## 2.5 Advantages of containers

- Faster application startup.
- Lower overhead in many workloads.
- Consistent application packaging.
- Efficient resource utilization.
- Repeatable development environments.
- Simplified deployment automation.
- Easier application distribution.
- Convenient horizontal scaling.

## 2.6 Limitations of containers

Containers are not lightweight virtual machines with independent kernels.

Important limitations include:

1. Linux containers require a compatible Linux kernel.
2. Containers share the host kernel attack surface.
3. Kernel vulnerabilities can affect container isolation.
4. Incorrect privileges can expose host resources.
5. CPU architecture differences can affect image compatibility.
6. External dependencies and configuration still require management.

On Windows and macOS, Docker Desktop generally uses a Linux virtual machine to run Linux containers.

**Interview distinction:** A VM virtualizes hardware and runs its own kernel. A Linux container isolates processes while sharing the host kernel.

---

# 3. Docker Architecture

Docker follows a client-server architecture.

Its major components are:

1. Docker CLI.
2. Docker Engine API.
3. Docker daemon.
4. containerd.
5. containerd-shim.
6. OCI runtime such as runc.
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
    R[runc / OCI Runtime]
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

This is a conceptual execution diagram. Exact process interactions depend on Docker Engine, containerd and runtime versions.

## 3.2 Docker CLI

Docker CLI is the command-line interface used to interact with Docker.

Examples:

bash

```
docker run nginx
docker ps
docker images
docker stop container-name
docker logs container-name
```

The CLI does not independently create Linux namespaces or manage container processes.

It communicates with the Docker Engine API.

## 3.3 Docker Engine API

The Docker Engine API provides programmatic access to Docker.

It allows applications and tools to request operations such as:

- Image creation.
- Container creation.
- Container execution.
- Network management.
- Volume management.
- Build operations.

Docker CLI is one client of this API.

Other applications and automation tools can also communicate with the API.

## 3.4 Docker daemon

The Docker daemon is the background process:

text

```
dockerd
```

It manages Docker resources, including:

- Images.
- Containers.
- Networks.
- Volumes.
- Build operations.

On a typical system using systemd:

bash

```
systemctl status docker
```

Inspect:

bash

```
ps aux | grep dockerd
```

View daemon logs:

bash

```
journalctl -u docker
```

## 3.5 Docker socket

On typical Linux installations, the Docker CLI communicates with the daemon through:

text

```
/var/run/docker.sock
```

Inspect:

bash

```
ls -l /var/run/docker.sock
```

This is a Unix domain socket.

It is security-sensitive because access to the Docker daemon can potentially provide root-equivalent control over the host.

## 3.6 Docker Engine vs Docker Desktop

These should not be confused.

**Docker Engine:**

- Docker daemon.
- Docker API.
- Container management.
- Image and network management.

**Docker Desktop:**

- Desktop application.
- Docker Engine integration.
- VM-based Linux container environment where necessary.
- Networking and filesystem integration.
- Additional developer tooling.

For this handbook, Docker Engine on a Linux VM is the primary learning environment.

---

# 4. Docker CLI, API and Daemon

## 4.1 How communication works

When a user executes:

bash

```
docker run nginx
```

The following sequence occurs:

1. Docker CLI parses the command.
2. CLI constructs an API request.
3. Request is sent to the Docker daemon.
4. Daemon processes the requested operation.
5. Daemon checks image availability.
6. Image is pulled if necessary.
7. Daemon coordinates container creation through containerd.
8. The runtime prepares the container.
9. Linux kernel mechanisms establish isolation.
10. The application process starts.
11. Docker reports the operation result.

## 4.2 Communication methods

Docker CLI can communicate with the daemon through:

- Unix domain sockets.
- TCP connections.
- SSH-based Docker contexts.

Inspect available contexts:

bash

```
docker context ls
```

Check the active context:

bash

```
docker context show
```

The typical Linux default socket is:

text

```
unix:///var/run/docker.sock
```

Remote TCP access must be secured with appropriate authentication and encryption.

Never expose an unauthenticated Docker daemon endpoint publicly.

## 4.3 Docker contexts

Docker contexts allow a client to communicate with different Docker endpoints.

For example:

- Local Linux VM.
- Remote development machine.
- Cloud-hosted Docker Engine.

The context changes the target daemon, not the Docker CLI's fundamental architecture.

---

# 5. containerd, containerd-shim and runc

This is one of the most important Docker architecture topics.

## 5.1 What is containerd?

containerd is an industry-standard container runtime daemon.

It manages container lifecycle operations and related resources.

Its responsibilities include:

- Image transfer.
- Image management.
- Container lifecycle.
- Filesystem snapshots.
- Runtime integration.
- Container execution management.

Docker Engine uses containerd as part of its container execution architecture.

containerd can also be used independently by other container platforms.

## 5.2 What is containerd-shim?

The shim process sits between containerd and the container process.

It helps decouple the container process lifecycle from the containerd daemon's lifecycle.

Its responsibilities include:

- Managing the container process.
- Maintaining process lifecycle information.
- Handling process I/O.
- Reporting exit status.
- Supporting runtime management.

This separation allows a container process to continue running independently of the long-running containerd daemon process.

In the commonly used containerd runtime v2 architecture, the runtime integration includes a shim such as `containerd-shim-runc-v2`.

## 5.3 What is runc?

runc is a low-level OCI-compatible container runtime.

It implements operations for creating and starting containers according to the Open Container Initiative Runtime Specification.

It works with Linux kernel facilities to establish the execution environment.

These include:

- Namespaces.
- Cgroups.
- Mount configuration.
- Process execution.
- Security configuration.

runc generally participates in container creation and startup rather than continuously supervising the running application.

## 5.4 What is OCI?

The Open Container Initiative defines standards for container images and runtime behavior.

Two important specifications are:

|Specification|Purpose|
|---|---|
|OCI Image Specification|Defines the structure and format of container images|
|OCI Runtime Specification|Defines how container execution environments are configured|

OCI compatibility allows different tools to work together through standardized formats and interfaces.

## 5.5 Comparison

|Component|Main responsibility|
|---|---|
|Docker CLI|User interface|
|Docker API|Communication interface|
|dockerd|Docker resource management|
|containerd|Container lifecycle management|
|containerd-shim|Container process supervision and lifecycle decoupling|
|runc|OCI container creation and startup|
|Linux kernel|Process isolation and resource enforcement|

## 5.6 Why separate these components?

Separation provides:

- Modularity.
- Reusable runtime components.
- Independent lifecycle management.
- Standardized runtime interfaces.
- Integration with different container management platforms.

**Important:** containerd and runc are not competing products. They operate at different levels of the container execution stack.

---

# 6. How Docker Works Internally

Consider:

bash

```
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx
```

Understanding this command requires understanding the complete container creation lifecycle.

## 6.1 Stage 1 – Command submission

Docker CLI parses the command.

It identifies:

- Image: nginx.
- Container name: my-nginx.
- Detached execution.
- Port publishing configuration.

The CLI sends the corresponding request through the Docker Engine API.

## 6.2 Stage 2 – Image resolution

Docker checks whether the requested image is available locally.

If unavailable, it retrieves the image from the configured registry.

An image consists of filesystem layers and configuration metadata.

## 6.3 Stage 3 – Container configuration

Docker prepares the container configuration, including:

- Environment variables.
- Command and arguments.
- Network settings.
- Storage mounts.
- Resource restrictions.
- Security configuration.
- Restart policy, if specified.

## 6.4 Stage 4 – Container creation

Docker delegates lifecycle operations through containerd.

containerd manages the necessary image snapshot and container metadata.

The container filesystem is assembled from the image and its writable layer.

## 6.5 Stage 5 – Runtime execution

The runtime receives the OCI configuration.

The runtime prepares the container execution environment using Linux kernel facilities.

## 6.6 Stage 6 – Linux kernel isolation

The kernel provides mechanisms for:

- PID isolation.
- Network isolation.
- Mount isolation.
- Hostname isolation.
- Resource management.
- Process security restrictions.

## 6.7 Stage 7 – Application execution

The container's main process starts.

For Nginx, this is the Nginx master process.

The process runs within the configured namespaces, cgroups, filesystem and security restrictions.

## 6.8 Stage 8 – Networking

Docker configures the container's network attachment.

For the published port, Docker establishes the necessary host-to-container forwarding using the configured networking implementation.

On common Linux bridge installations, this involves bridge networking and packet-filtering/NAT rules.

## 6.9 Stage 9 – Monitoring

Docker can retrieve:

- Container state.
- Application logs.
- Process information.
- Resource statistics.
- Network and mount configuration.

## 6.10 Execution flow

mermaid

```
sequenceDiagram
    participant U as User
    participant CLI as Docker CLI
    participant D as dockerd
    participant C as containerd
    participant R as OCI Runtime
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

## 6.11 Container lifecycle

A typical container lifecycle includes:

text

```
Created
   |
   v
Running
   |
   v
Paused / Unpaused
   |
   v
Stopped
   |
   v
Removed
```

The actual lifecycle also includes restarting, failure and other states.

Inspect:

bash

```
docker ps -a
```

Inspect a specific container:

bash

```
docker inspect my-nginx
```

**Interview objective:** Be able to explain what happens from the moment `docker run` is executed until the application starts.

---

# Part II – Linux and Container Internals

# 7. Linux Kernel Fundamentals

Understanding Linux is essential for understanding containers.

Docker does not independently implement operating-system-level isolation. It relies heavily on Linux kernel capabilities.

## 7.1 Important Linux mechanisms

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

## 7.2 Linux process model

A container is fundamentally a collection of processes running with an isolated configuration.

The container's main application process is commonly PID 1 inside its PID namespace.

However, it has a different process ID when viewed from the host.

Inspect processes:

bash

```
ps aux
```

Inspect PID 1:

bash

```
cat /proc/1/status
```

Inspect namespace references:

bash

```
ls -l /proc/1/ns/
```

## 7.3 The role of /proc

The `/proc` filesystem exposes process and kernel information.

Useful examples:

bash

```
cat /proc/<PID>/status

cat /proc/<PID>/cgroup

ls -l /proc/<PID>/ns/
```

These commands are useful when investigating the relationship between a container process and the host.

## 7.4 Why Linux knowledge matters

A container failure might originate from:

- Process failure.
- Namespace configuration.
- Cgroup resource restriction.
- Filesystem permissions.
- Missing capabilities.
- Network routing.
- Kernel compatibility.

Understanding these mechanisms makes troubleshooting significantly easier.

---

# 8. Linux Namespaces

Namespaces provide isolation by making global system resources appear different to processes belonging to different namespaces.

They are fundamental to Linux containerization.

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

List namespaces:

bash

```
lsns
```

Run a container:

bash

```
docker run -d --name namespace-demo nginx
```

Get the host PID:

bash

```
docker inspect -f '{{.State.Pid}}' namespace-demo
```

Inspect its namespaces:

bash

```
PID=$(docker inspect -f '{{.State.Pid}}' namespace-demo)

sudo ls -l /proc/$PID/ns/
```

Compare with the host:

bash

```
sudo ls -l /proc/1/ns/
```

Clean up:

bash

```
docker rm -f namespace-demo
```

**Expected understanding:** The container has an isolated view of selected system resources, but its processes still execute through the host kernel.

---

# 9. Linux Control Groups

Cgroups are Linux kernel mechanisms for organizing processes and managing their resource consumption.

Namespaces provide isolation.

Cgroups provide resource control and accounting.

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

This configures CPU execution capacity equivalent to approximately one CPU.

It does not reserve an exclusive physical CPU core.

## 9.3 Memory limits

bash

```
docker run -d \
  --name memory-limited \
  --memory=512m \
  nginx
```

The container receives a memory limit.

If memory consumption exceeds the permitted limit, the kernel may invoke OOM handling and terminate processes.

## 9.4 Process limits

bash

```
docker run -d \
  --name process-limited \
  --pids-limit=100 \
  nginx
```

This limits the number of processes and threads within the applicable cgroup.

## 9.5 Inspect resource configuration

bash

```
docker inspect memory-limited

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

## 9.7 Practical experiment

Start a memory-limited container:

bash

```
docker run -d \
  --name limited-nginx \
  --memory=128m \
  nginx
```

Inspect:

bash

```
docker stats limited-nginx
```

Compare with an unrestricted container.

The objective is to understand how resource configuration affects container execution.

Do not deliberately exhaust the host's memory. Use controlled limits and observe the container.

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

When a container modifies a file originating from an image layer, the storage implementation can copy the file into the container's writable layer before modification.

This avoids independently copying the entire image for every container.

## 10.3 OverlayFS

OverlayFS is a union filesystem that combines multiple directories into a unified filesystem view.

Traditional Docker installations commonly use `overlay2`.

Newer Docker installations can use the containerd image store and snapshotters.

Do not assume every Docker installation uses the same storage backend.

## 10.4 Image layers vs application data

These are different concepts.

**Image and container layer storage:**

- Manages image filesystem layers.
- Provides the container's writable layer.
- Supports image sharing and copy-on-write.

**Persistent application storage:**

- Uses volumes.
- Uses bind mounts.
- Can use supported temporary storage mechanisms.

Application data should not depend on the lifetime of a container's writable layer.

## 10.5 Inspect storage

bash

```
docker info

docker system df

docker inspect <container>
```

**Interview objective:** Explain why containers created from the same image can share read-only layers while maintaining separate writable layers.

---

# Part III – Docker Engineering

# 11. Images, Containers and Registries

## 11.1 Docker image

An image is an immutable template used to create containers.

It includes filesystem layers and configuration required to run an application.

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

Examples:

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

For example:

text

```
nginx:latest
nginx:stable
nginx:1.x
```

Tags can be moved to point to different image content.

Digests identify image content using a cryptographic hash.

For example:

text

```
nginx@sha256:<digest>
```

For reproducible production deployments, immutable digest references can provide stronger guarantees than mutable tags.

## 11.7 Image manifests and layers

An image manifest describes the image configuration and references its filesystem layers.

Multi-platform images can use an image index or manifest list to identify different platform-specific image manifests.

This is important when deploying across:

- AMD64.
- ARM64.
- Other supported architectures.

An image built for one architecture may not execute natively on another.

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
|LABEL|Add image metadata|

## 12.2 Example Python application

Create:

text

```
app/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

`app.py`:

python

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Docker application is running"}

@app.get("/health")
def health():
    return {"status": "healthy"}
```

`requirements.txt`:

text

```
fastapi
uvicorn
```

## 12.3 Example Dockerfile

dockerfile

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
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

Test:

bash

```
curl http://localhost:8000
```

## 12.4 CMD vs ENTRYPOINT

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

Overriding the command:

bash

```
docker run python-image another.py
```

The effective execution becomes:

bash

```
python another.py
```

The JSON or exec form is generally preferred because it avoids introducing an unnecessary shell process and supports correct signal handling.

## 12.5 Shell form vs exec form

Shell form:

dockerfile

```
CMD python app.py
```

Exec form:

dockerfile

```
CMD ["python", "app.py"]
```

Exec form is generally preferable for application startup because the application receives signals more directly.

## 12.6 COPY vs ADD

`COPY` is primarily used to copy files and directories.

`ADD` provides additional functionality, including extraction of supported local tar archives and supported remote-source behavior.

Use `COPY` unless the additional functionality of `ADD` is specifically required.

## 12.7 Build context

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

## 12.8 Build secrets

Do not pass sensitive credentials through ordinary Dockerfile `ARG` or `ENV` instructions.

They can become exposed through image metadata, build history or image configuration.

Use BuildKit secret mounts when a build process genuinely requires credentials.

Example Dockerfile instruction:

dockerfile

```
RUN --mount=type=secret,id=package_token \
    ./install-private-dependencies.sh
```

Build:

bash

```
docker build \
  --secret id=package_token,src=./package_token.txt \
  -t secure-app .
```

The secret should not be copied into the final image.

## 12.9 Container PID 1 and graceful shutdown

The main process in a container commonly becomes PID 1 inside its PID namespace.

PID 1 has special signal-handling and process-reaping considerations.

When Docker stops a container, it normally sends SIGTERM to the container's main process.

If the process does not terminate within the configured grace period, Docker sends SIGKILL.

This explains why applications should:

- Handle termination signals.
- Stop accepting new requests during shutdown.
- Complete or safely terminate ongoing work.
- Close database connections.
- Flush required application state.

A correctly designed entrypoint should also avoid unnecessary shell wrappers or use an appropriate `exec` operation.

## 12.10 Health checks

A container being in the running state does not mean its application is healthy.

A health check can test application readiness.

Example:

dockerfile

```
HEALTHCHECK --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

The image must contain the command used by the health check.

Inspect:

bash

```
docker inspect python-api
```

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

Buildx is a Docker CLI plugin providing advanced build functionality through BuildKit.

It supports:

- Multi-platform builds.
- Build cache management.
- Multiple builder configurations.
- Advanced build output options.

## 13.3 Basic build

bash

```
docker buildx build \
  -t myapp:v1 .
```

## 13.4 Multi-platform build

bash

```
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myapp:v1 \
  --push .
```

The build environment must support the requested platforms through native builders or appropriate emulation.

## 13.5 Build caching

Docker can reuse previously generated build results.

Consider:

dockerfile

```
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .
```

This ordering allows dependency installation to remain cached when only application source code changes.

Compare with copying the entire application before installing dependencies.

The latter can invalidate the dependency layer unnecessarily.

## 13.6 Practical validation

bash

```
docker buildx ls

docker buildx inspect

docker buildx build \
  --progress=plain \
  -t myapp:v1 .
```

**Interview objective:** Explain how Docker build caching works and why Dockerfile instruction ordering affects build performance.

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

The `scratch` image is empty.

It is appropriate only when the application and its runtime requirements are compatible with such a minimal environment.

For dynamically linked applications, required shared libraries must also be included.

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

## 14.5 Python multi-stage example

dockerfile

```
FROM python:3.12-slim AS builder

WORKDIR /app

RUN python -m venv /opt/venv

ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim AS runtime

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv

ENV PATH="/opt/venv/bin:$PATH"

COPY app.py .

RUN useradd --create-home appuser

USER appuser

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

The final image does not need the build-stage package installation process.

The runtime still needs compatible system libraries and application dependencies.

## 14.6 Comparing image sizes

Build a single-stage image and a multi-stage image.

Then:

bash

```
docker images
```

Compare:

- Total image size.
- Number of layers.
- Included dependencies.
- Runtime behavior.

Do not assume that multi-stage builds automatically produce a smaller image in every situation. The result depends on what is copied into the final stage.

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
- Netfilter.

## 15.2 Bridge networking

Bridge is the common default network driver.

A Linux bridge acts like a virtual network switch.

A typical arrangement is:

text

```
Host Network Namespace
          |
      Linux Bridge
       /       \
     veth      veth
      |          |
 Container A  Container B
```

Each container has an interface connected through a virtual Ethernet pair.

Containers attached to the same bridge can communicate through their container IP addresses, subject to network configuration and firewall rules.

## 15.3 Create a user-defined network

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

Run another container:

bash

```
docker run -d \
  --name client \
  --network app-network \
  alpine sleep 3600
```

Test DNS:

bash

```
docker exec client ping -c 3 web
```

The Alpine image may require additional tools for more advanced networking tests.

## 15.4 Default bridge vs user-defined bridge

|Feature|Default bridge|User-defined bridge|
|---|---|---|
|Automatic DNS|Limited|Supported|
|Network isolation|Yes|Yes|
|Container communication|IP-based by default|Name-based|
|Configuration|Default|Customizable|

User-defined bridges are generally preferred for application deployments.

## 15.5 Host networking

bash

```
docker run --network host nginx
```

On Linux, the container shares the host network namespace.

There is no conventional isolated container network stack or separate port publishing in this mode.

The container uses the host's networking interfaces and ports.

## 15.6 Overlay networking

Overlay networking provides connectivity across multiple Docker hosts.

It is commonly associated with Docker Swarm.

It allows services running on different hosts to communicate over a logical network.

This is different from a local bridge network, which generally operates on one Docker host.

## 15.7 Port mapping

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

Restrict access to the host itself:

bash

```
docker run -d \
  -p 127.0.0.1:8080:80 \
  nginx
```

This is useful when an application should not be directly exposed on external interfaces.

## 15.8 Docker DNS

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

## 15.9 How port publishing works

For a typical Linux bridge deployment:

1. The container has an isolated network namespace.
2. Its interface connects to the host through a virtual Ethernet pair.
3. The host bridge connects container network interfaces.
4. Docker configures packet forwarding for published ports.
5. Netfilter rules and the applicable forwarding implementation direct traffic to the container.

Exact implementation details vary across Docker versions and networking configurations.

## 15.10 Networking troubleshooting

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

For DNS testing:

bash

```
docker exec <container> getent hosts <service-name>
```

**Interview objective:** Explain the difference between container ports, host ports, bridge networking, DNS resolution and published ports.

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

Inspect:

bash

```
docker volume inspect app-data
```

## 16.3 Bind mounts

Bind mounts connect a specific host filesystem path to a container.

Example:

bash

```
docker run -d \
  --mount type=bind,source="$(pwd)/app",target=/app \
  python:3.12
```

Commonly used for:

- Development.
- Configuration files.
- Sharing files between host and container.

Bind mounts can expose host files to containers, so permissions and access scope must be considered.

## 16.4 tmpfs

tmpfs provides temporary memory-backed storage on supported Linux environments.

Example:

bash

```
docker run --tmpfs /tmp nginx
```

Data does not persist after the container stops or is removed.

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

docker system df
```

**Interview objective:** Explain why persistent database data should be stored in a volume rather than the container's writable layer.

---

# 17. Docker Compose

Docker Compose is used to define and manage multi-container applications through YAML configuration.

Instead of starting each service manually, Compose describes the application environment.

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

## 17.3 Example application structure

text

```
application/
├── app.py
├── requirements.txt
├── Dockerfile
├── compose.yaml
└── .env
```

## 17.4 Example Compose configuration

yaml

```
services:
  web:
    image: nginx:stable
    ports:
      - "8080:80"
    depends_on:
      api:
        condition: service_healthy

  api:
    build: .
    environment:
      DATABASE_HOST: database
      DATABASE_PORT: 5432
      REDIS_HOST: redis
    depends_on:
      database:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 15s
      timeout: 5s
      retries: 3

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

  redis:
    image: redis:alpine

volumes:
  database-data:
```

The example assumes the API implements the required health endpoint and database connectivity.

The password should be supplied through an appropriate secret-management mechanism and should never be committed to source control.

## 17.5 Compose networking

Compose creates an application network by default.

Services can communicate using service names.

For example:

text

```
api -> database:5432
api -> redis:6379
web -> api:8000
```

This avoids manually configuring container IP addresses.

## 17.6 depends_on

`depends_on` controls service startup ordering.

However, simply specifying a dependency does not necessarily mean that the dependent application is ready to accept requests.

For readiness:

yaml

```
depends_on:
  database:
    condition: service_healthy
```

This requires an appropriate health check.

Applications should also implement connection retries because dependencies can fail or restart after startup.

## 17.7 Environment variables

Compose supports variable substitution.

Example:

yaml

```
services:
  api:
    environment:
      APP_ENV: production
```

A `.env` file can provide interpolation values.

Example:

text

```
DB_PASSWORD=change-this-locally
```

Add `.env` to `.gitignore`.

Ordinary environment variables and committed `.env` files should not be treated as secure secret storage.

## 17.8 Compose secrets

Compose supports secrets that are explicitly granted to services.

They are typically mounted under:

text

```
/run/secrets/
```

For production deployments, consider an external secret manager such as AWS Secrets Manager.

Local Compose secret handling should not be confused with the encrypted, centrally managed secret distribution available in dedicated orchestration platforms.

## 17.9 Compose profiles

Profiles allow optional services to be activated only when required.

Example:

yaml

```
services:
  api:
    build: .

  debug:
    image: alpine
    command: sleep infinity
    profiles:
      - debug
```

Start the normal application:

bash

```
docker compose up -d
```

Start with the debug profile:

bash

```
docker compose --profile debug up -d
```

## 17.10 Essential commands

bash

```
docker compose config

docker compose build

docker compose up -d

docker compose ps

docker compose logs -f

docker compose exec api sh

docker compose restart

docker compose down
```

Remove application volumes only when intentionally deleting persistent data:

bash

```
docker compose down -v
```

**Interview objective:** Explain how Compose creates services, networks, volumes and application dependencies from a YAML definition.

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

This reduces the privileges available to the application inside the container.

## 18.2 Linux capabilities

Linux capabilities divide traditional root privileges into smaller individual permissions.

Docker drops several capabilities by default.

Avoid granting additional capabilities without a clear requirement.

## 18.3 Seccomp

Seccomp restricts the system calls available to a process.

Docker uses a default seccomp profile on supported Linux configurations.

## 18.4 AppArmor and SELinux

These are Linux security frameworks that provide mandatory access control.

They can apply additional restrictions to processes and container access.

The available enforcement mechanism depends on the host distribution and configuration.

## 18.5 Read-only filesystem

bash

```
docker run --read-only nginx
```

This reduces the ability of an application to modify its container filesystem.

Applications requiring temporary writes may need explicitly configured writable mounts.

## 18.6 Privileged containers

Avoid:

bash

```
docker run --privileged ...
```

Privileged containers receive extensive additional access to host resources.

Use narrowly scoped permissions instead.

## 18.7 Docker socket security

The Docker socket is commonly located at:

text

```
/var/run/docker.sock
```

Access to it can allow a user to control the Docker daemon.

Because the daemon normally operates with root privileges, access to the socket can effectively grant root-equivalent control over the host.

Avoid mounting the Docker socket into application containers unless there is a clearly justified and controlled requirement.

## 18.8 Rootless Docker

Rootless Docker allows the Docker daemon and containers to run without root privileges.

This can reduce the consequences of daemon or container compromise.

However, rootless mode has configuration requirements and certain networking, storage and resource-management limitations.

## 18.9 User namespace remapping

User namespace remapping maps container user IDs to different host user IDs.

It provides an additional layer of privilege separation.

This is different from rootless Docker:

|Feature|User namespace remapping|Rootless Docker|
|---|---|---|
|Docker daemon|Normally privileged|Unprivileged|
|Container identity mapping|Remapped|User namespace based|
|Root inside container|Mapped to unprivileged host identity|Unprivileged host identity|
|Main purpose|Reduce host privilege exposure|Run daemon and containers without root|

## 18.10 Image security

Important practices:

- Use trusted base images.
- Scan images for vulnerabilities.
- Pin important dependencies.
- Avoid unnecessary packages.
- Avoid storing credentials in images.
- Restrict Docker socket access.
- Apply resource limits.
- Keep Docker and host systems updated.
- Use appropriate network segmentation.
- Prefer immutable image references in production.

## 18.11 Practical security validation

bash

```
docker inspect <container>

docker image inspect <image>

docker info

ls -l /var/run/docker.sock
```

For a non-root container:

bash

```
docker run --rm \
  --user 1000:1000 \
  alpine id
```

For a read-only filesystem:

bash

```
docker run --rm \
  --read-only \
  nginx
```

The second example may require additional writable mounts for applications that need temporary filesystem access.

---

# 19. Resource Management, Monitoring and Logging

## 19.1 CPU limits

bash

```
docker run -d \
  --cpus=1 \
  nginx
```

## 19.2 Memory limits

bash

```
docker run -d \
  --memory=512m \
  nginx
```

## 19.3 Process limits

bash

```
docker run -d \
  --pids-limit=100 \
  nginx
```

## 19.4 Monitoring

bash

```
docker stats

docker top <container>

docker inspect <container>

docker events

docker system df

docker info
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

## 19.6 Logging drivers and rotation

The `json-file` logging driver does not perform automatic rotation by default.

The `local` logging driver provides automatic rotation and is recommended for many non-Kubernetes use cases.

Example:

bash

```
docker run -d \
  --log-driver local \
  nginx
```

For production deployments, consider:

- Log rotation.
- Retention.
- Centralized collection.
- Access control.
- Sensitive information removal.

## 19.7 Docker events

Docker events provide information about changes in Docker resources.

Example:

bash

```
docker events
```

This can help identify container creation, start, stop, destruction and other lifecycle events.

## 19.8 Docker daemon logs

On a systemd-based Linux machine:

bash

```
journalctl -u docker
```

This is particularly useful when the Docker daemon itself fails.

**Interview objective:** Distinguish application logs, container logs and Docker daemon logs.

---

# Part IV – Deployment and Advanced Applications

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
    IAM[IAM Instance Role]
    SG[Security Group]
    DOCKER[Docker Engine]
    APP[Application Container]

    D --> B
    B --> ECR
    IAM --> EC2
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

## 20.3 Recommended environment

Use:

- Ubuntu Server LTS.
- 2–4 vCPUs.
- 4–8 GB RAM.
- 30–50 GB storage.

Actual requirements depend on the application and number of containers.

## 20.4 Installing Docker

Use the official Docker Engine installation instructions for Ubuntu.

After installation:

bash

```
docker version

docker info

docker run hello-world
```

Verify daemon status:

bash

```
sudo systemctl status docker
```

## 20.5 Deploying an application

bash

```
docker run -d \
  --name web \
  -p 80:80 \
  nginx
```

Configure the EC2 Security Group to permit the required inbound traffic.

Do not expose unnecessary ports.

For a learning exercise, restrict SSH access to a trusted source IP.

## 20.6 Amazon ECR

Amazon Elastic Container Registry is AWS's managed container image registry.

Typical workflow:

1. Create an ECR repository.
2. Authenticate Docker.
3. Build the image.
4. Tag the image.
5. Push the image.
6. Authenticate on EC2.
7. Pull the image.
8. Deploy the container.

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

Pull:

bash

```
docker pull \
  <account-id>.dkr.ecr.<region>.amazonaws.com/myapp:v1
```

## 20.7 IAM integration

Use an EC2 IAM instance role with the necessary ECR pull permissions.

Avoid embedding AWS access keys on the machine.

Understand:

- IAM roles.
- IAM policies.
- Least privilege.
- ECR authentication.
- Temporary credentials.

## 20.8 Deployment validation

After deployment:

bash

```
docker ps

docker logs <container>

docker inspect <container>

curl http://localhost:<port>
```

From an external machine, validate the application using the permitted EC2 endpoint.

**Learning objective:** Understand how a locally built Docker image is distributed through a registry and deployed on a remote Linux machine.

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
    D[Container Runtime Integration]
    E[Host NVIDIA Driver]
    F[NVIDIA GPU]

    A --> B --> C --> D --> E --> F
```

The toolkit integrates GPU devices and required driver components into the container execution environment.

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

- CUDA Driver API.
- CUDA Runtime API.
- CUDA libraries.
- CUDA Toolkit.
- GPU compute architecture.

CUDA allows applications to execute supported parallel workloads on NVIDIA GPUs.

## 21.5 CUDA Toolkit vs NVIDIA driver

These are different components.

**NVIDIA driver:**

- Installed on the host.
- Provides the host-side interface to GPU hardware.
- Enables GPU access.

**CUDA Toolkit:**

- Provides development tools.
- Includes compiler components.
- Provides CUDA libraries and development headers.

**CUDA runtime:**

- Provides runtime functionality required by CUDA applications.

A CUDA container generally needs a compatible host NVIDIA driver, but the host does not necessarily need the full CUDA Toolkit installed.

The CUDA runtime and application libraries can be provided by the container image.

## 21.6 NVIDIA Container Toolkit

The NVIDIA Container Toolkit enables GPU integration with container runtimes.

Its responsibilities include:

- Configuring GPU access.
- Exposing GPU devices.
- Providing required driver components.
- Integrating with the container runtime.

Installation reference:

https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

After installation, configure Docker according to NVIDIA's current instructions.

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

All GPUs:

bash

```
docker run --rm \
  --gpus all \
  <cuda-image> \
  nvidia-smi
```

Individual GPU:

bash

```
docker run --rm \
  --gpus '"device=0"' \
  <cuda-image> \
  nvidia-smi
```

## 21.9 GPU compatibility

GPU compatibility involves multiple layers:

1. GPU hardware architecture.
2. Host NVIDIA driver.
3. CUDA runtime.
4. Framework version.
5. Application dependencies.

CUDA compatibility is not simply a matter of matching version numbers.

NVIDIA documents backward compatibility and minor-version compatibility, subject to minimum driver requirements and other limitations.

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

## 22.5 NVIDIA container images

Understand the purpose of:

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

**Important:** The CPU and GPU versions of an application should share the same application interface where practical, while their execution dependencies differ.

---

# 23. Troubleshooting and Debugging

Troubleshooting should follow a structured process rather than random command execution.

## 23.1 Standard troubleshooting sequence

text

```
Identify the problem
        |
        v
Check container state
        |
        v
Inspect logs
        |
        v
Inspect configuration
        |
        v
Check process and resources
        |
        v
Check network and storage
        |
        v
Identify root cause
        |
        v
Apply correction
        |
        v
Validate recovery
```

## 23.2 Container not starting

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

## 23.3 Container keeps restarting

Investigate:

- Exit code.
- Application logs.
- Health check.
- Restart policy.
- Dependency availability.

## 23.4 Container cannot communicate with another container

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

## 23.5 Application inaccessible externally

Investigate:

- Docker port publishing.
- Host firewall.
- AWS Security Groups.
- Application listening interface.
- Host port conflicts.

## 23.6 Database data disappears

Investigate:

- Whether a volume was mounted.
- Whether the correct data directory was mounted.
- Volume configuration.
- Permissions.
- Container recreation behavior.

## 23.7 Container memory exhaustion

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

## 23.8 Application cannot write files

Investigate:

- Container user.
- Host directory permissions.
- Bind mount ownership.
- Read-only filesystem.
- Volume permissions.

## 23.9 Docker daemon failure

Investigate:

bash

```
systemctl status docker

journalctl -u docker

docker info
```

Check daemon configuration and available disk space.

## 23.10 GPU unavailable

Investigate:

bash

```
nvidia-smi

docker info

docker run --rm \
  --gpus all \
  <cuda-image> \
  nvidia-smi
```

Check hardware, host driver, toolkit installation, runtime configuration and CUDA compatibility.

---

# Part V – Hands-on Training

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

## 24.2 Environment A – Standard Linux VM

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

## 24.3 Environment B – AWS EC2

Used for:

- Cloud deployment.
- Security Groups.
- IAM.
- ECR.
- Remote image distribution.
- Application deployment.

## 24.4 Environment C – NVIDIA GPU VM

Used later for:

- GPU driver validation.
- NVIDIA Container Toolkit.
- CUDA containers.
- PyTorch GPU inference.
- GPU monitoring.

**Important:** A standard VM can be used to learn NVIDIA installation concepts and understand the configuration, but it cannot validate actual GPU execution without compatible GPU hardware.

## 24.5 Environment validation checklist

Before beginning the labs:

bash

```
uname -a

cat /etc/os-release

free -h

df -h

nproc

docker version

docker info

docker compose version

docker run hello-world
```

Expected:

- Linux system available.
- Sufficient memory and disk space.
- Docker Engine operational.
- Docker Compose available.
- Test container executes successfully.

## 24.6 Training methodology

Each lab follows the same progression:

1. Understand the scenario.
2. Identify the objective.
3. Prepare the environment.
4. Implement the solution.
5. Validate the result.
6. Introduce a controlled failure.
7. Troubleshoot.
8. Answer interview questions.
9. Document the outcome.
10. Clean up resources.

---

# 25. Five Core Hands-on Labs

These five labs form the main learning and interview preparation track.

Each lab should have a scenario, implementation, validation, troubleshooting and final explanation.

## Lab 1 – Docker Fundamentals and Linux Internals

### Scenario

You have been assigned a Linux machine and need to deploy an application using Docker.

Your responsibility is to install Docker, deploy an application and understand how the container is executed underneath Linux.

### Objectives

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

### Implementation

Verify Docker:

bash

```
docker version

docker info

systemctl status docker
```

Run the test image:

bash

```
docker run hello-world
```

Start Nginx:

bash

```
docker run -d \
  --name web \
  -p 8080:80 \
  nginx
```

Validate:

bash

```
docker ps

curl http://localhost:8080
```

Inspect:

bash

```
docker inspect web

docker top web

docker logs web
```

Find the host PID:

bash

```
PID=$(docker inspect -f '{{.State.Pid}}' web)

echo $PID
```

Inspect namespaces:

bash

```
sudo ls -l /proc/$PID/ns/
```

Inspect cgroups:

bash

```
sudo cat /proc/$PID/cgroup
```

Inspect processes:

bash

```
ps aux | grep nginx
```

### Failure exercise

Stop the application and inspect its state.

bash

```
docker stop web

docker ps -a

docker inspect web
```

Start it again:

bash

```
docker start web
```

### Interview questions

1. What is Docker?
2. How does Docker communicate with the daemon?
3. What happens internally when you execute `docker run`?
4. What is containerd?
5. What is runc?
6. What are namespaces?
7. What are cgroups?
8. Why does a container have its own PID 1?

### Expected outcome

Explain how a Docker command results in an isolated Linux process.

---

## Lab 2 – Dockerfile, Image Optimization and Multi-Stage Builds

### Scenario

A developer has a Python or Go application that needs to be packaged for deployment.

You need to create an image, optimize its build and understand the difference between build-time and runtime dependencies.

### Objectives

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

### Implementation

Create the Python application.

`app.py`:

python

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Application running inside Docker"}
```

`requirements.txt`:

text

```
fastapi
uvicorn
```

Create a Dockerfile:

dockerfile

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build:

bash

```
docker build -t python-app:v1 .
```

Run:

bash

```
docker run -d \
  --name python-app \
  -p 8000:8000 \
  python-app:v1
```

Validate:

bash

```
curl http://localhost:8000
```

### Image investigation

bash

```
docker images

docker history python-app:v1

docker inspect python-app:v1
```

### Optimization exercise

1. Create a `.dockerignore`.
2. Reorganize Dockerfile instructions.
3. Introduce multi-stage builds where appropriate.
4. Run the final image as a non-root user.
5. Compare image sizes.

### Build caching experiment

Build the image once.

Change only `app.py`.

Build again:

bash

```
docker build -t python-app:v2 .
```

Observe which build steps are reused.

### Interview questions

1. What is a Dockerfile?
2. What is a build context?
3. COPY vs ADD?
4. CMD vs ENTRYPOINT?
5. What are image layers?
6. What is BuildKit?
7. What is a multi-stage build?
8. Why should production images avoid unnecessary dependencies?

### Expected outcome

Understand how images are built, cached, optimized and distributed.

---

## Lab 3 – Docker Networking and Persistent Storage

### Scenario

A web application needs to communicate with a database while preserving application data.

You must configure networking, service discovery and persistent storage.

### Objectives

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

### Implementation

Create a network:

bash

```
docker network create backend
```

Create a volume:

bash

```
docker volume create database-data
```

Start PostgreSQL:

bash

```
docker run -d \
  --name database \
  --network backend \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=localpassword \
  -e POSTGRES_DB=appdb \
  -v database-data:/var/lib/postgresql/data \
  postgres:17
```

Start a temporary client:

bash

```
docker run -it --rm \
  --network backend \
  postgres:17 \
  psql -h database -U appuser -d appdb
```

Enter the configured password when prompted.

Create a table:

sql

```
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO employees (name)
VALUES ('Docker Learner');

SELECT * FROM employees;
```

Exit PostgreSQL.

### Test persistence

Remove the database container:

bash

```
docker rm -f database
```

Recreate it using the same volume:

bash

```
docker run -d \
  --name database \
  --network backend \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=localpassword \
  -e POSTGRES_DB=appdb \
  -v database-data:/var/lib/postgresql/data \
  postgres:17
```

Connect again and verify that the table and record remain.

### Network inspection

bash

```
docker network ls

docker network inspect backend

docker volume ls

docker volume inspect database-data
```

### Failure exercise

Introduce one of these problems:

- Incorrect database hostname.
- Different network attachment.
- Incorrect database credentials.
- Missing volume mount.

Diagnose and correct the issue.

### Interview questions

1. What is bridge networking?
2. What is a virtual Ethernet pair?
3. How does Docker DNS work?
4. What is port publishing?
5. What is the difference between a volume and a bind mount?
6. Why does database data disappear without persistent storage?

### Expected outcome

Explain container networking, DNS, port mapping and persistent storage.

---

## Lab 4 – Multi-Container Applications Using Docker Compose

### Scenario

Deploy a complete application containing:

- Nginx.
- FastAPI.
- PostgreSQL.
- Redis.

The services must communicate using Compose networking.

### Objectives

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

### Implementation

Create the application Dockerfile.

dockerfile

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Create `compose.yaml`:

yaml

```
services:
  web:
    image: nginx:stable
    ports:
      - "8080:80"
    depends_on:
      api:
        condition: service_healthy

  api:
    build: .
    environment:
      DATABASE_HOST: database
      REDIS_HOST: redis
    depends_on:
      database:
        condition: service_healthy
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"
      interval: 15s
      timeout: 5s
      retries: 3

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

  redis:
    image: redis:alpine

volumes:
  database-data:
```

The application should implement `/health` and the required database and Redis connection logic.

Create a local `.env` file:

text

```
DB_PASSWORD=local-training-password
```

Ensure `.env` is excluded from Git.

### Start the application

bash

```
docker compose config

docker compose build

docker compose up -d
```

Inspect:

bash

```
docker compose ps

docker compose logs -f

docker compose exec api sh
```

### Networking validation

From the API container, verify:

text

```
database:5432
redis:6379
```

### Failure exercise

Introduce:

- Incorrect database hostname.
- Incorrect password.
- Missing health check.
- Application startup failure.
- Incorrect port configuration.

Use Compose logs and inspection commands to investigate.

### Cleanup

bash

```
docker compose down
```

Preserve database data.

Only use:

bash

```
docker compose down -v
```

when intentionally removing the persistent volume.

### Interview questions

1. What is Docker Compose?
2. How does Compose create networks?
3. What is `depends_on`?
4. What is a health check?
5. How do services communicate?
6. How are environment variables configured?
7. What are Compose secrets?
8. What happens when one service fails?

### Expected outcome

Understand how multi-container applications are configured, deployed and managed.

---

## Lab 5 – Production Troubleshooting and Container Security

### Scenario

You are responsible for an application that works in development but fails after deployment.

Your task is to identify the failure, investigate the underlying cause and restore the application.

### Objectives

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

### Controlled failure scenarios

|Failure|Investigation|
|---|---|
|Incorrect port mapping|Docker port publishing|
|Missing environment variable|Container configuration|
|Application startup failure|Logs and exit code|
|Incorrect database hostname|Docker DNS|
|Missing volume mount|Storage inspection|
|Incorrect filesystem permissions|User and mount permissions|
|Memory exhaustion|Cgroups and OOM|
|Unhealthy dependency|Health checks|
|Application cannot write files|Filesystem permissions|
|Container continuously restarts|Exit status and restart policy|

### Useful commands

bash

```
docker ps -a

docker logs <container>

docker inspect <container>

docker stats

docker top <container>

docker events

docker network inspect <network>

docker volume inspect <volume>
```

### Security exercise

Run an application as a non-root user.

bash

```
docker run --rm \
  --user 1000:1000 \
  alpine id
```

Inspect the Docker socket:

bash

```
ls -l /var/run/docker.sock
```

Explain why access to this socket is sensitive.

Inspect container privileges:

bash

```
docker inspect <container>
```

### Incident documentation

For every failure, document:

text

```
Problem:
Expected behavior:
Actual behavior:
Evidence collected:
Root cause:
Correction:
Validation:
Preventive action:
```

### Interview questions

1. How do you troubleshoot a failed container?
2. What happens when a container exceeds its memory limit?
3. How do you investigate a restart loop?
4. How do you identify a network issue?
5. Why should applications run as non-root?
6. Why is the Docker socket sensitive?
7. How do you investigate a disk-space issue?
8. How do you validate that an application has recovered?

### Expected outcome

Demonstrate systematic debugging and operational understanding.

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

Validate:

bash

```
docker version

docker info

docker run hello-world
```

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

Validate:

- Image availability.
- Container startup.
- Application connectivity.
- Logs.
- Persistent storage.

## Exercise 4 – AWS troubleshooting

Introduce a controlled issue:

- Incorrect Security Group rule.
- Incorrect ECR permissions.
- Incorrect image tag.
- Application port mismatch.
- Missing environment variable.

Identify the cause and restore the application.

**Expected outcome:** Understand the complete workflow from local image creation to cloud deployment.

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

Expected result on a standard VM without GPU access:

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

This assumes the container has compatible CUDA-enabled PyTorch dependencies and actual GPU access.

---

# Part VI – Interview and Reference

# 28. Docker Interview Preparation

Interview preparation should test understanding rather than memorization.

The following questions are organized by technical importance.

## 28.1 Top 30 Docker interview questions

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
|28|How do you limit container resources?|Cgroups|
|29|How do you secure Docker containers?|Runtime security|
|30|How do you deploy Docker on AWS?|EC2 and ECR|

## 28.2 Ten additional technical questions

These supplement the original interview question bank.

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

## 28.3 Ten additional scenario-based questions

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

## 28.5 Ten further questions covering commonly overlooked areas

1. What happens when the main process inside a container exits?
2. Why does a container see PID 1 while the host sees a different PID?
3. What is the difference between Docker rootless mode and user namespace remapping?
4. Why can two containers communicate through a custom bridge without publishing ports?
5. Why can `docker compose up` start an application before its database is ready?
6. How do you securely pass credentials during a Docker image build?
7. Why can an image run on one CPU architecture but fail on another?
8. What is the difference between a running container and a healthy container?
9. How do Docker logging drivers affect disk consumption?
10. What is the difference between an image tag and an image digest?

## 28.6 Five deeper practical questions

1. How would you investigate a container that is consuming excessive CPU?
2. How would you identify whether a container is being terminated by the OOM killer?
3. How would you troubleshoot a container that cannot resolve another service by name?
4. How would you identify whether an application failure originates from Docker, Linux or the application itself?
5. How would you reduce the attack surface of a production container?

## 28.7 How to prepare answers

Every important question should have three levels of answers.

**Beginner:** What is it?

**Technical:** How does it work internally?

**Scenario:** How would you troubleshoot or implement it?

Example:

**Question: What are Linux namespaces?**

- Beginner: They isolate system resources.
- Technical: They provide separate views of resources such as PIDs, network interfaces and mount points.
- Scenario: Inspect the namespaces of a running container and compare them with the host.

This structure should be followed throughout interview preparation.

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

docker image prune
```

## 29.3 Container lifecycle commands

bash

```
docker create nginx

docker start <container>

docker stop <container>

docker restart <container>

docker pause <container>

docker unpause <container>

docker kill <container>

docker rm <container>

docker rm -f <container>
```

## 29.4 Networking commands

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

## 29.5 Volume commands

bash

```
docker volume ls

docker volume create app-data

docker volume inspect app-data

docker volume rm app-data

docker volume prune
```

## 29.6 Compose commands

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

## 29.7 Linux commands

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

cat /proc/<PID>/cgroup
```

## 29.8 AWS commands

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

## 29.9 NVIDIA commands

bash

```
nvidia-smi

watch -n 1 nvidia-smi

lspci | grep -i nvidia

docker info

docker run --rm \
  --gpus all \
  <cuda-image> \
  nvidia-smi
```

## 29.10 Docker system maintenance

bash

```
docker system df

docker system events

docker system prune

docker image prune

docker container prune

docker volume prune
```

**Warning:** Prune commands remove unused resources. Volume cleanup can permanently delete application data. Review what will be removed before executing cleanup commands.

---

# 30. Knowledge Assessment

Use these checkpoints to verify understanding.

## Fundamentals

- [ ] Can explain Docker and containerization.
- [ ] Can compare containers and VMs.
- [ ] Can explain Docker's advantages and limitations.
- [ ] Can explain the difference between Docker Engine and Docker Desktop.

## Architecture

- [ ] Can explain Docker CLI and API.
- [ ] Can explain dockerd.
- [ ] Can explain containerd.
- [ ] Can explain containerd-shim.
- [ ] Can explain runc.
- [ ] Can explain OCI.
- [ ] Can describe the container creation lifecycle.

## Linux internals

- [ ] Can explain Linux namespaces.
- [ ] Can explain PID and network namespaces.
- [ ] Can explain cgroups.
- [ ] Can distinguish namespaces and cgroups.
- [ ] Can explain capabilities.
- [ ] Can explain layered filesystems.
- [ ] Can identify a container process on the host.

## Image engineering

- [ ] Can write a Dockerfile.
- [ ] Can explain image layers.
- [ ] Can explain build context.
- [ ] Can use BuildKit.
- [ ] Can create multi-stage builds.
- [ ] Can optimize image size.
- [ ] Can explain build caching.
- [ ] Can explain CMD and ENTRYPOINT.
- [ ] Can explain graceful container shutdown.

## Networking and storage

- [ ] Can create custom bridge networks.
- [ ] Can explain DNS resolution.
- [ ] Can explain port publishing.
- [ ] Can configure volumes.
- [ ] Can distinguish volumes and bind mounts.
- [ ] Can troubleshoot connectivity.

## Compose and security

- [ ] Can deploy multi-container applications.
- [ ] Can configure health checks.
- [ ] Can manage dependencies.
- [ ] Can configure persistent storage.
- [ ] Can explain Compose secrets.
- [ ] Can explain rootless Docker.
- [ ] Can explain Docker socket security.
- [ ] Can explain container security controls.

## Monitoring and troubleshooting

- [ ] Can inspect container logs.
- [ ] Can monitor CPU and memory.
- [ ] Can investigate OOM events.
- [ ] Can inspect Docker events.
- [ ] Can troubleshoot failed containers.
- [ ] Can troubleshoot networking issues.
- [ ] Can investigate storage problems.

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

Official documentation should take precedence over older tutorials because Docker, containerd, Linux and NVIDIA tooling evolve.

## 31.1 Docker

- Docker Engine Documentation
- Docker Engine Architecture
- Docker CLI Reference
- Docker Networking
- Docker Storage
- Docker Build Documentation
- Docker BuildKit
- Docker Build Best Practices
- Docker Multi-Stage Builds
- Docker Compose Documentation
- Docker Compose Startup Order
- Docker Security
- Docker Rootless Mode
- Docker Logging

## 31.2 Linux and Container Internals

- Linux Kernel Documentation
- Linux Namespaces
- Linux Cgroups v2
- Linux Capabilities
- Linux Seccomp
- OverlayFS Documentation

## 31.3 OCI and Container Runtimes

- Open Container Initiative
- OCI Runtime Specification
- OCI Image Specification
- containerd Documentation
- containerd Runtime v2
- runc Documentation

## 31.4 AWS

- Amazon EC2 Documentation
- Amazon ECR Documentation
- ECR Authentication
- AWS IAM Documentation
- EC2 IAM Roles
- EC2 Security Groups
- AWS CLI Documentation

## 31.5 NVIDIA and CUDA

- NVIDIA Container Toolkit
- NVIDIA Container Toolkit Architecture
- NVIDIA Container Toolkit Installation
- NVIDIA CUDA Documentation
- CUDA Compatibility
- NVIDIA NGC Catalog
- NVIDIA Framework Support Matrix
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
6. Understand BuildKit, caching and image optimization.
7. Design container networking and persistent storage.
8. Deploy complete applications using Docker Compose.
9. Apply container security and troubleshooting practices.
10. Monitor container resources and investigate application failures.
11. Deploy applications using AWS EC2 and Amazon ECR.
12. Understand NVIDIA GPU integration and CUDA-based containers.
13. Package AI applications for CPU and GPU inference.
14. Confidently answer conceptual, architectural and scenario-based interview questions.

## The ultimate learning principle

Docker engineering is not simply about knowing commands.

It is about understanding:

- What happens when a command is executed.
- Which component performs the operation.
- How Linux supports the execution.
- How applications communicate.
- How data persists.
- How resources are controlled.
- How images are constructed and distributed.
- How applications are deployed.
- How failures are identified and resolved.

**The ultimate goal is to understand what Docker is doing underneath, why it works, how to build applications with it and how to troubleshoot it in real engineering environments.**
