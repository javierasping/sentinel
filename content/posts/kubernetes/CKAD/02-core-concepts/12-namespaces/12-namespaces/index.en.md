---
title: "Namespaces in Kubernetes"
description: "How to group cluster resources into namespaces and change kubectl's context."
tags: [Kubernetes, CKAD, Namespaces]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/13-solucion-lab-namespaces/13-solucion-lab-namespaces/
draft: true
---

A **Namespace** is a logical division inside a cluster. It lets teams or environments use the same names without mixing their resources. It does not create another cluster and should not be treated as a security boundary on its own.

## List and create resources in a Namespace

Common initial namespaces include <code>default</code>, <code>kube-system</code>, <code>kube-public</code>, and <code>kube-node-lease</code>. Inspect them with:

~~~bash
kubectl get namespaces
kubectl get pods -n kube-system
kubectl get all -n default
~~~

<code>get all</code> does not literally mean every resource type. It shows a common set of workloads and Services. To inspect specific namespaced resources, name the resource type explicitly.

Create a namespace and a Pod:

~~~bash
kubectl create namespace testing
kubectl run web --image=nginx:1.27 -n testing
kubectl get pods -n testing
~~~

We can also set <code>metadata.namespace: testing</code> in a manifest. If we do not specify a namespace, Kubernetes uses the namespace associated with the current context, usually <code>default</code>.

To avoid repeating <code>-n</code>, we can set a preference on the context:

~~~bash
kubectl config set-context --current --namespace=testing
kubectl config view --minify
~~~

This affects later commands that use that context. Before applying or deleting resources, check the active context and namespace:

~~~bash
kubectl config current-context
kubectl get pods
~~~

## Scope and communication

Pods, Deployments, ConfigMaps, and Services are namespaced resources. Nodes and PersistentVolumes are examples of cluster-scoped resources. <code>kubectl api-resources</code> shows the scope of resource types.

Namespaces organize names and can be used by quotas and access policies, but resources in one namespace are not automatically isolated from network traffic or other users' permissions. Those boundaries require other mechanisms, such as RBAC and NetworkPolicies.

A Service has DNS inside the cluster. From another namespace, it can be addressed as <code>service.namespace</code> or by its full name, <code>service.namespace.svc.cluster.local</code>. That name does not replace network configuration. Traffic must also be allowed, and the Service must have endpoints.
