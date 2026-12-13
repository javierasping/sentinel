---
title: "Bases and Overlays in Kustomize"
date: 2026-11-21T00:00:00+01:00
description: "Reuse shared resources and customize each environment with overlays and components."
tags: [Kubernetes, CKAD, Kustomize, Overlays, Configuration]
weight: 20
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/07-managing-directories/07-managing-directories/
  - /posts/kubernetes/ckad/11-kustomize-basics/08-managing-directories-demo/08-managing-directories-demo/
  - /posts/kubernetes/ckad/11-kustomize-basics/17-components/17-components/
draft: true
---

A **base** groups resources and values shared by several deployments. An **overlay** starts from that base and declares the differences for one environment, such as replica count, an image, or an extra resource. This keeps one common definition and makes changes between development and production clear.

![One shared base feeds independent overlays. Each environment renders its own configuration.](../img/overlays.en.svg)

## Share resources and declare differences

A simple structure separates the base from its variants:

~~~text
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/kustomization.yaml
    └── production/kustomization.yaml
~~~

Each directory with a Kustomization can list other manifests or subdirectories that also contain a kustomization.yaml file. The base includes the shared resources:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
~~~

An overlay references the base through resources and applies only what varies:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        replicas: 3
~~~

The patch resource name must match the name used to select it. Kustomize transforms recognized references when applying prefixes or suffixes, but build and inspect each overlay to confirm the result.

![A component-based layout lets a root Kustomization compose API, cache, and database services.](../img/managing-directories.en.svg)

![A deployment variant can add resources of its own as well as modify those shared with the base.](../img/managing-directories-demo.en.svg)

Overlays can add a complete resource needed by only one variant, such as a monitoring Deployment in production. They can also be organized by function and combine several directories, as long as paths are relative to the file that declares them.

## Optional components

A **Component** groups a customization that can be reused by different overlays. For example, we can add an auxiliary container to several Deployments without repeating the patch. The BusyBox image in this fragment only keeps the container running to show the composition. Replace it with the image and process your application needs.

![A Component lets overlays enable a shared customization only where it is needed.](../img/components.en.svg)

~~~yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        template:
          spec:
            containers:
              - name: metrics
                image: busybox:1.36
                command: ["sh", "-c", "while true; do sleep 3600; done"]
~~~

The overlay includes the component by its relative path:

~~~yaml
components:
  - ../../components/metrics
~~~

Components can group resources, generators, transformations, or patches. Their exact configuration depends on what we want to enable. They use kind Component and apiVersion kustomize.config.k8s.io/v1alpha1, so check that the available Kustomize version supports them.

Build each variant before applying it:

~~~bash
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/production
kubectl apply -k k8s/overlays/dev
~~~

The last command changes the cluster selected by the current context. Inspect the rendered YAML and context before applying. The [Kustomize guide](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) covers composition, patches, and transformations.
