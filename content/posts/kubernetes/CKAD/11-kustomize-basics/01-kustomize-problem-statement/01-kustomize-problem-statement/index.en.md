---
title: "Introduction to Kustomize"
date: 2026-11-18T00:00:00+01:00
description: "Customize YAML manifests for different environments with Kustomize without turning them into templates."
tags: [Kubernetes, CKAD, Kustomize, Configuration]
weight: 10
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/02-kustomize-vs-helm/02-kustomize-vs-helm/
  - /posts/kubernetes/ckad/11-kustomize-basics/03-installation-setup/03-installation-setup/
  - /posts/kubernetes/ckad/11-kustomize-basics/04-kustomization-file/04-kustomization-file/
  - /posts/kubernetes/ckad/11-kustomize-basics/05-kustomize-output/05-kustomize-output/
  - /posts/kubernetes/ckad/11-kustomize-basics/06-api-version-kind/06-api-version-kind/
draft: true
---

When an application has several configurations, copying all its manifests for development, testing, and production means repeating every common change. **Kustomize** starts with ordinary YAML resources and applies declarative customizations from a kustomization.yaml file.

![Helm renders templates with values. Kustomize combines manifests with customizations, and both produce Kubernetes resources.](../img/kustomize-vs-helm.en.svg)

## The file that brings the configuration together

Start with a Deployment and a Service that belong to the same application:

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

The Service uses the same labels to find the Deployment Pods:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
~~~

In the same directory, we can declare which resources make up the configuration:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
~~~

The kustomization.yaml file is not a Deployment or another resource sent to the API Server. It tells Kustomize which files to compose and which changes to apply. A Kubernetes manifest, by contrast, declares the apiVersion and kind of an application object.

![The kustomization.yaml file composes Kubernetes resources and applies changes to the rendered output.](../img/kustomization-file.en.svg)

kubectl kustomize ./ renders the directory and prints the resulting manifests. kubectl apply -k ./ sends those resources to the cluster selected by the current context. Rendering does not apply changes. Before using apply -k, inspect the YAML and confirm the context.

![Rendering with Kustomize and applying manifests are separate steps.](../img/kustomize-output.en.svg)

## Choosing a tool and preparing the environment

Kustomize does not add template expressions to base manifests. Helm uses templates and values, and also manages releases. Kustomize is useful when we want to keep declarative YAML and express differences with overlays. The tools can be used together. Choose based on how the application is distributed and maintained.

![Kustomize can use a standalone CLI or the version bundled with kubectl. Rendering does not require cluster access.](../img/kustomize-installation.en.svg)

Install the standalone Kustomize CLI by following the [official guide](https://kubectl.docs.kubernetes.io/installation/kustomize/). kubectl bundles a Kustomize version, which may differ from the separately installed executable. kubectl version and kustomize version can identify the available tools.

Ordinary manifests use apiVersion and kind. Kustomize configuration has its own version and uses kind Kustomization:

![The Kustomization header describes the build process and does not become a Kubernetes resource.](../img/kustomize-api-version-kind.en.svg)

When several environments share the same resources, we can extract them into a base and describe the differences with overlays. [Bases and Overlays](/en/posts/kubernetes/ckad/11-kustomize-basics/16-overlays/16-overlays/) explains how to organize them.
