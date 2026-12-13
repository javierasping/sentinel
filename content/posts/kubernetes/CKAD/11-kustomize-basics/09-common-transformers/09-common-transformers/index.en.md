---
title: "Transformations with Kustomize"
date: 2026-11-19T00:00:00+01:00
description: "Change names, namespaces, labels, annotations, and images, and generate ConfigMaps and Secrets."
tags: [Kubernetes, CKAD, Kustomize, Transformations, Configuration]
weight: 30
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/10-image-transformer/10-image-transformer/
  - /posts/kubernetes/ckad/11-kustomize-basics/11-transformers-demo/11-transformers-demo/
draft: true
---

Kustomize can apply a shared change to several manifests included in a configuration. Instead of editing each Deployment and Service, we declare transformations in kustomization.yaml and inspect the rendered result.

![Kustomize applies labels, prefixes, a namespace, and annotations to imported resources.](../img/common-transformers.en.svg)

## Namespaces, names, and metadata

This example groups a Deployment and a Service. The label is added to the objects, Pod templates, and selectors to preserve the relationship between the Service and Pods:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs:
      team: platform
    includeSelectors: true
    includeTemplates: true
namePrefix: demo-
nameSuffix: -dev
namespace: development
commonAnnotations:
  managed-by: kustomize
~~~

labels replaces commonLabels, which is deprecated. The two behave differently. commonLabels propagated pairs to selectors, while labels does not include them in selectors by default. To preserve the previous behavior, set includeSelectors and includeTemplates explicitly, as above.

For an existing Deployment, changing its selector can be rejected because it is immutable. Render the result before applying and check whether the selector changes. If we only need to add metadata without changing selection, we can leave includeSelectors false and keep Pod template labels compatible with the existing selector.

namePrefix and nameSuffix adjust names and resource references Kustomize recognizes. namespace sets a namespace on the namespaced resources it processes, but does not create the Namespace object. commonAnnotations adds descriptive metadata. Annotations are not selectors.

## Images and configuration data

We can change an image reference without patching the whole Deployment:

~~~yaml
images:
  - name: nginx
    newName: registry.example.com/web
    newTag: "1.28"
~~~

Kustomize finds the source image and updates the image in matching containers. The container name does not change.

![The image transformer changes the registry and tag while keeping the container name.](../img/image-transformer.en.svg)

Configuration can also be generated from files. For example, this ConfigMap receives a suffix based on its content:

~~~yaml
configMapGenerator:
  - name: web-settings
    files:
      - app.conf
~~~

The hash changes when the data changes, and Kustomize updates recognized references to the generated ConfigMap. This change to the Pod template causes its controller to create new Pods.

secretGenerator works in a similar way for sensitive data. Turning a file into a Secret does not make the file safe. Avoid storing real passwords in the repository and restrict access to the source.

![Resources declared in subdirectories can be customized locally and receive shared transformations from the root.](../img/transformers-demo.en.svg)

## Review what will be applied

~~~bash
kubectl kustomize .
kubectl apply -k .
~~~

The first command only renders YAML. The second applies it to the cluster in the active context. Review names, namespaces, selectors, and images in the output. The [Kustomize documentation](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) covers labels, generators, and images.
