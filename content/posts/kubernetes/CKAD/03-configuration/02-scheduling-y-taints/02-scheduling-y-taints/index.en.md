---
title: "Scheduling in Kubernetes"
description: "How to steer Pods toward nodes with nodeSelector, affinity, taints, and tolerations."
tags: [Kubernetes, CKAD, Scheduling, Nodes]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/03-configuration/16-solucion-lab-taints-tolerations/16-solucion-lab-taints-tolerations/
  - /posts/kubernetes/ckad/03-configuration/17-node-selectors/17-node-selectors/
  - /posts/kubernetes/ckad/03-configuration/18-node-affinity/18-node-affinity/
  - /posts/kubernetes/ckad/03-configuration/19-solucion-lab-node-affinity/19-solucion-lab-node-affinity/
  - /posts/kubernetes/ckad/03-configuration/20-taints-tolerations-vs-node-affinity/20-taints-tolerations-vs-node-affinity/
draft: true
---

The **Scheduler** assigns a node to each Pod that does not have one yet. It checks available resources and constraints defined on the Pod and node. We can influence that decision with `nodeSelector` or **Node Affinity**. **Taints** and **tolerations** keep workloads away from certain nodes.

## Choosing nodes with labels

The most direct option is to label a node and request that label in the Pod:

~~~bash
kubectl label node worker-1 workload=compute
~~~

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker
spec:
  nodeSelector:
    workload: compute
  containers:
    - name: app
      image: example/worker:1.0
~~~

If no node has the requested label, the Pod remains `Pending`. The `kubectl label` command changes a Node object, so it should be run by someone authorized to manage that node.

Node Affinity expresses requirements with operators or preferences. This complete manifest requires the `workload` label to be `compute` or `general`, and prefers the `east` zone when more than one node is available:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values: [compute, general]
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 1
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: [east]
  containers:
    - name: app
      image: example/worker:1.0
~~~

`required` is mandatory when scheduling. `preferred` is only a preference. If we define both `nodeSelector` and Node Affinity on the same Pod, both conditions must be met. `IgnoredDuringExecution` means changing the label after the Pod is assigned does not evict it automatically.

## Repelling Pods with taints

A taint is added to the node, and a toleration on the Pod lets the Scheduler place it there despite that taint:

~~~bash
kubectl taint node worker-1 dedicated=payments:NoSchedule
~~~

~~~yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
~~~

A toleration does not select the node or guarantee the Pod will run there. It only prevents that taint from excluding it. That is why we combine it with affinity or a selector when we want to direct the Pod to a reserved node.

`NoSchedule` prevents new Pods that do not tolerate the taint from being scheduled, but does not evict Pods already there. `PreferNoSchedule` expresses a Scheduler preference. `NoExecute` also affects existing Pods. It can evict them unless they tolerate the taint. `tolerationSeconds` can limit how long they stay.

If the Pod remains pending, check its events, node labels, taints, and tolerations:

~~~bash
kubectl describe pod worker-affinity
kubectl get nodes --show-labels
kubectl describe node worker-1
~~~

Do not remove a taint from a shared node to “fix” scheduling without understanding why it was configured. The official [assigning Pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) and [taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) documentation explains these rules.
