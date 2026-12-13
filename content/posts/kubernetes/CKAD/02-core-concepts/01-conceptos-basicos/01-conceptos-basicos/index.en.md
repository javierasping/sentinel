---
title: "Kubernetes Architecture"
description: "How nodes are organized and which components work together to maintain a Kubernetes cluster."
tags: [Kubernetes, CKAD, Architecture]
date: 2026-10-28T00:00:00+02:00
weight: 10
draft: true
---

When we submit a manifest, Kubernetes does not run it directly on a node. A request first reaches the API, and several components work together to turn the declared state into running resources. Understanding that flow helps us diagnose issues without memorizing a list of processes.

## The cluster and its nodes

A cluster is the set of machines that run Kubernetes. Each registered machine is a **node**. At a high level, the control plane coordinates the cluster, while worker nodes run application Pods.

The control plane does not have to be a single machine. In a managed service, some of its components may be hidden from the person deploying applications. For CKAD work, we need to understand each component's responsibility, not install or operate it.

## What each component does

The **API server** is the cluster's entry point. `kubectl` sends requests to it, and the server validates and stores accepted objects. **etcd** is a key-value database that stores the cluster's persistent state. Applications normally do not interact with it directly.

The **scheduler** looks for a suitable node for Pods that have not been assigned one yet. It considers available resources and constraints such as `nodeSelector`, affinity, and taints. It chooses the location, but does not start the container itself.

**Controllers** compare actual state with desired state and act when the two differ. The Controller Manager runs several controllers, including the one that maintains a Deployment's replicas. This reconciliation explains why Kubernetes recreates a deleted Pod when it belongs to a controller.

On each node, **kubelet** watches the Pods assigned to it and asks the runtime to prepare their containers. A runtime such as `containerd` handles container execution. You can read more in [Docker, containerd, and container runtimes](/en/posts/kubernetes/ckad/02-core-concepts/02-docker-vs-containerd/02-docker-vs-containerd/).

## Following a request

When we run:

```bash
kubectl apply -f deployment.yaml
```

`kubectl` sends the object to the API server. After validation, Kubernetes stores the desired state. The Deployment controller creates a ReplicaSet. The ReplicaSet requests Pods, and the scheduler assigns them to nodes. kubelet then asks the runtime to run the containers.

The process does not end when the command returns. Controllers keep watching the state and correcting differences. A successful `kubectl apply` confirms that the request was accepted, but the application may not be ready yet. We can inspect the Deployment and its Pods:

```bash
kubectl get deployments,pods
kubectl describe deployment my-app
kubectl get events --sort-by=.metadata.creationTimestamp
```

For a `Pending` Pod, check events and scheduling constraints. If a container keeps restarting, inspect its state and logs. We will work through those cases in [Pods](/en/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) and [troubleshooting](/en/posts/kubernetes/ckad/05-observability/06-monitoring-and-debugging-applications/06-monitoring-and-debugging-applications/).

## The main idea

The API server receives and validates requests, and etcd stores the state. Controllers reconcile it, the scheduler assigns Pods to nodes, and kubelet asks the runtime to start them. This separation lets Kubernetes keep applications running without us continuously issuing commands.

## Sources

- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
