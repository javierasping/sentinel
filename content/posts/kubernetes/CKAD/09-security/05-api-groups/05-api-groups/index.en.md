---
title: "API Groups, Versions, and Deprecations"
description: "How to find Kubernetes API resources and adapt manifests to supported versions."
tags: [Kubernetes, CKAD, API, Versions]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/09-security/15-api-versions/15-api-versions/
  - /posts/kubernetes/ckad/09-security/16-api-deprecations/16-api-deprecations/
  - /posts/kubernetes/ckad/09-security/17-solucion-lab-api-versions-deprecations/17-solucion-lab-api-versions-deprecations/
draft: true
---

Every manifest specifies an apiVersion and kind. The API groups related resources. A Pod belongs to the core group and uses v1. A Deployment belongs to apps and commonly uses apps/v1. A Job belongs to batch and uses batch/v1.

## Discover resources and fields

~~~bash
kubectl api-resources
kubectl api-versions
kubectl explain deployment
kubectl explain deployment.spec.strategy --recursive
~~~

api-resources shows short names, groups, versions, and whether a resource is namespaced. api-versions lists versions served by the API server. kubectl explain queries the server's schema and can be more reliable than copying an old example.

Alpha versions indicate experimental functionality and may change or disappear. Beta offers more stability but can still evolve. For applications, stable versions such as v1 or apps/v1 are usually the right choice.

## Adapt to a removed version

An API can be deprecated and stop being served in a later version. When that happens, the API server rejects old manifests even if the conceptual object still exists. Check apiVersion and required fields against the cluster version before applying:

~~~bash
kubectl explain ingress
kubectl api-resources --api-group=networking.k8s.io
kubectl get deployment web -o yaml
~~~

Changing only the apiVersion string may not be enough if the new schema has changed too. Migrate fields, keep labels and selectors consistent, and inspect the resulting object. The API server's internal storage version is a cluster administration detail. For application work, use a stable served version.

The [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/deprecation-policy/) explains timelines by API stability level.
