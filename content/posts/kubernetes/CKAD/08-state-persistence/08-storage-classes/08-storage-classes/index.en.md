---
title: "StorageClasses in Kubernetes"
description: "Request static or dynamic storage and understand how a provisioner is selected."
tags: [Kubernetes, CKAD, StorageClasses, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/03-volume-driver-plugins/03-volume-driver-plugins/
draft: true
---

A **StorageClass** describes how to provision a type of storage. Without one, someone can create a PV statically and a matching claim binds to it. With dynamic provisioning, a PVC requesting the class can trigger a provisioner to create a volume.

~~~yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: csi.example.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: fast-ssd
reclaimPolicy: Delete
allowVolumeExpansion: true
~~~

The provisioner and parameters depend on the cluster driver. The names in this example are illustrative, so do not copy a StorageClass to another cluster without confirming that the provisioner exists.

## When the volume is created

With Immediate, the volume is provisioned when the claim is created. WaitForFirstConsumer waits for a consuming Pod so it can consider its node and topology constraints, avoiding a binding to storage in an incompatible zone.

A PVC can request a class by name. If storageClassName is omitted, Kubernetes may assign the cluster's default class. storageClassName: "" means no class should be requested. Inspect the PVC YAML if it stays Pending.

~~~bash
kubectl get storageclass
kubectl describe storageclass fast
kubectl get pvc,pv
~~~

StorageClasses can also set a reclaimPolicy and allow expansion when supported by the provisioner. Changing a class does not by itself migrate data in existing volumes. The class decides how storage is created. The PVC remains the application's request.
