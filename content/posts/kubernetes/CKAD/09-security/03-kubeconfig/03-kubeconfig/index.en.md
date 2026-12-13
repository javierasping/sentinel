---
title: "Authentication and KubeConfig"
description: "How kubectl selects a cluster, credentials, and context for API requests."
tags: [Kubernetes, CKAD, Authentication, KubeConfig]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/09-security/02-authentication/02-authentication/
  - /posts/kubernetes/ckad/09-security/04-solucion-lab-kubeconfig/04-solucion-lab-kubeconfig/
draft: true
---

Before a request can be authorized, the API server needs to know who sent it. Kubernetes can authenticate with client certificates, tokens, or identity providers configured by the platform. Details depend on the cluster, and developers usually receive prepared credentials.

kubectl stores access configuration in a **kubeconfig** file. It can contain three entries. The cluster entry holds the API address and trusted certificates. The user entry holds the credentials. A context combines a user, a cluster, and a preferred namespace. The file does not create Kubernetes users.

## Select a context

~~~bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context dev
kubectl config set-context --current --namespace=testing
kubectl config view --minify
~~~

The active file is commonly ~/.kube/config. KUBECONFIG can also point to multiple files. Before changing resources, confirm the context and namespace so you do not apply a manifest to the wrong cluster.

Authentication and authorization are separate steps. A kubeconfig that can connect to the API server does not necessarily have permission to create Pods. Authorization, commonly through [RBAC](/en/posts/kubernetes/ckad/09-security/07-rbac/07-rbac/), determines that.

## Protect access

A kubeconfig may contain reusable credentials. Do not share it in repositories, screenshots, or logs. Restrict local file permissions and use the identity mechanism specified by the cluster administrator. Avoid copying certificates and tokens between environments.

To check a task without revealing secrets, ask kubectl whether the current identity can perform an action:

~~~bash
kubectl auth can-i create deployments -n testing
kubectl auth can-i get secrets -n testing
~~~

If the answer is no, check the active user and context and request only the required permission. Do not try to fix an authentication issue by creating identities inside the cluster. Identity management depends on the configured provider.
