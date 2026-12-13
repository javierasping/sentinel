---
title: "Admission Controllers in Kubernetes"
description: "What happens to a request after authentication and before it is stored in the cluster."
tags: [Kubernetes, CKAD, Admission Controllers, Security]
date: 2026-10-28T00:00:00+02:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/09-security/12-solucion-lab-admission-controllers/12-solucion-lab-admission-controllers/
  - /posts/kubernetes/ckad/09-security/13-validating-and-mutating-admission-controllers/13-validating-and-mutating-admission-controllers/
  - /posts/kubernetes/ckad/09-security/14-solucion-lab-validating-mutating-admission-controllers/14-solucion-lab-validating-mutating-admission-controllers/
draft: true
---

When a request reaches the API server, Kubernetes authenticates the identity and checks its authorization. It then enters the **admission** phase. Admission controllers can modify or reject the object before it is stored.

Some built-in controllers apply cluster rules, such as limiting resources or validating policies. **Mutating** controllers can fill in or change fields. **Validating** controllers accept or reject an object according to defined rules. Webhooks let a cluster call an external mutation or validation service.

## What this means for an application

A manifest that is valid YAML can be rejected by an admission policy, for example because a required field is missing or a privileged container was requested. A mutating controller may also add defaults, so the stored object can contain fields we did not write.

We can detect a rejection without creating the resource by using server-side dry-run when the resource supports it:

~~~bash
kubectl apply --dry-run=server -f deployment.yaml
kubectl describe pod app
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

The server may still run mutators and validators that support dry-run. If a webhook is down or too slow, its failurePolicy determines whether the request is rejected or allowed to continue. The cluster administrator has to balance availability and security when choosing that policy.

For application developers, the key is to read the API error and adjust the manifest to current policies. Do not try to enable API server plugins from a Pod. Control-plane configuration is outside the CKAD application development workflow.

The [official Admission Control documentation](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/) describes plugins and phases.
