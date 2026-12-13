---
title: "Helm Introduction: Charts, Values, and Releases"
date: 2026-11-18T00:00:00+01:00
description: "What problem Helm solves and how charts, values, and releases fit together."
tags: [Kubernetes, CKAD, Helm]
weight: 10
aliases:
  - /posts/kubernetes/ckad/10-helm-fundamentals/02-install-helm/02-install-helm/
  - /posts/kubernetes/ckad/10-helm-fundamentals/03-solucion-lab-instalacion-helm/03-solucion-lab-instalacion-helm/
draft: true
---

A Kubernetes application often consists of several resources that need to work together. Keeping their manifests separate is fine for a small application. When we want to distribute it, install multiple instances, or configure different environments, we need a way to group and reuse that configuration. **Helm** does this with charts and releases.

![A chart combines templates and values to produce Kubernetes resources. Helm lets us install and manage each release.](/kubernetes/ckad/10-helm-fundamentals/01-helm-fundamentals/img/helm-chart-release.en.svg)

## What a chart contains

A **chart** is the package that describes a Kubernetes application. It can contain metadata, default values, templates, and other files:

~~~text
my-chart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
~~~

Chart.yaml identifies the package. values.yaml defines customizable defaults. Templates, under templates/, generate Kubernetes manifests from those values. For example, a template can use a value to choose an image or replica count. Each chart decides which keys it exposes and how they are used. There is no universal values.yaml.

Before installing someone else's chart, read its README and inspect the available values. It is also useful to render the manifests and understand which resources the chart creates. Helm provides helm template to generate that output without applying it to a cluster:

~~~bash
helm show values ./my-chart
helm template web ./my-chart -f production-values.yaml
~~~

The output of helm template is YAML. Reviewing it helps us catch configuration issues before sending anything to the Kubernetes API.

## An installation is called a release

When we install a chart, Helm creates a **release** with a name and configuration. We can use the same chart for two separate installations:

~~~bash
helm install web-dev ./my-chart -f dev-values.yaml
helm install web-prod ./my-chart -f production-values.yaml
helm list
~~~

Each release has its own values and revisions. Helm coordinates its resources, while Kubernetes still runs the Pods and controllers. If an application migrates a database or changes persistent data, Helm cannot undo those external effects by itself.

Helm CLI must be installed on the workstation. This does not install a cluster. The [official installation guide](https://helm.sh/docs/intro/install/) and helm version command show which client is available.
