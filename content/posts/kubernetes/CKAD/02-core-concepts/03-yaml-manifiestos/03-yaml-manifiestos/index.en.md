---
title: "YAML and Kubernetes Manifests"
description: "How to read a manifest and describe Kubernetes resources declaratively."
tags: [Kubernetes, CKAD, YAML, Manifests]
date: 2026-12-13T00:00:00+01:00
weight: 30
draft: true
---

A manifest is a file describing the state we want for a resource. Kubernetes receives it through the API and tries to bring actual state closer to that description. YAML is the most common format. It organizes data with maps and lists.

## Reading a manifest

A map associates each key with a value. A list has items introduced with `-`. Indentation expresses the relationship between them, so use spaces rather than tabs.

This Pod shows the basic structure:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
```

`apiVersion` tells us which API version understands the object. `kind` identifies the resource type. `metadata` identifies the object and can hold labels. `spec` contains desired state, and its fields depend on the resource.

Pay close attention to indentation. `containers` is a list inside `spec`, and `ports` is a list inside the container. One extra space can change the structure or make the YAML invalid.

## Declaring and applying

The declarative approach stores configuration in files and submits them with `kubectl apply`:

```bash
kubectl apply -f pod.yaml
kubectl get pod web
kubectl describe pod web
```

`apply` creates a resource if it does not exist or updates fields managed from the manifest. Use `kubectl explain` to inspect supported fields before writing. To compare the file with the cluster, run `kubectl diff -f pod.yaml`.

An imperative command can generate a starting point while we learn, instead of making us type the whole structure:

```bash
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml
```

The output is a template, not a guarantee that it contains everything our application needs. Review the YAML before saving and applying it.

## Common mistakes to check

Check indentation, API version, resource kind, duplicate names, and values that look numeric but should be text, such as some image tags. In a Deployment, for example, the selector labels and Pod template labels must match. Do not assume `kubectl apply` will fix a structure that expresses the wrong intent.

In the [Pods](/en/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) article, we will use this structure to describe a complete resource.
