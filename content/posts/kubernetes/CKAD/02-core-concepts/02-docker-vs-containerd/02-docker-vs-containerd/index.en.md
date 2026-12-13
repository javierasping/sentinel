---
title: "Docker, containerd, and Container Runtimes"
description: "The roles of images, runtimes, and the CRI and OCI interfaces in Kubernetes."
tags: [Kubernetes, CKAD, Docker, containerd, CRI, OCI]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/03-aclaracion-docker-deprecation/03-aclaracion-docker-deprecation/
draft: true
---

When getting started with Kubernetes, it is easy to think Docker is what runs containers in the cluster. To clear that up, it helps to distinguish the tool used to build an image, the image format, and the runtime that executes containers on a node.

## Images and runtimes

An image packages a filesystem and the metadata needed to start a process. A container is an instance of that image running. Docker can build and test images. On cluster nodes, Kubernetes needs a runtime that lets kubelet manage containers.

The **Container Runtime Interface (CRI)** is how kubelet communicates with a runtime. **OCI** defines open image and runtime formats. `containerd` and CRI-O can operate as CRI runtimes. Docker Engine does not implement CRI directly, although an external adapter such as `cri-dockerd` can let it work as a runtime.

## What changed with dockershim

Kubernetes used to include `dockershim`, an adapter between kubelet and Docker Engine. Kubernetes deprecated it in version 1.20 and removed it in 1.24. This changed how runtimes integrate with nodes, but it did not remove Docker or make Docker-built images incompatible. Those images commonly follow OCI formats that compatible runtimes can execute.

An image that only exists in Docker's local store is not automatically available on every cluster node either. A common workflow is to publish it to a registry and reference that address from the Pod:

~~~bash
docker build -t registry.example.com/team/web:1.0 .
docker run --rm -p 8080:80 registry.example.com/team/web:1.0
docker push registry.example.com/team/web:1.0
~~~

The registry above is fictional. Local clusters have ways to load images directly into their nodes, but the workflow depends on the tool.

## Choosing a tool

| Task | Common tool |
| --- | --- |
| Build and test images | `docker build`, `docker run` |
| Create and inspect Kubernetes resources | `kubectl` |
| Query a runtime that exposes CRI | `crictl` |
| Use Docker-like commands with containerd | `nerdctl` |
| Debug containerd at a low level | `ctr` |

For normal application work, `kubectl` is usually enough to inspect Pods. If an image cannot be pulled, check its reference, registry access, and events:

~~~bash
kubectl describe pod my-app
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

`ImagePullBackOff` means the pull is failing and Kubernetes is retrying. The actual cause might be a missing tag, incorrect credentials, or a connectivity issue.

Docker remains useful for building images. Kubernetes needs a runtime connected through CRI. Removing `dockershim` changed that integration, but it did not affect the image format or Docker's use in development.

## Sources

- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Container Runtime Interface](https://kubernetes.io/docs/concepts/architecture/cri/)
- [Dockershim removal FAQ](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)
- [Open Container Initiative](https://opencontainers.org/)
