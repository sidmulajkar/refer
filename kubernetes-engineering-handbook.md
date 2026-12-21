# Kubernetes Engineering Handbook

> **A practical, architecture-first engineering handbook**
> 
> From Linux and containers to Kubernetes, production operations, Amazon EKS and local AWS integrations using Floci.

|Property|Details|
|---|---|
|Document|Kubernetes Engineering Handbook|
|Version|4.0|
|Audience|Beginner → Intermediate → Professional|
|Primary environment|Local Linux VM|
|Available memory|4 GB RAM|
|Container platform|Docker Engine|
|Primary Kubernetes platform|Kind|
|AWS simulation|Floci|
|Floci Kubernetes implementation|K3s|
|Kubernetes client|kubectl|
|Cloud platform|Amazon EKS|
|Future technologies|Helm, Argo CD|
|Documentation format|Single master Markdown|
|Learning methodology|Theory → Architecture → Internals → Lab → Verification → Failure → Troubleshooting → Interview|

---

# PART I — INTRODUCTION AND LEARNING PHILOSOPHY

# 1. Preface

## 1.1 Why This Handbook Exists

Most Kubernetes tutorials teach commands.

This handbook teaches systems.

An engineer might know how to deploy an application:

bash

```
kubectl apply -f deployment.yaml
```

But can that engineer explain what happens after executing the command?

- How does kubectl communicate with Kubernetes?
- Why is the API server the central component?
- How does etcd store cluster state?
- How does the scheduler select a node?
- Why does a Deployment create a ReplicaSet?
- How does kubelet communicate with containerd?
- How does a container obtain an isolated network namespace?
- Why can a Pod be Running but not Ready?
- How does Kubernetes recover from failures?
- How does EKS integrate AWS IAM with Kubernetes RBAC?

These are the questions that distinguish someone who operates Kubernetes from someone who understands Kubernetes engineering.

The handbook approaches Kubernetes as a distributed control system built around:

1. Declarative APIs.
2. Persistent cluster state.
3. Controllers and reconciliation.
4. Scheduling.
5. Container runtimes.
6. Linux kernel mechanisms.
7. Networking and storage.
8. Security and identity.

Every important technical statement should explain either **why something exists or how it works internally**.

No filler. No commands without context.

## 1.2 Target Audience

- DevOps Engineers.
- Platform Engineers.
- Cloud Engineers.
- SREs.
- Infrastructure Engineers.
- Software Engineers moving towards platform engineering.
- Kubernetes certification candidates.
- Engineers preparing for Amazon EKS interviews.

No previous Kubernetes knowledge is required.

Basic Linux and command-line knowledge is assumed.

## 1.3 Learning Principles

### Principle 1 — Architecture before YAML

YAML describes desired state.

Architecture explains how Kubernetes achieves it.

### Principle 2 — Understand before memorising

Commands are useful, but understanding the underlying mechanism is more valuable.

### Principle 3 — Failure is part of learning

Every major topic should include a failure scenario.

### Principle 4 — Learn upstream Kubernetes first

EKS, GKE and AKS provide managed Kubernetes environments. Understanding upstream Kubernetes makes their additional integrations easier to understand.

### Principle 5 — Separate real behaviour from simulation

Kind and Floci are learning environments, not replacements for production infrastructure.

Every environment-specific difference must be documented.

---

# 2. Learning Roadmap

The learning progression follows the actual dependency chain.

text

```
LINUX FUNDAMENTALS
       |
       v
CONTAINER FUNDAMENTALS
       |
       v
DOCKER ARCHITECTURE
       |
       v
LINUX CONTAINER INTERNALS
       |
       v
OCI / CRI / CONTAINERD
       |
       v
KUBERNETES ARCHITECTURE
       |
       v
KUBERNETES INSTALLATION
       |
       v
KUBERNETES CORE OBJECTS
       |
       v
WORKLOAD MANAGEMENT
       |
       v
NETWORKING
       |
       v
STORAGE
       |
       v
SCHEDULING AND RESOURCES
       |
       v
SECURITY
       |
       v
TROUBLESHOOTING
       |
       v
CLUSTER ADMINISTRATION
       |
       v
PRODUCTION ARCHITECTURE
       |
       v
AMAZON EKS
       |
       v
AWS INTEGRATIONS
       |
       v
FLOCI LABORATORY
       |
       v
END-TO-END PROJECT
       |
       v
HELM
       |
       v
ARGO CD
```

## 2.1 Priority classification

|Classification|Meaning|
|---|---|
|MUST KNOW|Essential concepts and interview knowledge|
|INDUSTRY IMPORTANT|Common production engineering practices|
|ADVANCED|Internal mechanisms and deeper architecture|
|EKS|AWS-specific Kubernetes functionality|
|FLOCI LAB|Practical local AWS integration|
|INTERVIEW|Interview questions and scenarios|
|REFERENCE|Additional concepts and documentation|
|FUTURE|Technologies deliberately deferred|

## 2.2 Learning phases

|Phase|Subject|Expected outcome|
|---|---|---|
|1|Environment preparation|Working Linux VM and Docker|
|2|Containers|Understand container fundamentals|
|3|Docker internals|Understand image and runtime architecture|
|4|Linux internals|Understand container isolation|
|5|Kubernetes architecture|Understand control plane and nodes|
|6|Kind installation|Create a local Kubernetes cluster|
|7|Kubernetes objects|Work with YAML and API resources|
|8|Workloads|Deploy and operate applications|
|9|Networking|Understand connectivity and Services|
|10|Storage|Understand persistent application data|
|11|Scheduling|Understand resource allocation|
|12|Security|Implement RBAC and workload security|
|13|Troubleshooting|Investigate Kubernetes failures|
|14|Administration|Maintain clusters|
|15|Production engineering|Understand resilient architecture|
|16|EKS|Understand managed Kubernetes|
|17|Floci|Practise AWS integrations locally|
|18|Capstone|Build an end-to-end application|
|19|Helm|Package Kubernetes applications|
|20|Argo CD|Implement GitOps|

---

# PART II — ENVIRONMENT AND CONTAINER FOUNDATIONS

# 3. Environment Preparation

**Priority: MUST KNOW**

Before learning Kubernetes, prepare the environment in which the practical exercises will run.

## 3.1 Our environment

The VM currently has 4 GB RAM.

This affects the architecture of our laboratory.

We should prioritise:

- One Docker Engine installation.
- One single-node Kind cluster.
- Lightweight container images.
- Small application workloads.
- Sequential Floci EKS exercises.
- Command-line troubleshooting.
- Avoiding unnecessary monitoring infrastructure.

We will not continuously run Kind, Floci, databases, Prometheus, Grafana and multiple Kubernetes clusters simultaneously.

## 3.2 Resource strategy

|Component|Strategy|
|---|---|
|Docker Engine|Installed and available|
|Kind|Primary Kubernetes environment|
|Floci|Start when AWS labs require it|
|Floci EKS|One cluster initially|
|Databases|Lightweight, temporary containers|
|Prometheus|Defer full installation|
|Grafana|Defer|
|Metrics Server|Optional, depending on available resources|
|Helm|Introduce after core Kubernetes|
|Argo CD|Introduce after Helm and GitOps fundamentals|

## 3.3 Initial system investigation

bash

```
cat /etc/os-release

uname -a

uname -m

free -h

nproc

df -h

lsblk

docker --version
```

Questions:

1. How much RAM is available?
2. Which CPU architecture is being used?
3. How much disk space is available?
4. Is Docker already installed?
5. Which Linux distribution is running?

### LAB 01 — Establish the baseline

Record:

- Linux distribution.
- Kernel version.
- CPU architecture.
- Available RAM.
- Available storage.
- Docker version.

Maintain this information in the GitHub repository.

---

# 4. Container Fundamentals

**Priority: MUST KNOW**

## 4.1 The problem containers solve

Traditional application deployment involves installing:

- Application code.
- Programming language runtime.
- Dependencies.
- Libraries.
- Configuration.
- Operating system packages.

This often produces inconsistent environments.

Containers package applications and their dependencies into portable images.

## 4.2 Virtual machines versus containers

|Feature|Virtual Machine|Container|
|---|---|---|
|Isolation|Hardware virtualization|OS-level isolation|
|Kernel|Usually separate guest kernel|Shares host kernel|
|Startup|Generally slower|Generally faster|
|Resource overhead|Higher|Lower|
|Portability|VM image|Container image|
|Execution|Guest OS|Isolated processes|

A container is not a lightweight virtual machine.

It is an isolated execution environment that relies on operating-system capabilities.

## 4.3 Container architecture

text

```
             PHYSICAL / VIRTUAL MACHINE
                        |
                        v
                    LINUX KERNEL
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Container  Container  Container
             A          B          C
             |          |          |
             v          v          v
          Application Application Application
```

Containers share the underlying kernel but have isolated views of system resources.

## 4.4 Container images

Understand:

- Image layers.
- Base images.
- Image manifests.
- Image configuration.
- Image registries.
- Tags.
- Digests.
- Multi-platform images.
- OCI image format.

Example:

bash

```
docker pull nginx:stable

docker images

docker inspect nginx:stable

docker history nginx:stable
```

### Image versus container

|Image|Container|
|---|---|
|Template|Instance|
|Immutable image layers|Writable container layer|
|Can create multiple containers|Has its own lifecycle|
|Stored in image storage|Created from an image|

## 4.5 Container lifecycle

text

```
Image
  |
  v
Create
  |
  v
Created
  |
  v
Running
  |
  +------> Stop
  |          |
  |          v
  |        Exited
  |
  +------> Restart
  |
  v
Remove
```

## 4.6 LAB 02 — Container lifecycle

Pull an image:

bash

```
docker pull nginx:stable
```

Run it:

bash

```
docker run -d \
  --name nginx-lab \
  -p 8080:80 \
  nginx:stable
```

Inspect:

bash

```
docker ps

docker logs nginx-lab

docker inspect nginx-lab
```

Test:

bash

```
curl http://localhost:8080
```

Access:

bash

```
docker exec -it nginx-lab sh
```

Inside:

bash

```
hostname

ps

ls /
```

Stop and restart:

bash

```
docker stop nginx-lab

docker start nginx-lab
```

Cleanup:

bash

```
docker rm -f nginx-lab
```

### Verification

Explain:

- What is an image?
- What is a container?
- What is the writable layer?
- What happens when a container is removed?
- How can data survive container removal?

## 4.7 LAB 03 — Image layers

bash

```
docker pull ubuntu:24.04

docker history ubuntu:24.04

docker inspect ubuntu:24.04
```

Investigate:

1. How are image layers constructed?
2. What is copy-on-write?
3. What is the difference between image layers and writable layers?
4. How do volumes preserve data?

## 4.8 Interview questions

**Q1. What is a container?**

An isolated process environment using kernel features such as namespaces and cgroups.

**Q2. Can multiple containers use the same image?**

Yes. Each container receives its own writable layer.

**Q3. Are containers completely isolated?**

No. They share the host kernel, and their isolation depends on kernel features and additional security controls.

---

# 5. Docker Architecture and Internals

**Priority: MUST KNOW — HIGH INTERVIEW IMPORTANCE**

## 5.1 Docker architecture

Docker follows a client-server architecture.

|Component|Responsibility|
|---|---|
|Docker CLI|Accepts user commands|
|Docker daemon|Manages Docker resources|
|Docker Engine API|Communication interface|
|BuildKit|Builds container images|
|containerd|Container lifecycle management|
|runc|Low-level OCI runtime|
|Registry|Stores images|

### Architecture

text

```
                  USER
                    |
                    v
                Docker CLI
                    |
                    v
              Docker Engine API
                    |
                    v
                 dockerd
                    |
          +---------+----------+
          |                    |
          v                    v
       BuildKit             containerd
          |                    |
          v                    v
      OCI Images            Container
          |                    |
          v                    v
       Registry               shim
                               |
                               v
                              runc
                               |
                               v
                          Linux Kernel
```

This is a conceptual architecture. Exact process boundaries vary by Docker Engine version and configuration.

## 5.2 What happens during docker run?

Command:

bash

```
docker run -d nginx
```

Conceptual execution:

1. Docker CLI receives the request.
2. CLI communicates with Docker Engine API.
3. Docker daemon checks the image.
4. Docker pulls the image if required.
5. containerd manages container lifecycle operations.
6. The OCI runtime creates the container.
7. Linux isolation and resource controls are configured.
8. The application process starts.

## 5.3 containerd

Understand:

- Image transfer.
- Image storage.
- Snapshot management.
- Container lifecycle.
- Runtime integration.
- Task management.

## 5.4 runc

runc implements the Open Container Initiative runtime specification.

It performs low-level container creation and execution using Linux kernel facilities.

**Important distinction:**

- containerd manages container lifecycle.
- runc creates and starts the OCI container process.

## 5.5 BuildKit

BuildKit is Docker's modern image-building backend.

Learn:

- Build context.
- Build cache.
- Multi-stage builds.
- Parallel execution.
- Build secrets.
- Build arguments.
- Image optimisation.

## 5.6 LAB 04 — Inspect Docker processes

bash

```
docker version

docker info

docker context ls

docker ps

docker image ls
```

Inspect:

bash

```
ps aux | grep -E 'dockerd|containerd|containerd-shim|runc'
```

Understand why runc is generally not a continuously running container process.

## 5.7 Dockerfile fundamentals

Example:

dockerfile

```
FROM nginx:stable

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build:

bash

```
mkdir docker-kubernetes-lab

cd docker-kubernetes-lab

echo "<h1>Hello Kubernetes</h1>" > index.html

docker build -t hello-kubernetes:v1 .
```

Run:

bash

```
docker run -d \
  --name hello-kubernetes \
  -p 8081:80 \
  hello-kubernetes:v1
```

Verify:

bash

```
curl http://localhost:8081
```

## 5.8 Multi-stage builds

**Priority: INDUSTRY IMPORTANT**

Multi-stage builds separate build dependencies from runtime dependencies.

text

```
SOURCE CODE
    |
    v
BUILD STAGE
    |
    v
COMPILER AND SDK
    |
    v
APPLICATION BINARY
    |
    v
RUNTIME STAGE
    |
    v
MINIMAL IMAGE
```

Example:

dockerfile

```
FROM golang:1.25-alpine AS builder

WORKDIR /app

COPY main.go .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -o application main.go

FROM scratch

COPY --from=builder /app/application /application

ENTRYPOINT ["/application"]
```

Use a currently supported, pinned Go base-image version when reproducing this exercise.

## 5.9 Docker networking

Understand:

- Bridge.
- Host.
- None.
- Overlay.
- Port publishing.
- DNS.
- Network namespaces.
- NAT.
- Virtual Ethernet pairs.

### LAB 05 — Container networking

bash

```
docker network create app-network
```

Start two containers:

bash

```
docker run -d \
  --name web \
  --network app-network \
  nginx:stable
```

bash

```
docker run -d \
  --name client \
  --network app-network \
  busybox sleep 3600
```

Test:

bash

```
docker exec client wget -qO- http://web
```

Inspect:

bash

```
docker network inspect app-network
```

Cleanup:

bash

```
docker rm -f web client

docker network rm app-network
```

## 5.10 Docker volumes

Understand:

- Bind mounts.
- Named volumes.
- Anonymous volumes.
- Persistence.
- Volume drivers.

### LAB 06 — Persistent data

bash

```
docker volume create app-data
```

bash

```
docker run -d \
  --name data-container \
  -v app-data:/data \
  busybox sleep 3600
```

Write data:

bash

```
docker exec data-container \
  sh -c 'echo Kubernetes-learning > /data/example.txt'
```

Remove the container:

bash

```
docker rm -f data-container
```

Read the data:

bash

```
docker run --rm \
  -v app-data:/data \
  busybox cat /data/example.txt
```

Expected:

text

```
Kubernetes-learning
```

---

# 6. OCI, CRI and How Kubernetes Handles Docker Images

**Priority: MUST KNOW — VERY HIGH INTERVIEW IMPORTANCE**

This chapter is critical because Docker and Kubernetes are frequently misunderstood.

## 6.1 OCI

The Open Container Initiative standardises container image and runtime specifications.

Understand:

- OCI Image Specification.
- OCI Runtime Specification.
- Image manifests.
- Image configuration.
- Filesystem layers.
- Content-addressable storage.
- Image digests.

Docker-built images generally follow compatible OCI or Docker image formats.

## 6.2 CRI

The Container Runtime Interface allows Kubernetes components to communicate with container runtimes.

The kubelet uses CRI to interact with the runtime.

Examples:

- containerd.
- CRI-O.

## 6.3 Historical Docker integration

Older Kubernetes versions integrated directly with Docker Engine through dockershim.

Dockershim was removed in Kubernetes v1.24.

This did not mean Docker-built images stopped working.

The distinction:

|Concept|Responsibility|
|---|---|
|Docker Engine|Builds and manages containers|
|OCI image|Defines image packaging|
|CRI|Runtime communication interface|
|containerd|Container lifecycle|
|runc|Low-level execution|

## 6.4 Modern Kubernetes execution flow

text

```
             kubectl
                |
                v
           API SERVER
                |
                v
             kubelet
                |
                v
               CRI
                |
                v
            containerd
                |
                v
              runc
                |
                v
           LINUX KERNEL
                |
                v
            APPLICATION
```

## 6.5 Interview scenario

**Question:** Kubernetes removed Docker support. Why can Kubernetes still run Docker images?

**Answer:**

Kubernetes removed its direct Docker Engine integration, not support for compatible container images.

Images produced by Docker can be consumed by compatible CRI runtimes such as containerd.

## 6.6 LAB 07 — Understand the runtime in Kind

After Kind installation:

bash

```
docker ps
```

Inspect the Kind node:

bash

```
docker exec -it learning-control-plane sh
```

Inside:

bash

```
crictl info

crictl ps

crictl images
```

Understand:

- Docker manages the outer Kind node container.
- Kind node contains the Kubernetes node environment.
- The node uses its own container runtime.
- Kubernetes workloads run through that inner runtime.

This distinction is fundamental to understanding Kind.

---

# 7. Linux Kernel and Container Internals

**Priority: MUST KNOW — ADVANCED INTERVIEW IMPORTANCE**

## 7.1 Why Linux internals matter

Containers are built using operating-system functionality.

Kubernetes depends on these mechanisms to execute and isolate workloads.

Learn the following:

|Mechanism|Purpose|
|---|---|
|Namespaces|Isolation|
|cgroups|Resource management|
|OverlayFS|Layered filesystems|
|veth pairs|Virtual networking|
|Linux bridge|Network connectivity|
|iptables|Packet filtering and NAT|
|nftables|Packet filtering framework|
|conntrack|Connection tracking|
|Capabilities|Fine-grained privileges|
|Seccomp|System-call filtering|

## 7.2 Linux namespaces

### PID namespace

Provides process ID isolation.

### Network namespace

Provides isolated:

- Interfaces.
- IP addresses.
- Routing tables.
- Network rules.

### Mount namespace

Provides isolated mount views.

### UTS namespace

Provides hostname and domain-name isolation.

### IPC namespace

Provides isolated inter-process communication resources.

### User namespace

Provides user and group identity mapping.

## 7.3 LAB 08 — Inspect namespaces

Start:

bash

```
docker run -d \
  --name namespace-lab \
  nginx:stable
```

Inspect:

bash

```
lsns
```

Get the container PID:

bash

```
PID=$(docker inspect -f '{{.State.Pid}}' namespace-lab)
```

Inspect its namespaces:

bash

```
sudo ls -l /proc/$PID/ns/
```

Compare:

bash

```
ls -l /proc/1/ns/
```

Cleanup:

bash

```
docker rm -f namespace-lab
```

## 7.4 cgroups

Control groups manage and account for resource consumption.

Understand:

- CPU limits.
- CPU weights.
- Memory limits.
- Memory accounting.
- Process limits.
- I/O controls.
- OOM behaviour.

## 7.5 cgroups v1 and v2

|Feature|cgroups v1|cgroups v2|
|---|---|---|
|Hierarchy|Multiple|Unified|
|Controllers|Separate hierarchies|Unified hierarchy|
|Resource management|Controller-specific|More consistent|
|Modern Linux|Legacy support|Preferred|

Inspect:

bash

```
stat -fc %T /sys/fs/cgroup
```

For cgroups v2, expect:

text

```
cgroup2fs
```

Inspect:

bash

```
find /sys/fs/cgroup -maxdepth 2 -type f | head -30
```

## 7.6 LAB 09 — Observe container resource limits

bash

```
docker run -d \
  --name resource-lab \
  --memory=128m \
  --cpus=0.5 \
  nginx:stable
```

Inspect:

bash

```
docker stats resource-lab

docker inspect resource-lab
```

Cleanup:

bash

```
docker rm -f resource-lab
```

## 7.7 OverlayFS

Understand:

- Lower directory.
- Upper directory.
- Work directory.
- Merged directory.
- Copy-on-write.

Conceptually:

text

```
          CONTAINER FILESYSTEM
                   |
                   v
              OVERLAY MOUNT
                   |
          +--------+--------+
          |                 |
          v                 v
      Read-only          Writable
       Layers              Layer
          |                 |
          +--------+--------+
                   |
                   v
              Container FS
```

## 7.8 Linux container networking

Understand:

- Network namespaces.
- veth pairs.
- Bridges.
- Routes.
- NAT.
- iptables.
- nftables.
- conntrack.

## 7.9 Capabilities and Seccomp

Linux capabilities divide traditional root privileges into smaller permissions.

Examples:

- NET_ADMIN.
- NET_RAW.
- SYS_ADMIN.
- CHOWN.

Seccomp restricts system calls available to a process.

These concepts become important when learning Kubernetes SecurityContext.

## 7.10 Interview questions

1. What is the difference between namespaces and cgroups?
2. Why does a container have a separate PID namespace?
3. What causes OOMKilled?
4. What is OverlayFS?
5. What is a veth pair?
6. What are Linux capabilities?
7. What is Seccomp?
8. What is the difference between cgroups v1 and v2?

---

# PART III — KUBERNETES CORE

# 8. Kubernetes Introduction

**Priority: MUST KNOW**

## 8.1 What is Kubernetes?

Kubernetes is an open-source container orchestration platform.

It automates:

- Deployment.
- Scaling.
- Scheduling.
- Networking.
- Storage integration.
- Configuration.
- Workload recovery.
- Application lifecycle management.

## 8.2 Why Kubernetes?

Imagine managing 100 containers manually.

You would need to handle:

- Failed containers.
- Application updates.
- Networking.
- Scaling.
- Resource allocation.
- Application recovery.

Kubernetes automates these responsibilities through declarative configuration and controllers.

## 8.3 Desired state versus actual state

This is the most important conceptual foundation.

Example:

yaml

```
spec:
  replicas: 3
```

Desired state: three replicas.

Actual state: two replicas.

Kubernetes continuously reconciles the difference.

text

```
         DESIRED STATE
          Replicas = 3
                |
                v
          CONTROLLER
                |
                v
          ACTUAL STATE
          Replicas = 2
                |
                v
           RECONCILIATION
                |
                v
          CREATE POD
                |
                v
          Replicas = 3
```

## 8.4 Declarative versus imperative

Imperative:

bash

```
kubectl create deployment nginx --image=nginx
```

Declarative:

bash

```
kubectl apply -f deployment.yaml
```

Declarative configuration is particularly valuable for repeatability, version control and automation.

## 8.5 Kubernetes resources

Understand:

- Pod.
- Deployment.
- ReplicaSet.
- StatefulSet.
- DaemonSet.
- Job.
- CronJob.
- Service.
- ConfigMap.
- Secret.
- PersistentVolume.
- PersistentVolumeClaim.

---

# 9. Kubernetes Architecture

**Priority: MUST KNOW — HIGHEST INTERVIEW IMPORTANCE**

## 9.1 Official Kubernetes architecture image

Use the official Kubernetes architecture illustration as the primary reference.

![Official Kubernetes Architecture](https://kubernetes.io/images/docs/components-of-kubernetes.svg)

Source: Official Kubernetes Cluster Architecture Documentation

The illustration should be retained in this document rather than replaced with an independently invented architecture diagram.

## 9.2 Cluster architecture

A Kubernetes cluster consists of:

1. Control plane.
2. Worker nodes.
3. Container runtime.
4. Cluster networking.
5. Kubernetes API resources.

## 9.3 Control plane components

|Component|Responsibility|
|---|---|
|kube-apiserver|Exposes Kubernetes API|
|etcd|Stores cluster state|
|kube-scheduler|Selects nodes|
|kube-controller-manager|Runs controllers|
|cloud-controller-manager|Cloud integration|

### kube-apiserver

The central API interface.

Responsibilities:

- Authentication.
- Authorization.
- Admission.
- Validation.
- API operations.
- Resource watches.
- Persistence coordination.

### etcd

A consistent key-value store used for Kubernetes cluster data.

Understand:

- Raft.
- Quorum.
- Leader election.
- Consistency.
- Backup.
- Restore.

Important: etcd stores Kubernetes API state, not container image files.

### kube-scheduler

Selects suitable nodes for unscheduled Pods.

It considers:

- Resource requests.
- Node affinity.
- Pod affinity.
- Taints and tolerations.
- Topology spread.
- Priority.
- Scheduling constraints.

### kube-controller-manager

Runs control loops.

Examples:

- Deployment controller.
- ReplicaSet controller.
- Node controller.
- Job controller.
- Namespace controller.

### cloud-controller-manager

Provides cloud-specific integrations.

Examples:

- Node management.
- Route management.
- Load balancer management.

It is not required in every Kubernetes installation.

## 9.4 Worker node components

|Component|Responsibility|
|---|---|
|kubelet|Node agent|
|Container runtime|Executes containers|
|kube-proxy|Service networking implementation|
|CNI|Pod networking|

Important:

kube-proxy is optional when an alternative networking implementation provides equivalent Service forwarding.

## 9.5 Control plane versus worker node

|Feature|Control Plane|Worker|
|---|---|---|
|API server|Yes|No|
|etcd|Usually|No|
|Scheduler|Yes|No|
|Controller manager|Yes|No|
|kubelet|Depends on distribution|Yes|
|Runtime|Depends on distribution|Yes|
|Application workloads|Depends on configuration|Yes|

## 9.6 What happens when we deploy a Pod?

text

```
             kubectl apply
                   |
                   v
               API SERVER
                   |
                   v
             Authentication
                   |
                   v
              Authorization
                   |
                   v
                Admission
                   |
                   v
               Validation
                   |
                   v
                  etcd
                   |
                   v
              Controllers
                   |
                   v
              Create Pods
                   |
                   v
                Scheduler
                   |
                   v
               Node Binding
                   |
                   v
                 kubelet
                   |
                   v
                   CRI
                   |
                   v
               containerd
                   |
                   v
                  runc
                   |
                   v
              Linux Kernel
                   |
                   v
              Application
```

This is a conceptual sequence. Kubernetes controllers, scheduling and node execution are asynchronous processes rather than one synchronous transaction.

## 9.7 LAB 10 — Inspect Kubernetes architecture

After Kind installation:

bash

```
kubectl get nodes -o wide

kubectl get pods -n kube-system

kubectl get namespaces

kubectl get events -A
```

Inspect Docker:

bash

```
docker ps
```

Inspect the Kind control plane:

bash

```
docker exec -it learning-control-plane sh
```

Inside:

bash

```
ps aux

ls /etc/kubernetes/manifests/

crictl info

crictl ps
```

## 9.8 Interview questions

1. What are the control plane components?
2. What is etcd?
3. What does the API server do?
4. What happens when the scheduler stops?
5. What happens when the API server becomes unavailable?
6. Can Kubernetes work without kube-proxy?
7. What is the difference between kubelet and containerd?

---

# 10. Kubernetes API and Control Plane Internals

**Priority: ADVANCED — HIGH INTERVIEW IMPORTANCE**

## 10.1 Kubernetes API

The Kubernetes API exposes cluster resources through HTTP-based API operations.

Understand:

- API groups.
- API versions.
- Resources.
- Objects.
- CRUD operations.
- LIST.
- WATCH.
- ResourceVersion.

## 10.2 Request processing

text

```
          API REQUEST
               |
               v
          API SERVER
               |
               v
         Authentication
               |
               v
         Authorization
               |
               v
          Admission
               |
               v
          Validation
               |
               v
          Persistence
               |
               v
              etcd
```

Distinguish:

- Authentication: Who are you?
- Authorization: What can you do?
- Admission: Should the request be accepted or modified?
- Validation: Is the resource valid?

## 10.3 Kubernetes API objects

Example:

yaml

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable
```

Understand:

- apiVersion.
- kind.
- metadata.
- spec.
- status.

## 10.4 Controllers and reconciliation

text

```
          Deployment
               |
               v
       Deployment Controller
               |
               v
           ReplicaSet
               |
               v
       ReplicaSet Controller
               |
               v
              Pods
```

## 10.5 Informers and watches

Learn:

- LIST.
- WATCH.
- Informers.
- Shared informer caches.
- Event handlers.
- Reconciliation loops.

## 10.6 Other internal mechanisms

|Concept|Purpose|
|---|---|
|ResourceVersion|Object update and concurrency tracking|
|OwnerReferences|Resource ownership|
|Finalizers|Cleanup before deletion|
|Garbage collection|Remove dependent objects|
|Leases|Coordination and heartbeats|
|Leader election|Select active controller|
|Static Pods|Node-managed Pod definitions|
|Admission webhooks|Custom API processing|
|CRDs|Extend Kubernetes API|
|API aggregation|Extend API server functionality|

### LAB 11 — Observe reconciliation

bash

```
kubectl create deployment reconcile-demo \
  --image=nginx:stable \
  --replicas=3
```

Watch:

bash

```
kubectl get deployments -w
```

In another terminal:

bash

```
kubectl get replicasets -w
```

Delete one Pod:

bash

```
kubectl delete pod <pod-name>
```

Observe replacement.

Questions:

1. Which controller detected the missing replica?
2. Why did a new Pod appear?
3. Why did deleting a Pod not permanently reduce Deployment replicas?

Cleanup:

bash

```
kubectl delete deployment reconcile-demo
```

---

# 11. Kubernetes Installation and Local Environment

**Priority: MUST KNOW**

## 11.1 Installation options

|Platform|Description|Priority|
|---|---|---|
|Kind|Kubernetes nodes run as containers|PRIMARY|
|Minikube|Local Kubernetes environment|Secondary|
|K3s|Lightweight Kubernetes distribution|EKS comparison|
|kubeadm|Conventional Kubernetes bootstrap|Industry important|
|EKS|Managed AWS Kubernetes|Advanced|
|Floci EKS|Local K3s-backed EKS implementation|AWS lab|

## 11.2 Why Kind?

Kind means Kubernetes IN Docker.

It runs Kubernetes nodes as containers.

Advantages:

- Low infrastructure overhead.
- Fast cluster creation.
- Repeatable labs.
- Multi-node configurations.
- Useful for development and testing.

Limitations:

- Nodes share the same host.
- It does not reproduce physical node isolation.
- It does not provide production-grade failure domains.

## 11.3 Installation order

The correct sequence is:

text

```
LINUX VM
   |
   v
DOCKER ENGINE
   |
   v
KUBECTL
   |
   v
KIND
   |
   v
KIND CLUSTER
   |
   v
KUBERNETES LABS
```

Floci is installed and started separately when required.

## 11.4 LAB 12 — Install Docker Engine

The following commands assume Ubuntu.

Install prerequisites:

bash

```
sudo apt-get update

sudo apt-get install -y ca-certificates curl
```

Create keyring:

bash

```
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker signing key:

bash

```
sudo curl -fsSL \
  https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

Set permissions:

bash

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Configure repository:

bash

```
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Install:

bash

```
sudo apt-get update

sudo apt-get install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Start:

bash

```
sudo systemctl enable --now docker
```

Verify:

bash

```
sudo docker version

sudo docker info

sudo docker run hello-world
```

Optional:

bash

```
sudo usermod -aG docker "$USER"
```

Log out and back in before using Docker without sudo.

**Security:** Membership in the Docker group grants powerful host-level privileges.

## 11.5 LAB 13 — Install kubectl

Follow the official Linux installation instructions:

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Download the stable version for the required architecture, verify its checksum and install it.

Verify:

bash

```
kubectl version --client
```

Maintain Kubernetes version compatibility using the official version-skew policy.

https://kubernetes.io/releases/version-skew-policy/

## 11.6 LAB 14 — Install Kind

Determine architecture:

bash

```
uname -m
```

Install the appropriate binary from the official release:

[https://kind.sigs.k8s.io/docs/user/quick-start/](https://kind.sigs.k8s.io/docs/user/quick-start/)

The documented stable Kind release at the time of this handbook's research is v0.33.0.

Verify:

bash

```
kind version
```

## 11.7 LAB 15 — Create the first cluster

bash

```
kind create cluster --name learning
```

Verify:

bash

```
kind get clusters

kubectl cluster-info

kubectl get nodes -o wide

kubectl get pods -A
```

## 11.8 LAB 16 — Understand Kind architecture

bash

```
docker ps

docker inspect learning-control-plane
```

Inspect:

bash

```
docker exec -it learning-control-plane sh
```

Inside:

bash

```
crictl info

crictl ps

crictl images
```

Conceptual architecture:

text

```
             LOCAL LINUX VM
                    |
                    v
                  DOCKER
                    |
                    v
             KIND NODE CONTAINER
                    |
                    v
               KUBERNETES
                    |
                    v
                containerd
                    |
                    v
                  runc
                    |
                    v
                 APPLICATION
```

## 11.9 Multi-node Kind

**Priority: OPTIONAL**

A multi-node configuration is useful for understanding scheduling, node affinity and rolling updates.

However, multiple Kind nodes do not create additional physical compute capacity.

Due to our memory constraint, keep this exercise optional.

## 11.10 kubeadm

**Priority: INDUSTRY IMPORTANT**

Understand conventional cluster installation:

- Runtime preparation.
- kubelet.
- kubeadm.
- Control-plane initialisation.
- Certificates.
- Static Pods.
- CNI installation.
- Worker joining.
- Cluster upgrades.

A full multi-VM implementation is deferred.

---

# 12. Kubernetes Objects and YAML

**Priority: MUST KNOW**

Understand:

- API groups.
- API versions.
- Kind.
- Metadata.
- Labels.
- Selectors.
- Annotations.
- Namespaces.
- Spec.
- Status.

Example:

yaml

```
apiVersion: v1
kind: Pod

metadata:
  name: nginx

spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

Commands:

bash

```
kubectl apply -f pod.yaml

kubectl get pods

kubectl describe pod nginx

kubectl delete -f pod.yaml
```

### LAB 17 — Create and inspect resources

Create:

- Namespace.
- Pod.
- Deployment.
- Service.

Inspect their YAML and compare desired state with observed status.

---

# 13. Pods and Workload Controllers

**Priority: MUST KNOW**

## 13.1 Pod

A Pod is the smallest deployable Kubernetes object.

A Pod contains one or more containers sharing certain resources.

Understand:

- Pod lifecycle.
- Pod IP.
- Shared network namespace.
- Shared volumes.
- Init containers.
- Sidecars.
- Ephemeral containers.
- Restart policies.

## 13.2 Workload controllers

|Controller|Purpose|
|---|---|
|Deployment|Stateless applications|
|ReplicaSet|Maintains Pod replicas|
|StatefulSet|Stateful applications|
|DaemonSet|Workload on selected nodes|
|Job|Finite execution|
|CronJob|Scheduled execution|

### LAB 18 — Create a Deployment

bash

```
kubectl create deployment nginx \
  --image=nginx:stable
```

Scale:

bash

```
kubectl scale deployment nginx --replicas=3
```

Verify:

bash

```
kubectl get deployments

kubectl get replicasets

kubectl get pods -o wide
```

---

# 14. Deployments and Application Lifecycle

**Priority: MUST KNOW**

Learn:

- Rolling updates.
- Rollbacks.
- Replica management.
- Revision history.
- MaxSurge.
- MaxUnavailable.
- Graceful termination.
- Readiness during updates.

### LAB 19 — Rolling deployment

1. Deploy Nginx.
2. Scale to three replicas.
3. Update the image.
4. Observe new Pods.
5. Verify rollout.
6. Roll back.
7. Introduce an invalid image.
8. Investigate the failed rollout.

Commands:

bash

```
kubectl rollout status deployment/nginx

kubectl rollout history deployment/nginx

kubectl rollout undo deployment/nginx
```

---

# PART IV — KUBERNETES NETWORKING AND STORAGE

# 15. Kubernetes Networking

**Priority: MUST KNOW — HIGH INTERVIEW IMPORTANCE**

## 15.1 Kubernetes network model

Understand:

- Pod-to-Pod communication.
- Pod-to-Service communication.
- External-to-Service communication.
- Node networking.
- DNS.
- Routing.

Every Pod receives a cluster IP through the networking implementation.

Containers within the same Pod share a network namespace.

## 15.2 Services

|Service|Purpose|
|---|---|
|ClusterIP|Internal access|
|NodePort|Node-level port exposure|
|LoadBalancer|External load balancing|
|ExternalName|DNS alias|

## 15.3 EndpointSlices

EndpointSlices represent backend endpoints associated with Services.

Understand:

- Service selectors.
- Pod labels.
- EndpointSlices.
- Readiness.
- Backend registration.

### LAB 20 — Create a Service

bash

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Inspect:

bash

```
kubectl get svc

kubectl get endpointslices

kubectl describe svc nginx
```

Test:

bash

```
kubectl port-forward service/nginx 8080:80
```

In another terminal:

bash

```
curl http://localhost:8080
```

---

# 16. CNI, CoreDNS and kube-proxy

**Priority: MUST KNOW**

## 16.1 CNI

Container Network Interface provides a standard integration mechanism for networking plugins.

Learn:

- IPAM.
- Pod interfaces.
- veth pairs.
- Routing.
- Network namespaces.
- Overlay networking.
- NetworkPolicy.

## 16.2 Networking implementations

|Implementation|Focus|
|---|---|
|Flannel|Overlay networking|
|Calico|Networking and policy|
|Cilium|eBPF-based networking|
|AWS VPC CNI|AWS-native Pod networking|

## 16.3 CoreDNS

CoreDNS provides cluster DNS.

Understand:

- Service DNS.
- Pod DNS.
- DNS search domains.
- CoreDNS configuration.
- DNS troubleshooting.

## 16.4 kube-proxy

Learn:

- iptables.
- nftables.
- IPVS.
- Service forwarding.
- NAT.
- Connection tracking.

Some networking implementations provide their own Service forwarding and do not require kube-proxy.

### LAB 21 — DNS troubleshooting

1. Deploy two applications.
2. Create a Service.
3. Resolve the Service DNS name.
4. Break the Service selector.
5. Inspect EndpointSlices.
6. Investigate CoreDNS.
7. Restore connectivity.

---

# 17. Ingress and Gateway API

**Priority: INDUSTRY IMPORTANT**

Learn:

- Ingress.
- Ingress controller.
- Host-based routing.
- Path-based routing.
- TLS termination.
- Gateway API.
- GatewayClass.
- Gateway.
- HTTPRoute.

Important:

Creating an Ingress resource does not automatically install an Ingress controller.

Gateway API is a separate API model with more expressive routing and infrastructure abstractions.

### LAB 22 — External application access

Deploy an application and expose it through an Ingress controller.

Investigate:

- Controller installation.
- Host routing.
- Path routing.
- Service backend.
- TLS.
- Controller logs.

This lab is optional if resources are constrained.

---

# 18. Configuration and Secrets

**Priority: MUST KNOW**

Learn:

- ConfigMaps.
- Secrets.
- Environment variables.
- Volume-based configuration.
- Immutable configuration.
- External Secrets integrations.
- Encryption at rest.

Important:

Base64 encoding is not encryption.

Kubernetes Secrets require appropriate RBAC and storage protection.

### LAB 23 — Configuration management

1. Create a ConfigMap.
2. Inject it into a Pod.
3. Update the ConfigMap.
4. Observe application behaviour.
5. Create a Secret.
6. Mount it as a file.
7. Investigate access permissions.

---

# 19. Storage and CSI

**Priority: MUST KNOW**

## 19.1 Storage concepts

Learn:

- Volumes.
- PersistentVolumes.
- PersistentVolumeClaims.
- StorageClasses.
- Static provisioning.
- Dynamic provisioning.
- Reclaim policies.
- Access modes.
- CSI.

## 19.2 CSI architecture

Container Storage Interface allows Kubernetes to integrate with storage providers.

Understand:

- Controller plugin.
- Node plugin.
- Provisioning.
- Attach.
- Mount.
- Unmount.
- Volume lifecycle.

## 19.3 AWS storage integrations

|Service|Purpose|
|---|---|
|EBS|Block storage|
|EFS|Shared file storage|
|EBS CSI|EBS integration|
|EFS CSI|EFS integration|

### LAB 24 — Persistent storage

1. Create a PVC.
2. Create a Pod using the PVC.
3. Write data.
4. Delete the Pod.
5. Recreate the Pod.
6. Verify persistence.

### LAB 25 — Storage failure

Introduce:

- Missing StorageClass.
- Invalid PVC request.
- Incorrect volume mount.
- Insufficient capacity.

Investigate:

bash

```
kubectl get pv

kubectl get pvc -A

kubectl describe pvc <pvc-name>

kubectl get events -A
```

---

# PART V — SCHEDULING, SECURITY AND OPERATIONS

# 20. Scheduling and Resource Management

**Priority: MUST KNOW**

## 20.1 Resource requests and limits

Understand:

- CPU requests.
- CPU limits.
- Memory requests.
- Memory limits.
- Node Allocatable.
- CPU throttling.
- OOMKilled.

## 20.2 Scheduling mechanisms

Learn:

- Node selectors.
- Node affinity.
- Pod affinity.
- Pod anti-affinity.
- Taints.
- Tolerations.
- Topology spread constraints.
- PriorityClass.
- Preemption.
- Eviction.
- ResourceQuota.
- LimitRange.

## 20.3 QoS classes

|Class|General behaviour|
|---|---|
|Guaranteed|Requests and limits are configured appropriately and equally for every container|
|Burstable|Requests and limits differ or are partially specified|
|BestEffort|No CPU or memory requests/limits|

### LAB 26 — Scheduling investigation

Create a Pod with resource requests exceeding available node capacity.

Investigate:

bash

```
kubectl describe pod <pod-name>

kubectl describe node <node-name>

kubectl get events --sort-by=.lastTimestamp
```

Explain the difference between:

- Insufficient resources.
- Node pressure.
- CPU throttling.
- OOMKilled.
- Eviction.

---

# 21. Health Checks and Self-Healing

**Priority: MUST KNOW**

Learn:

- Liveness probes.
- Readiness probes.
- Startup probes.
- Restart policies.
- Container lifecycle.
- Pod conditions.
- Node health.
- PodDisruptionBudgets.

Understand:

A running container does not automatically mean an application is ready to receive traffic.

### LAB 27 — Probe failure

1. Deploy an application.
2. Configure an incorrect readiness probe.
3. Observe Pod readiness.
4. Inspect EndpointSlices.
5. Correct the probe.
6. Verify recovery.

---

# 22. Kubernetes Security and RBAC

**Priority: MUST KNOW — HIGH INTERVIEW IMPORTANCE**

## 22.1 Security fundamentals

Learn:

- Authentication.
- Authorization.
- Admission.
- RBAC.
- ServiceAccounts.
- SecurityContext.
- Capabilities.
- Seccomp.
- Pod Security Standards.
- Pod Security Admission.
- NetworkPolicy.
- Audit logging.
- Encryption at rest.

## 22.2 RBAC objects

|Object|Purpose|
|---|---|
|Role|Namespaced permissions|
|ClusterRole|Cluster-level or reusable permissions|
|RoleBinding|Binds permissions in a namespace|
|ClusterRoleBinding|Binds permissions cluster-wide|
|ServiceAccount|Workload identity within Kubernetes|

## 22.3 LAB 28 — RBAC

Create:

- ServiceAccount.
- Role.
- RoleBinding.

Test:

bash

```
kubectl auth can-i get pods

kubectl get serviceaccounts

kubectl get roles,rolebindings -A

kubectl get clusterroles,clusterrolebindings
```

Understand why a workload should not automatically receive cluster-admin privileges.

---

# 23. Troubleshooting and Debugging

**Priority: MUST KNOW — HIGHEST INTERVIEW IMPORTANCE**

Troubleshooting must be taught as a structured engineering process.

## 23.1 Common failure states

|Failure|Investigation|
|---|---|
|Pending|Scheduling, resources, PVC|
|CrashLoopBackOff|Logs, configuration, probes|
|ImagePullBackOff|Registry, image, credentials|
|OOMKilled|Memory limits and usage|
|NodeNotReady|Kubelet and node health|
|DNS failure|CoreDNS and networking|
|Service inaccessible|Selectors and EndpointSlices|
|PVC Pending|StorageClass and provisioning|
|Failed rollout|Deployment conditions|
|ContainerCreating|Runtime, networking, volumes|

## 23.2 Core commands

bash

```
kubectl get pods -A

kubectl describe pod <pod>

kubectl logs <pod>

kubectl logs <pod> --previous

kubectl get events -A

kubectl get nodes

kubectl describe node <node>

kubectl get svc

kubectl get endpointslices -A

kubectl get pvc -A
```

## 23.3 Debugging methodology

text

```
IDENTIFY SYMPTOM
       |
       v
CHECK RESOURCE STATUS
       |
       v
DESCRIBE RESOURCE
       |
       v
INSPECT EVENTS
       |
       v
CHECK LOGS
       |
       v
CHECK DEPENDENCIES
       |
       v
IDENTIFY ROOT CAUSE
       |
       v
APPLY CORRECTION
       |
       v
VERIFY RECOVERY
```

### LAB 29 — Failure injection

Complete the following scenarios:

1. Invalid image.
2. Incorrect container command.
3. Failed readiness probe.
4. Memory exhaustion.
5. Missing ConfigMap.
6. Incorrect Service selector.
7. Invalid PVC.
8. Insufficient scheduling resources.
9. DNS failure.
10. RBAC permission failure.

For every failure, document:

- Initial symptom.
- Investigation commands.
- Expected output.
- Root cause.
- Corrective action.
- Verification.

---

# 24. Cluster Administration

**Priority: INDUSTRY IMPORTANT**

Learn:

- kubeconfig.
- Multiple contexts.
- Node maintenance.
- Cordon.
- Drain.
- Uncordon.
- Cluster upgrades.
- Certificates.
- etcd backup.
- etcd recovery.
- High availability.
- Version compatibility.
- API deprecations.

Commands:

bash

```
kubectl config get-contexts

kubectl config current-context

kubectl config use-context <context>

kubectl cordon <node>

kubectl drain <node> --ignore-daemonsets

kubectl uncordon <node>
```

Understand why draining a node is different from simply stopping its containers.

---

# 25. Monitoring and Observability

**Priority: INDUSTRY IMPORTANT**

Learn:

- Metrics.
- Logs.
- Events.
- Traces.
- Metrics Server.
- Prometheus.
- Grafana.
- OpenTelemetry.
- Kubernetes audit logs.

Initially use:

bash

```
kubectl get events -A

kubectl top nodes

kubectl top pods -A
```

The `kubectl top` commands require a compatible Metrics API provider.

A complete monitoring stack is deferred because of the 4 GB memory constraint.

Understand the architecture theoretically before deploying it.

---

# 26. Production Kubernetes Architecture

**Priority: INDUSTRY IMPORTANT**

Understand:

- High availability.
- Multi-node architecture.
- Multi-AZ deployment.
- Control-plane redundancy.
- Workload replicas.
- PodDisruptionBudgets.
- Rolling updates.
- Graceful termination.
- Resource management.
- Security boundaries.
- Backup.
- Disaster recovery.
- Application resilience.

Important:

Three replicas on one node do not provide node-level high availability.

Understand failure domains:

text

```
             REGION
                |
        +-------+-------+
        |               |
        v               v
      AZ-A             AZ-B
        |               |
        v               v
      NODE-1           NODE-2
        |               |
        v               v
      PODS             PODS
```

A production architecture must consider node, availability-zone and regional failures.

---

# PART VI — AMAZON EKS

# 27. Amazon EKS Architecture

**Priority: INDUSTRY IMPORTANT — HIGH INTERVIEW IMPORTANCE**

## 27.1 What is Amazon EKS?

Amazon Elastic Kubernetes Service is AWS's managed Kubernetes service.

It provides a Kubernetes-conformant control plane while allowing workloads to run on supported AWS compute infrastructure.

Learn the difference between:

- Upstream Kubernetes.
- Self-managed Kubernetes.
- Amazon EKS.
- EKS managed node groups.
- EKS Fargate.
- EKS Auto Mode.

## 27.2 EKS architecture

Use the official AWS architecture documentation as the reference.

Amazon EKS Documentation

A fundamental distinction is that the EKS control plane is managed by AWS, while customer workloads generally execute in the customer's AWS infrastructure.

text

```
                 AWS ACCOUNT
                      |
          +-----------+-----------+
          |                       |
          v                       v
     AWS-MANAGED VPC         CUSTOMER VPC
          |                       |
          v                       v
      EKS CONTROL PLANE       WORKER NODES
          |                       |
     +----+-----+                 |
     |    |     |                 v
     v    v     v               PODS
    API  etcd Scheduler
     |
     v
  Controllers
```

This is a conceptual representation, not a network topology diagram.

AWS documents the control-plane and customer-VPC separation, including the communication paths between them.

## 27.3 EKS control plane

Learn:

- Managed API servers.
- Managed etcd.
- Control-plane availability.
- Cluster endpoint.
- Public endpoint.
- Private endpoint.
- Cross-account network interfaces.
- Cluster security groups.
- Logging.

## 27.4 EKS compute options

|Compute|Explanation|
|---|---|
|Managed Node Groups|AWS-managed EC2 worker lifecycle|
|Self-managed Nodes|Customer-managed EC2 workers|
|Fargate|Serverless Pod execution|
|EKS Auto Mode|Automated compute, storage and networking infrastructure|

Understand the differences in node lifecycle, scheduling and operational responsibility.

## 27.5 EKS networking

**Priority: MUST KNOW**

Learn:

- VPC.
- Subnets.
- Availability Zones.
- ENIs.
- Security groups.
- Route tables.
- NAT gateways.
- Internet gateways.
- Private endpoints.
- Public endpoints.
- VPC CNI.
- Pod IP allocation.

### Important distinction

Generic Kubernetes networking and AWS VPC networking are not the same.

In an EKS cluster using Amazon VPC CNI, Pods obtain VPC-routable IP addresses through the networking implementation.

Understand:

text

```
POD
 |
 v
VPC CNI
 |
 v
ENI / IP ALLOCATION
 |
 v
VPC ROUTING
 |
 v
AWS NETWORK
```

### EKS networking scenarios

1. Pod cannot obtain an IP.
2. Pod subnet runs out of addresses.
3. Node joins but cannot reach the API server.
4. Pod cannot access an external service.
5. Security group blocks traffic.
6. Private endpoint is unreachable.

---

# 28. EKS IAM, Authentication and Authorization

**Priority: MUST KNOW — VERY HIGH INTERVIEW IMPORTANCE**

This is one of the most important EKS interview subjects.

## 28.1 Four different identities

Never treat all AWS and Kubernetes identities as interchangeable.

|Identity|Responsibility|
|---|---|
|Human IAM identity|Access to AWS and EKS management|
|Kubernetes identity|Access to Kubernetes API resources|
|Node IAM role|Permissions required by worker infrastructure|
|Workload IAM identity|Permissions used by applications|

## 28.2 IAM authentication

Understand:

- AWS IAM.
- STS.
- Temporary credentials.
- SigV4.
- `aws eks get-token`.
- EKS access entries.
- Authentication mapping.

## 28.3 Kubernetes RBAC

IAM authentication does not automatically grant unrestricted access to Kubernetes resources.

Kubernetes RBAC determines what an authenticated Kubernetes identity can do.

## 28.4 EKS access entries

Learn:

- AccessEntry.
- Access policies.
- Kubernetes group mapping.
- Cluster access.
- Namespace access.
- Legacy aws-auth ConfigMap.

Prioritise modern EKS access entries while understanding the older mechanism.

## 28.5 IRSA

IAM Roles for Service Accounts associates IAM roles with Kubernetes ServiceAccounts using an OIDC identity provider.

Understand:

- OIDC.
- ServiceAccount.
- Projected token.
- Trust policy.
- AssumeRoleWithWebIdentity.
- Temporary credentials.

## 28.6 EKS Pod Identity

Learn:

- Pod Identity associations.
- Pod Identity Agent.
- Credential delivery.
- IAM roles.
- Trust policies.
- Session tags.

### IRSA versus EKS Pod Identity

|Feature|IRSA|EKS Pod Identity|
|---|---|---|
|Identity mechanism|OIDC federation|EKS Pod Identity|
|Association|ServiceAccount annotation|Pod Identity association|
|Agent|No node agent required for credential delivery|Agent required on supported nodes|
|Credential delivery|Web identity flow|Container credential provider|
|AWS role|IAM role|IAM role|

### Interview scenarios

1. Application can access Kubernetes but cannot access S3.
2. IAM user can access AWS but cannot list Pods.
3. Node can pull images but application cannot access S3.
4. Workload receives AccessDenied.
5. Pod Identity association exists but credentials are unavailable.
6. Trust policy does not match the workload identity.

---

# 29. EKS Container Registry and ECR

**Priority: MUST KNOW**

## 29.1 ECR

Amazon Elastic Container Registry is AWS's container image registry.

Understand:

- Repositories.
- Image tags.
- Image digests.
- Authentication.
- Repository policies.
- IAM policies.
- Lifecycle policies.
- Image scanning.
- Cross-account access.

## 29.2 EKS image-pull lifecycle

text

```
APPLICATION SOURCE
       |
       v
   DOCKER BUILD
       |
       v
      IMAGE
       |
       v
      ECR
       |
       v
   NODE RUNTIME
       |
       v
   CONTAINERD
       |
       v
      POD
```

Understand that the node runtime performs the image pull, not the application process.

## 29.3 ECR troubleshooting

Investigate:

- Incorrect registry hostname.
- Incorrect repository.
- Invalid image tag.
- Missing authentication.
- Missing IAM permission.
- Cross-account repository policy.
- Network connectivity.
- Runtime registry configuration.

---

# 30. EKS Storage Integrations

**Priority: INDUSTRY IMPORTANT**

Learn:

### EBS CSI

- Block storage.
- Volume provisioning.
- Volume attachment.
- Availability Zone constraints.
- PersistentVolume.
- PersistentVolumeClaim.
- StorageClass.

### EFS CSI

- Shared file storage.
- Network file access.
- Mount targets.
- Security groups.
- Access points.
- Persistent storage.

### EKS storage scenarios

1. PVC remains Pending.
2. EBS volume cannot attach.
3. Pod is scheduled in a different Availability Zone.
4. EFS mount fails.
5. CSI driver is unavailable.
6. Workload loses data after Pod recreation.

---

# 31. EKS Load Balancing and Application Networking

**Priority: INDUSTRY IMPORTANT**

Learn:

- AWS Load Balancer Controller.
- Application Load Balancer.
- Network Load Balancer.
- Ingress.
- Gateway API.
- Target groups.
- IP targets.
- Instance targets.
- Security groups.
- Health checks.
- TLS certificates.
- Route 53.

Understand the complete traffic path:

text

```
CLIENT
  |
  v
ROUTE 53
  |
  v
APPLICATION LOAD BALANCER
  |
  v
TARGET GROUP
  |
  v
KUBERNETES SERVICE
  |
  v
POD
```

### Interview scenarios

1. Ingress exists but no ALB is created.
2. Load balancer is created but targets are unhealthy.
3. Security group prevents traffic.
4. Pod is healthy but target group reports unhealthy.
5. TLS certificate is invalid.
6. Service endpoints are missing.

---

# 32. EKS Cluster Operations and Production Engineering

**Priority: INDUSTRY IMPORTANT**

Learn:

- Cluster upgrades.
- Managed node group upgrades.
- Kubernetes version compatibility.
- Add-ons.
- Cluster autoscaling.
- Karpenter.
- EKS Auto Mode.
- Node replacement.
- PodDisruptionBudgets.
- Monitoring.
- CloudWatch.
- Audit logs.
- Backup.
- Disaster recovery.

Understand what AWS manages and what the customer remains responsible for.

---

# PART VII — FLOCI AWS INTEGRATION LABORATORY

# 33. Floci Architecture and Learning Strategy

**Priority: MUST PRACTISE**

## 33.1 Why Floci?

Floci is selected as the local AWS integration platform.

Its approach differs from conventional API-only mocks.

According to its documentation, complex data services can run their actual engines in Docker and expose their wire protocols. Its AWS service integrations use IAM and SigV4 authentication.

This makes it useful for experimenting with AWS service interactions without immediately requiring a paid AWS environment.

Official references:

- https://floci.io/
- [https://floci.io/floci/services/eks/](https://floci.io/floci/services/eks/)
- https://floci.io/floci/services/ecr/
- [https://floci.io/floci/configuration/environment-variables/](https://floci.io/floci/configuration/environment-variables/)

## 33.2 Important distinction

Floci provides different levels of implementation fidelity.

|Category|Meaning|
|---|---|
|Real service engine|Actual underlying service engine|
|Real Kubernetes|Workloads execute inside K3s|
|AWS-compatible API|AWS-compatible API behaviour|
|Metadata-backed|Resource state is stored without equivalent infrastructure|
|Simulated infrastructure|Selected infrastructure behaviour is reproduced locally|
|Unsupported|Functionality is not currently implemented|

Never assume that every AWS feature behaves exactly like its production counterpart.

## 33.3 Floci EKS architecture

text

```
                 LOCAL LINUX VM
                       |
                       v
                     DOCKER
                       |
                       v
                     FLOCI
                       |
             +---------+---------+
             |                   |
             v                   v
          EKS API             ECR API
             |                   |
             v                   v
        K3s Container       Registry Engine
             |                   |
             v                   |
        Kubernetes <-------------+
             |
             v
          containerd
             |
             v
          Workloads
```

## 33.4 Floci EKS modes

|Mode|Behaviour|
|---|---|
|Mock|EKS metadata only|
|Real|K3s-backed Kubernetes cluster|

For actual Kubernetes learning, use real mode.

## 33.5 Important implementation limitations

The current Floci EKS documentation describes the following behaviours.

|Feature|Floci behaviour|
|---|---|
|Kubernetes cluster|K3s-backed|
|Managed node groups|Shared K3s node representation|
|Multiple node groups|Do not assume independent worker fleets|
|Fargate profiles|Metadata-only|
|Add-on management|Metadata-backed|
|Pod Identity|Implemented credential injection and delivery|
|ECR image pulling|Containerd registry mirror|
|Auto Mode|Selected functionality implemented|
|AWS control plane|Not equivalent to AWS-managed control plane|
|Multi-AZ control plane|Not reproduced as genuine AWS infrastructure|

An important nuance: Floci's EKS K3s container can represent the control plane and workload capacity differently from real EKS. Its exact scheduling behaviour depends on whether node groups or Auto Mode compute are configured.

These details must be checked against the version of Floci being used.

---

# 34. Floci Installation and Configuration

**Priority: MUST PRACTISE**

## 34.1 Installation

Follow the official installation documentation:

https://floci.io/

Use the documented Docker installation or Docker Compose configuration.

Do not run unnecessary services during initial Kubernetes labs.

## 34.2 Resource planning

Our default approach:

text

```
KIND LABS
   |
   v
STOP KIND IF NOT REQUIRED
   |
   v
START FLOCI
   |
   v
START ONE EKS CLUSTER
   |
   v
RUN AWS INTEGRATION LAB
   |
   v
STOP FLOCI WHEN FINISHED
```

Record:

- Floci version.
- Docker image versions.
- K3s version.
- Available memory.
- Enabled services.
- Docker network.
- Persistent data location.

## 34.3 Verify Floci

Use:

bash

```
docker ps

docker stats

free -h
```

Configure the AWS CLI endpoint according to Floci's official documentation.

Example:

bash

```
aws --endpoint-url=http://localhost:4566 sts get-caller-identity
```

The precise credentials and region should follow the configured Floci account.

---

# 35. Floci EKS Cluster Creation

**Priority: MUST PRACTISE**

## 35.1 Objective

Create an EKS-compatible cluster and connect to its actual Kubernetes API.

## 35.2 Understand the workflow

text

```
AWS CLI
   |
   v
FLOCI EKS API
   |
   v
CREATE CLUSTER
   |
   v
K3S CONTAINER
   |
   v
KUBERNETES API
   |
   v
KUBECTL
   |
   v
DEPLOY WORKLOADS
```

## 35.3 LAB — Create an EKS cluster

Use the AWS CLI endpoint and parameters from the current Floci EKS documentation.

Example:

bash

```
aws --endpoint-url=http://localhost:4566 \
  eks create-cluster \
  --name learning-eks \
  --role-arn arn:aws:iam::000000000000:role/eks-role \
  --version 1.36
```

The example version is illustrative. Select a version supported by the installed Floci release and record the resolved K3s image.

Inspect:

bash

```
aws --endpoint-url=http://localhost:4566 \
  eks describe-cluster \
  --name learning-eks
```

Retrieve kubeconfig using the documented Floci-compatible EKS workflow:

bash

```
aws --endpoint-url=http://localhost:4566 \
  eks update-kubeconfig \
  --name learning-eks
```

Verify:

bash

```
kubectl get nodes -o wide

kubectl get pods -A
```

## 35.4 Important verification

Confirm:

- Cluster API is reachable.
- Kubernetes version is correct.
- K3s node is Ready.
- System Pods are healthy.
- Kubeconfig points to Floci.
- The cluster is not accidentally using the Kind context.

Always inspect:

bash

```
kubectl config current-context

kubectl config get-contexts
```

---

# 36. Floci ECR Integration

**Priority: MUST PRACTISE — HIGH INTERVIEW IMPORTANCE**

This is one of the most useful practical exercises.

## 36.1 Objective

Build an application image, publish it to Floci ECR and deploy it into Floci EKS.

## 36.2 Architecture

text

```
APPLICATION SOURCE
       |
       v
   DOCKER BUILD
       |
       v
  FLOCI ECR REPOSITORY
       |
       v
   IMAGE PUSH
       |
       v
CONTAINERD REGISTRY MIRROR
       |
       v
    FLOCI K3S
       |
       v
KUBERNETES DEPLOYMENT
       |
       v
   RUNNING POD
```

## 36.3 LAB — Create ECR repository

bash

```
aws --endpoint-url=http://localhost:4566 \
  ecr create-repository \
  --repository-name hello-kubernetes
```

Retrieve repository information:

bash

```
aws --endpoint-url=http://localhost:4566 \
  ecr describe-repositories \
  --repository-names hello-kubernetes
```

Build the application:

bash

```
docker build -t hello-kubernetes:v1 .
```

Tag it using the repository URI returned by Floci.

Push:

bash

```
docker push <repository-uri>:v1
```

## 36.4 Deploy into Floci EKS

Create a Deployment referencing the image.

yaml

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hello-kubernetes

spec:
  replicas: 1

  selector:
    matchLabels:
      app: hello-kubernetes

  template:
    metadata:
      labels:
        app: hello-kubernetes

    spec:
      containers:
        - name: application
          image: <repository-uri>:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
```

Apply:

bash

```
kubectl apply -f deployment.yaml
```

Verify:

bash

```
kubectl get pods

kubectl describe pod <pod-name>

kubectl logs <pod-name>
```

## 36.5 Important ECR mirror limitations

Floci documents automatic registry mirroring for supported account and hostname combinations.

Do not assume:

- Every AWS account is mirrored.
- Every ECR registry URI works.
- Public registries are automatically mirrored.
- Cross-account image pulls work without additional validation.

The registry mirror is configured when the K3s node is created. Existing nodes may require replacement to pick up changed mirror configuration.

## 36.6 Interview scenario

**Question:** The image exists in ECR, but the Pod cannot pull it. What do you investigate?

Answer:

1. Image URI.
2. Repository.
3. Image tag.
4. Registry hostname.
5. Authentication.
6. IAM permissions.
7. Containerd configuration.
8. Network connectivity.
9. Pod events.

---

# 37. Floci IAM and EKS Authentication

**Priority: MUST PRACTISE**

## 37.1 Objective

Understand how AWS identities authenticate to Kubernetes.

## 37.2 Authentication flow

text

```
AWS CLI
   |
   v
AWS CREDENTIALS
   |
   v
STS / SIGV4 TOKEN
   |
   v
EKS TOKEN WEBHOOK
   |
   v
IDENTITY RESOLUTION
   |
   v
KUBERNETES AUTHENTICATION
   |
   v
KUBERNETES AUTHORIZATION
```

Floci documents validation of SigV4-presigned identity requests for its EKS token workflow.

It also documents important account-scoping behaviour and access mappings.

Some non-worker callers retain a `system:masters` mapping to cluster-admin.

**This is a significant difference to understand when comparing Floci with a properly restricted production EKS environment.**

## 37.3 LAB — Test Kubernetes access

1. Create an EKS cluster.
2. Configure AWS CLI access.
3. Generate kubeconfig.
4. Run kubectl.
5. Inspect current identity.
6. Inspect permissions.

Commands:

bash

```
kubectl auth can-i get pods

kubectl auth can-i create deployments

kubectl get nodes
```

Explain the difference between:

- AWS API permissions.
- EKS cluster authentication.
- Kubernetes RBAC.

---

# 38. Floci EKS Pod Identity and IRSA

**Priority: ADVANCED — INDUSTRY IMPORTANT**

## 38.1 Objective

Understand how applications running inside Kubernetes obtain AWS credentials.

## 38.2 Pod Identity

Learn:

- Pod Identity associations.
- ServiceAccounts.
- IAM roles.
- Trust policies.
- Pod Identity Agent.
- Credential endpoints.
- Temporary credentials.

Floci implements a Pod Identity credential-delivery mechanism using admission-time injection and a credential endpoint.

It requires the appropriate supported add-on configuration in the documented implementation.

## 38.3 IRSA

Understand:

- OIDC.
- Projected ServiceAccount tokens.
- Trust relationships.
- AssumeRoleWithWebIdentity.
- Temporary credentials.

## 38.4 LAB — Workload identity

Objective:

Create a workload that uses an associated IAM role to access a supported AWS service.

Procedure:

1. Create an IAM role.
2. Define its trust policy.
3. Create a Kubernetes ServiceAccount.
4. Create the appropriate EKS identity association.
5. Install the required supported add-on where applicable.
6. Deploy an application using the ServiceAccount.
7. Access a supported Floci AWS service.
8. Verify permissions.
9. Remove permissions and observe failure.

## 38.5 Questions

- Why should an application not use permanent AWS access keys?
- What is the difference between IRSA and Pod Identity?
- What does STS do?
- What is a trust policy?
- What happens when the IAM role is deleted?
- Why can a Pod have valid Kubernetes permissions but invalid AWS permissions?

---

# 39. Floci AWS Service Integrations

**Priority: INDUSTRY IMPORTANT / PRACTICAL REFERENCE**

The objective is to understand how Kubernetes workloads communicate with external AWS services.

Prioritise services that represent common production application dependencies.

|AWS service|Kubernetes integration|Learning priority|
|---|---|---|
|ECR|Container image distribution|MUST KNOW|
|IAM|Workload identity|MUST KNOW|
|STS|Temporary credentials|MUST KNOW|
|S3|Object storage|HIGH|
|RDS|Relational databases|HIGH|
|ElastiCache|Caching|HIGH|
|SQS|Asynchronous messaging|HIGH|
|SNS|Notifications|HIGH|
|Secrets Manager|External secrets|HIGH|
|KMS|Encryption|INDUSTRY IMPORTANT|
|CloudWatch|Logs and monitoring|INDUSTRY IMPORTANT|
|Lambda|Event-driven integration|ADVANCED|
|ECS|Container platform comparison|REFERENCE|
|MSK|Managed Kafka|ADVANCED|
|OpenSearch|Search and analytics|ADVANCED|
|EFS|Shared file storage|INDUSTRY IMPORTANT|

The presence of an AWS-compatible API does not automatically mean every Kubernetes integration or controller is implemented.

Validate each service individually.

## 39.1 S3 integration

Scenario:

An application running in Kubernetes needs to store files in S3.

Understand:

- IAM identity.
- STS credentials.
- Bucket policies.
- S3 permissions.
- Endpoint configuration.
- Object lifecycle.

LAB:

Deploy an application that writes an object to a Floci S3 bucket.

Verify:

- Successful authentication.
- Successful write.
- Successful read.
- AccessDenied behaviour when permissions are removed.

## 39.2 RDS integration

Scenario:

A Kubernetes application connects to a managed relational database.

Understand:

- Database endpoint.
- DNS.
- Network connectivity.
- Security groups in real AWS.
- Database credentials.
- Connection pooling.
- Database availability.

LAB:

Use Floci's supported RDS implementation to understand the application-to-database integration path.

Do not assume a local database container reproduces AWS VPC security-group behaviour.

## 39.3 ElastiCache integration

Scenario:

An application uses Redis-compatible caching.

Understand:

- Cache endpoint.
- Network connectivity.
- Authentication.
- Cache invalidation.
- Application fallback.
- Cache availability.

LAB:

Connect an application to a supported Floci ElastiCache engine.

## 39.4 SQS and SNS integration

Understand:

- Producers.
- Consumers.
- Queues.
- Topics.
- Subscriptions.
- Dead-letter queues.
- Retry behaviour.
- Message visibility.
- At-least-once delivery.

LAB:

Build a small asynchronous application:

text

```
KUBERNETES PRODUCER
        |
        v
       SQS
        |
        v
KUBERNETES CONSUMER
        |
        v
       S3
```

## 39.5 Secrets Manager and KMS

Understand:

- Secret retrieval.
- IAM permissions.
- Encryption.
- KMS keys.
- Rotation.
- External Secrets Operator as a future integration.

Do not confuse AWS Secrets Manager with Kubernetes Secrets.

---

# 40. Floci Multi-Account Integration

**Priority: ADVANCED**

## 40.1 Objective

Understand AWS account boundaries and cross-account access.

Example:

text

```
              AWS ORGANIZATION
                     |
         +-----------+-----------+
         |           |           |
         v           v           v
     ACCOUNT A   ACCOUNT B   ACCOUNT C
         |           |           |
         v           v           v
        EKS         ECR         RDS
         |
         v
     WORKLOAD
         |
         v
    ASSUME ROLE
         |
         v
     ACCOUNT B
```

## 40.2 Learn

- AWS Organizations.
- Account isolation.
- IAM trust policies.
- Cross-account AssumeRole.
- STS.
- ECR repository policies.
- S3 bucket policies.
- Private networking.
- Centralised logging.

## 40.3 LAB — Cross-account access

1. Create two Floci account contexts.
2. Create an IAM role in the target account.
3. Define a trust relationship.
4. Assume the role.
5. Verify the resulting identity.
6. Access an authorised resource.
7. Remove permissions.
8. Verify access is denied.

## 40.4 Important limitation

Floci account isolation and API behaviour are useful for learning identity and service interactions.

They do not automatically reproduce the complete AWS multi-account networking environment.

Real cross-account VPC connectivity, PrivateLink and Transit Gateway behaviour must be studied separately.

---

# PART VIII — END-TO-END ENGINEERING PROJECT

# 41. Kubernetes and EKS Capstone

**Priority: MUST PRACTISE**

Build a small application with:

- Frontend.
- Backend.
- Database.
- Container images.
- Kubernetes Deployments.
- Services.
- ConfigMaps.
- Secrets.
- Persistent storage.
- Health checks.
- Resource requests.
- Resource limits.
- Ingress.

## 41.1 Architecture

text

```
               USER
                 |
                 v
              INGRESS
                 |
                 v
             FRONTEND
                 |
                 v
              BACKEND
                 |
          +------+------+
          |             |
          v             v
       DATABASE       S3
          |
          v
     PERSISTENT DATA
```

## 41.2 Implementation phases

### Phase 1 — Local Docker

Build and run all application components.

### Phase 2 — Kind

Deploy the application using Kubernetes manifests.

### Phase 3 — Kubernetes operations

Implement:

- Scaling.
- Rolling updates.
- Probes.
- Resource limits.
- Persistent storage.
- Security.

### Phase 4 — Failure injection

Introduce:

- Invalid images.
- Incorrect configuration.
- Service connectivity failure.
- Database unavailability.
- Memory exhaustion.
- PVC problems.

### Phase 5 — Floci

Build images and publish them to Floci ECR.

Deploy into Floci EKS.

### Phase 6 — AWS integrations

Add:

- IAM workload identity.
- S3.
- RDS.
- SQS.
- Secrets Manager.

Only add services when the previous integration is understood.

### Phase 7 — Documentation

Document:

- Architecture.
- Deployment.
- Configuration.
- Networking.
- Identity.
- Failure scenarios.
- Troubleshooting.
- Differences between Kind and Floci.

---

# PART IX — INTERVIEW PREPARATION

# 42. Scenario-Based Interview Preparation

**Priority: MUST KNOW**

The handbook must include scenario-driven questions throughout the chapters.

The following are mandatory interview scenarios.

## Scenario 1 — Application works in Docker but fails in Kubernetes

Investigate:

- Image compatibility.
- Image pull.
- Ports.
- Environment variables.
- Configuration.
- Probes.
- Resource limits.
- Networking.

## Scenario 2 — Pod is Running but application is inaccessible

Investigate:

- Readiness.
- Service selector.
- EndpointSlices.
- targetPort.
- DNS.
- NetworkPolicy.

## Scenario 3 — Deployment has three replicas but only two Pods are running

Investigate:

- ReplicaSet.
- Scheduling.
- Events.
- Resource requests.
- Container startup.
- Node health.

## Scenario 4 — Application loses database data after Pod recreation

Investigate:

- Volume.
- PVC.
- PV.
- StorageClass.
- Reclaim policy.
- StatefulSet.

## Scenario 5 — Pod cannot pull an ECR image

Investigate:

- Repository URI.
- Registry hostname.
- IAM.
- Authentication.
- Repository policy.
- Container runtime.
- Network.

## Scenario 6 — Application cannot access S3

Investigate:

- ServiceAccount.
- IAM role.
- Trust policy.
- Pod Identity or IRSA.
- STS.
- Bucket policy.
- Endpoint configuration.

## Scenario 7 — Node joins but remains NotReady

Investigate:

- kubelet.
- Runtime.
- CNI.
- Node conditions.
- Network connectivity.
- Resource pressure.

## Scenario 8 — Load balancer is not created

Investigate:

- Service or Ingress.
- Controller.
- IAM permissions.
- Subnets.
- Security groups.
- AWS API connectivity.

## Scenario 9 — PVC remains Pending

Investigate:

- StorageClass.
- CSI controller.
- Provisioning.
- Access modes.
- Availability Zone constraints.

## Scenario 10 — Application cannot communicate across namespaces

Investigate:

- Service DNS.
- Namespace.
- NetworkPolicy.
- Pod selectors.
- Application listening address.

## 42.1 Interview question difficulty

|Level|Expected knowledge|
|---|---|
|Foundation|Define and explain concepts|
|Intermediate|Explain execution mechanisms|
|Advanced|Analyse interactions between components|
|Senior|Design, troubleshoot and justify production architecture|

## 42.2 Interactive questions

Every major chapter should contain questions such as:

**Question:**

A Pod is Running but is not receiving Service traffic. What is the most likely area to investigate first?

A. etcd quorum.

B. Service endpoints and readiness.

C. Docker image history.

D. Scheduler leader election.

<details> <summary>Show answer and explanation</summary>

**Answer: B.**

A Pod can be Running without being Ready.

Kubernetes Services normally use eligible endpoints, and readiness affects whether a Pod should receive traffic.

Inspect:

bash

```
kubectl get pods

kubectl get endpointslices

kubectl describe pod <pod-name>
```

</details>

Every chapter should have at least:

- Three foundation questions.
- Three intermediate questions.
- Two advanced questions.
- Two practical scenarios.

---

# PART X — REFERENCE MATERIAL

# 43. Kubernetes Command Reference

## Cluster

bash

```
kubectl cluster-info

kubectl get nodes

kubectl describe node <node>

kubectl version
```

## Pods

bash

```
kubectl get pods -A

kubectl describe pod <pod>

kubectl logs <pod>

kubectl logs <pod> --previous

kubectl exec -it <pod> -- sh
```

## Deployments

bash

```
kubectl get deployments

kubectl scale deployment <name> --replicas=3

kubectl rollout status deployment/<name>

kubectl rollout undo deployment/<name>

kubectl rollout history deployment/<name>
```

## Services

bash

```
kubectl get svc

kubectl describe svc <name>

kubectl get endpointslices
```

## Configuration

bash

```
kubectl get configmaps -A

kubectl get secrets -A
```

## Storage

bash

```
kubectl get pv

kubectl get pvc -A

kubectl get storageclass
```

## Security

bash

```
kubectl auth can-i get pods

kubectl get serviceaccounts -A

kubectl get roles,rolebindings -A
```

## Debugging

bash

```
kubectl get events -A

kubectl top nodes

kubectl top pods -A

kubectl describe pod <pod>
```

---

# 44. Kubernetes Terminology Reference

Maintain a searchable reference covering:

- Pod.
- ReplicaSet.
- Deployment.
- StatefulSet.
- DaemonSet.
- Job.
- CronJob.
- Service.
- Ingress.
- Gateway API.
- ConfigMap.
- Secret.
- PersistentVolume.
- PersistentVolumeClaim.
- StorageClass.
- CSI.
- CNI.
- CRI.
- OCI.
- CRD.
- Operator.
- RBAC.
- ServiceAccount.
- HPA.
- VPA.
- PDB.
- QoS.
- Taints.
- Tolerations.
- Affinity.
- Finalizers.
- OwnerReferences.
- ResourceVersion.
- Leases.
- Admission.
- Reconciliation.
- Informers.
- Watch.

---

# PART XI — FUTURE LEARNING

# 45. Helm

**DEFERRED — AFTER CORE KUBERNETES**

Helm is a package manager for Kubernetes applications.

Learn:

- Charts.
- Templates.
- Values.
- Releases.
- Repositories.
- Dependencies.
- Upgrades.
- Rollbacks.
- Hooks.
- Chart repositories.
- OCI-based chart distribution.

## Practical objectives

1. Convert existing Kubernetes manifests into a Helm chart.
2. Create environment-specific values.
3. Install a release.
4. Upgrade the release.
5. Roll back.
6. Publish a chart to an OCI-compatible registry.

Do not begin Helm before understanding Kubernetes resources and YAML.

---

# 46. Argo CD and GitOps

**DEFERRED — AFTER HELM**

Learn:

- GitOps.
- Declarative deployment.
- Argo CD architecture.
- Application resources.
- Sync.
- Automated sync.
- Drift detection.
- Self-healing.
- Multi-environment deployment.
- Application health.
- Rollbacks.
- Repository credentials.
- RBAC.

## Practical objectives

1. Store Kubernetes manifests in Git.
2. Connect Argo CD to the repository.
3. Create an Application.
4. Synchronise resources.
5. Introduce configuration drift.
6. Observe reconciliation.
7. Deploy through separate environments.

The goal is to understand how Kubernetes reconciliation and GitOps reconciliation work together.

---

# PART XII — DOCUMENTATION AND RESEARCH REFERENCES

# 47. Official Documentation

The following sources should remain the primary references.

## Kubernetes

- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- Kubernetes Architecture
- Kubernetes Components
- Kubernetes API
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Workloads](https://kubernetes.io/docs/concepts/workloads/)
- Services and Networking
- Storage
- Scheduling
- Resource Management
- Security
- Troubleshooting
- Kubernetes Version Skew Policy

## Docker and OCI

- Docker Architecture
- Docker Engine
- Docker BuildKit
- Docker Multi-stage Builds
- Docker Networking
- Docker Volumes
- Open Container Initiative

## Linux

- Linux Namespaces
- Linux cgroups
- OverlayFS
- Linux Capabilities
- Seccomp

## Local Kubernetes

- [Kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Kind Configuration](https://kind.sigs.k8s.io/docs/user/configuration/)
- Minikube
- K3s
- kubeadm

## Amazon EKS

- Amazon EKS
- EKS Best Practices
- [EKS Networking](https://docs.aws.amazon.com/eks/latest/best-practices/subnets.html)
- EKS IAM
- EKS Pod Identity
- IRSA
- Amazon VPC CNI
- Amazon ECR
- EBS CSI
- EFS CSI

## Floci

- Floci Official Website
- Floci Installation
- [Floci Configuration](https://floci.io/floci/configuration/environment-variables/)
- [Floci EKS Documentation](https://floci.io/floci/services/eks/)
- Floci ECR Documentation
- Floci IAM Documentation
- Floci STS Documentation

## Helm and Argo CD

- Helm Documentation
- Argo CD Documentation

---

# 48. Version and Compatibility Management

Kubernetes evolves continuously.

The handbook should not assume that every environment uses the same version.

At the time of this research, the upstream Kubernetes documentation exposes v1.38.

Floci documents K3s image mappings for supported Kubernetes versions, including dynamically resolved images for newer versions.

Maintain the following table:

|Component|Version policy|
|---|---|
|Kubernetes concepts|Current upstream documentation|
|Kind|Pin tested release|
|Kind node image|Pin Kubernetes version and digest|
|kubectl|Follow version-skew policy|
|Docker Engine|Record installed version|
|containerd|Record actual runtime version|
|Floci|Pin tested release|
|Floci K3s|Record actual image version|
|AWS CLI|Record installed version|
|Helm|Pin when introduced|
|Argo CD|Pin when introduced|

**Never assume that a feature available in upstream Kubernetes is automatically available in Floci's K3s implementation.**

---

# 49. Learning Completion Criteria

The handbook is complete only when the learner can demonstrate the following capabilities.

## Linux and Containers

- Explain Linux namespaces.
- Explain cgroups.
- Understand OverlayFS.
- Understand container networking.
- Explain Docker architecture.
- Explain OCI.
- Explain CRI.
- Explain containerd and runc.

## Kubernetes Core

- Explain cluster architecture.
- Explain API server request processing.
- Explain etcd.
- Explain reconciliation.
- Understand scheduling.
- Create and manage workloads.
- Implement Services.
- Troubleshoot DNS and networking.
- Implement persistent storage.
- Understand RBAC.
- Investigate workload failures.
- Perform basic cluster administration.

## Production Engineering

- Explain high availability.
- Understand failure domains.
- Configure workload resources.
- Implement health checks.
- Understand security boundaries.
- Investigate production incidents.
- Explain observability architecture.

## EKS

- Explain managed Kubernetes architecture.
- Understand EKS networking.
- Explain IAM authentication.
- Understand Kubernetes RBAC.
- Explain IRSA.
- Explain EKS Pod Identity.
- Understand ECR integration.
- Understand EBS and EFS.
- Troubleshoot load balancing.
- Understand node groups and Auto Mode.
- Explain multi-account integration.

## Floci

- Create a K3s-backed EKS cluster.
- Connect through AWS CLI.
- Use kubectl against the cluster.
- Build and push images to ECR.
- Deploy workloads.
- Understand registry mirroring.
- Implement supported workload identity scenarios.
- Integrate selected AWS services.
- Explain implementation limitations.

## Interview Readiness

The learner must be able to explain not only what a component does, but:

1. Why it exists.
2. How it works.
3. Which components participate.
4. What happens when it fails.
5. How to investigate the failure.
6. How it is used in production.

---

# 50. Final Learning Philosophy

The objective is not to memorise Kubernetes commands.

The objective is to understand the entire execution chain.

text

```
LINUX
  |
  v
KERNEL
  |
  v
NAMESPACES / CGROUPS
  |
  v
CONTAINERS
  |
  v
DOCKER / OCI
  |
  v
CONTAINERD / CRI
  |
  v
KUBERNETES
  |
  v
WORKLOADS
  |
  v
NETWORKING / STORAGE / SECURITY
  |
  v
PRODUCTION OPERATIONS
  |
  v
AMAZON EKS
  |
  v
AWS INTEGRATIONS
  |
  v
FLOCI LABORATORY
  |
  v
HELM
  |
  v
ARGO CD
```

**Final objective: Move from knowing Kubernetes commands to understanding, operating, troubleshooting and designing Kubernetes systems independently.**
