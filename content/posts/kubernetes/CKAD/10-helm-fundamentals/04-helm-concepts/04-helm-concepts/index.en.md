---
title: "Managing Applications with Helm"
date: 2026-11-18T00:00:00+01:00
description: "Find charts, configure an installation, and manage a release lifecycle."
tags: [Kubernetes, CKAD, Helm, Charts, Releases]
weight: 20
aliases:
  - /posts/kubernetes/ckad/10-helm-fundamentals/05-solucion-lab-helm-concepts/05-solucion-lab-helm-concepts/
draft: true
---

In the [Helm introduction](/en/posts/kubernetes/ckad/10-helm-fundamentals/01-helm-fundamentals/01-helm-fundamentals/), we saw that a chart groups templates and values, and each installation is a release. Now we will follow the usual workflow. We will find a chart, inspect it, install it, and review what changed.

## Find and inspect a chart

Helm can search Artifact Hub, traditional repositories we add to the client, or OCI registries. Artifact Hub is a catalogue for discovering packages. It is not necessarily the repository URL configured on the local client.

~~~bash
helm search hub nginx
helm repo add team https://charts.example.com
helm repo update
helm search repo nginx
helm repo list
~~~

The repository in this example is fictional. Replace the URL with a source you trust and check who maintains the chart. For an OCI registry, use a reference beginning with oci://. It is not added with helm repo add.

Before installing, inspect the package and its values. If it is already available locally:

~~~bash
helm show chart ./my-chart
helm show values ./my-chart
helm template web ./my-chart -f production-values.yaml
~~~

helm template only renders the manifests. It does not create a release or send resources to the cluster, so it is a useful way to review what the chosen values produce.

## Install and change a release

A release has a name and is installed in a namespace. The following command can create it or upgrade it if it already exists:

~~~bash
helm upgrade --install web ./my-chart --namespace shop --create-namespace -f production-values.yaml
helm status web -n shop
helm list -n shop
~~~

A file passed with -f or --values can change several values at once. --set overrides one key from the command line. If a value contains commas, spaces, or characters interpreted by the shell, quote it carefully. For configuration we want to keep and review, a values file is often clearer.

The chart defines which values it understands and how it uses them. A misspelled value may be ignored or fail to produce the expected change. Compare helm template output and check the chart documentation before changing more options.

## Review revisions and remove an installation

~~~bash
helm history web -n shop
helm get values web -n shop
helm get manifest web -n shop
helm rollback web 1 -n shop
helm uninstall web -n shop
~~~

helm get values shows the configuration supplied to the release. With --all it can also show computed values. helm get manifest helps inspect the resources Helm recorded. rollback restores an earlier configuration revision, but does not undo external changes or data migrations.

helm uninstall normally removes resources associated with the release. Some charts mark resources to keep, and persistent data has its own lifecycle. Check what will be deleted before removing an application. The [official Helm usage guide](https://helm.sh/docs/intro/using_helm/) documents repositories, releases, and their operations.
