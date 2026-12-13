---
title: "StatefulSets in Kubernetes"
description: "Manage applications with stable identity, per-Pod storage, and ordered Pods."
tags: [Kubernetes, CKAD, StatefulSets, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/09-why-stateful-sets/09-why-stateful-sets/
  - /posts/kubernetes/ckad/08-state-persistence/11-headless-services/11-headless-services/
  - /posts/kubernetes/ckad/08-state-persistence/12-storage-in-stateful-sets/12-storage-in-stateful-sets/
draft: true
---

Some distributed applications distinguish their members by name and need each one to keep its own storage. A **StatefulSet** maintains a stable identity for each replica and can create a storage claim for every Pod. For an application without that requirement, a [Deployment](/en/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/) is usually enough.

The StatefulSet is associated with a headless Service. This Service does not assign a shared virtual IP. DNS can publish the individual Pods using stable names:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - name: db
      port: 5432
      targetPort: db
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
spec:
  serviceName: database
  replicas: 2
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
        - name: db
          image: example/database:1.0
          ports:
            - name: db
              containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/database
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 1Gi
~~~

The controller assigns names such as `database-0` and `database-1`. A Pod's DNS name follows the pattern `pod.service.namespace.svc.cluster.local`. For example, a Pod in the `testing` namespace could be `database-0.database.testing.svc.cluster.local`. Each claim is created from `volumeClaimTemplates`, such as `data-database-0`. A compatible StorageClass or available PersistentVolume is needed to provision the storage. See [PV and PVC](/en/posts/kubernetes/ckad/08-state-persistence/05-persistent-volumes/05-persistent-volumes/) for more about claims. The Service must select the StatefulSet Pods. If the application needs to discover a replica before it is ready, consider `publishNotReadyAddresses`. Before enabling it, consider what traffic an unready Pod could receive.

By default, the StatefulSet creates and deletes replicas in order and waits for each Pod to become ready before proceeding. `podManagementPolicy: Parallel` allows parallel scaling operations. `updateStrategy` controls how the template is updated. This ordered behavior helps applications that initialize members in sequence, but it does not replace their own data replication mechanisms.

PVCs are retained by default when the StatefulSet is deleted or scaled down, unless another retention policy is configured. This helps avoid accidental data loss. It does not create backups or recover a database. Check Pods, claims, and events when a replica does not become ready:

~~~bash
kubectl get statefulsets,pods,pvc
kubectl describe statefulset database
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

The [official StatefulSet documentation](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) covers identity, ordering, and storage.
