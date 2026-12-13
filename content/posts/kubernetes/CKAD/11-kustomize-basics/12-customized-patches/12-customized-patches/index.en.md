---
title: "Patches in Kustomize"
date: 2026-11-21T00:00:00+01:00
description: "Select resources and change specific fields with JSON or Strategic Merge patches."
tags: [Kubernetes, CKAD, Kustomize, Patches, Configuration]
weight: 40
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/13-patch-types/13-patch-types/
  - /posts/kubernetes/ckad/11-kustomize-basics/14-patching-dictionaries/14-patching-dictionaries/
  - /posts/kubernetes/ckad/11-kustomize-basics/15-patching-lists/15-patching-lists/
draft: true
---

A common transformation affects several resources in a configuration. A **patch** changes specific fields on selected objects, for example scaling production replicas or adding an environment variable to a container.

![A patch selects resources and changes specific fields with JSON Patch or Strategic Merge.](../img/customized-patches.en.svg)

## Select a resource and field

Start with a Deployment that we want to scale in an overlay:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
~~~

The Kustomization can select that object and replace replicas:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
~~~

This patch uses JSON Patch, standardized by [RFC 6902](https://datatracker.ietf.org/doc/html/rfc6902). add inserts a value, remove deletes it, and replace changes an existing one. Paths use JSON Pointer. For example, /spec/replicas identifies replicas under spec. Lists use numeric positions. /- appends an item, so index-based patches can become fragile when item order changes.

![JSON Patch operations use paths and values. A path can point to an object key or list position.](../img/patch-types.en.svg)

## Strategic Merge for manifest fragments

We can also save the change as a resource fragment:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
~~~

Then reference the file:

~~~yaml
patches:
  - path: replicas.yaml
~~~

Strategic Merge combines the specified fields with the matching resource. For lists where the Kubernetes schema defines a merge key, such as containers identified by name, a patch can update or add an item without replacing the whole list. Not every list uses the same strategy, so inspect the rendered YAML.

![A Strategic Merge fragment updates a labels map without changing the Deployment selector.](../img/patching-dictionaries.en.svg)

![JSON Patch can point to an item position. Strategic Merge can identify containers by name when the schema allows it.](../img/patching-lists.en.svg)

Kustomize supports these forms through the patches field, with inline content or files. Some versions still recognize the older patchesStrategicMerge and patchesJson6902 fields, but those fields are deprecated. Use patches in new configurations. The [Kustomize type reference](https://github.com/kubernetes-sigs/kustomize/blob/master/api/types/kustomization.go) documents the migration.

## Render before applying

~~~bash
kubectl kustomize overlays/production
kubectl apply -k overlays/production
~~~

Compare the rendered object with the original. Confirm that the target matches and no selector or important list has been replaced by mistake. Rendering does not change the cluster. Applying the manifests changes the cluster selected by the current context.
