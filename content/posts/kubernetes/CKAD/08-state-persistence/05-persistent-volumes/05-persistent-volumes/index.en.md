---
title: "PersistentVolumes and PersistentVolumeClaims"
description: "How to request persistent storage and understand the binding between a claim and a volume."
tags: [Kubernetes, CKAD, PersistentVolumes, PersistentVolumeClaims]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/06-persistent-volume-claims/06-persistent-volume-claims/
  - /posts/kubernetes/ckad/08-state-persistence/07-solucion-lab-persistent-volumes-claims/07-solucion-lab-persistent-volumes-claims/
draft: true
---

An application may need to keep data when a Pod is deleted or moved to another node. Kubernetes separates the application's request from the storage offered by the cluster:

- A **PersistentVolume (PV)** represents available storage capacity and is cluster-scoped.
- A **PersistentVolumeClaim (PVC)** requests capacity and characteristics within a namespace.
- A Pod references the claim and mounts it as a volume.

A PV can be created statically before a request or provisioned dynamically when a PVC asks for a StorageClass. The PVC binds to a compatible PV. The `Bound` status indicates that Kubernetes found this relationship.

## Requesting and consuming storage

This PVC requests 1 GiB from a StorageClass named `fast`:

~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast
  resources:
    requests:
      storage: 1Gi
~~~

The Pod uses the claim rather than naming a disk directly:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: example/app:1.0
      volumeMounts:
        - name: data
          mountPath: /var/lib/app
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
~~~

When binding, Kubernetes compares capacity, access modes, StorageClass, and the PVC selector if one is set. If there is no compatible PV or dynamic provisioning, the claim remains `Pending`. [StorageClasses](/en/posts/kubernetes/ckad/08-state-persistence/08-storage-classes/08-storage-classes/) explains how dynamic provisioning works.

## What access modes mean

`ReadWriteOnce` allows mounting the volume for reading and writing from one node. Multiple Pods on that same node may use it. By itself, it does not mean only one process can write. `ReadOnlyMany` and `ReadWriteMany` allow mounts from multiple nodes if the backend supports them. `ReadWriteOncePod` restricts the volume to a single Pod and requires a compatible CSI driver. It has been stable since Kubernetes 1.29.

The modes help find a compatible PV, but they are not a general write-permission policy after the volume is mounted. Check what the storage provider supports before choosing one.

## Deletion and reclamation

When a PVC is deleted, `persistentVolumeReclaimPolicy` determines what Kubernetes requests for the storage. `Retain` keeps the PV and its data for manual recovery. The volume usually becomes `Released` until someone reviews it. `Delete` asks the provisioner to delete the storage if supported. `Recycle` is deprecated.

~~~bash
kubectl get pvc,pv
kubectl describe pvc app-data
kubectl get storageclass
~~~

Do not delete a claim to fix a `Pending` Pod before checking the cause and volume policy, because data could be lost. A PV/PVC is not a backup. Retention and recovery depend on the backend. The [official persistent volume documentation](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) explains binding and its policies.
