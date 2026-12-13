---
title: "Volumes in Kubernetes"
description: "How to provide storage to containers and distinguish ephemeral from persistent data."
tags: [Kubernetes, CKAD, Volumes, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/01-introduction-to-docker-storage/01-introduction-to-docker-storage/
  - /posts/kubernetes/ckad/08-state-persistence/02-storage-in-docker/02-storage-in-docker/
draft: true
---

A container's writable filesystem belongs to that instance. When the container is replaced, its changes may be lost. A volume adds storage to the Pod and mounts it at the path each container needs.

## Sharing temporary data

`emptyDir` creates a new directory when the Pod is assigned to a node. Containers in the same Pod can mount it:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: scratch-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo ready > /work/status.txt; sleep 3600"]
      volumeMounts:
        - name: work
          mountPath: /work
  volumes:
    - name: work
      emptyDir:
        sizeLimit: 256Mi
~~~

`volumes` declares the Pod's volume and `volumeMounts` specifies where the container sees it. We can inspect the file without accessing the node:

~~~bash
kubectl apply -f scratch-demo.yaml
kubectl exec pod/scratch-demo -- cat /work/status.txt
~~~

The content survives a container restart while the Pod remains on the same node, but disappears when the Pod is deleted. `sizeLimit` sets a size limit. It does not guarantee that physical space is available.

## Mounting a node directory

`hostPath` connects a specific node path to the Pod:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-path-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo node-local > /data/example.txt; sleep 3600"]
      volumeMounts:
        - name: node-data
          mountPath: /data
  volumes:
    - name: node-data
      hostPath:
        path: /var/lib/example
        type: DirectoryOrCreate
~~~

The files belong to the node, not the Pod. If the Pod moves to another node, it may find a different directory. `hostPath` also exposes part of the node filesystem to the container. Use it only when needed, and limit the path and permissions.

To retain data when a Pod is replaced, use a [PersistentVolumeClaim](/en/posts/kubernetes/ckad/08-state-persistence/05-persistent-volumes/05-persistent-volumes/).

The [official volume documentation](https://kubernetes.io/docs/concepts/storage/volumes/) lists available volume types and their lifecycle.
