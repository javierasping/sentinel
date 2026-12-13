---
title: "Container Images"
description: "How to build an image, publish it to a registry, and control how Kubernetes pulls it."
tags: [Kubernetes, CKAD, Docker, Images]
date: 2026-10-28T00:00:00+02:00
weight: 10
draft: true
---

An image packages an application and what it needs to start. Kubernetes does not build it. A Pod specifies which reference to pull, and a runtime starts the container. That is why we need to distinguish the registry, image name, tag, and access credentials.

## Build and publish an image

A Dockerfile describes the build instructions:

~~~dockerfile
FROM nginx:1.27
COPY site/ /usr/share/nginx/html/
~~~

With a Docker-compatible tool, we can build a local tag:

~~~bash
docker build -t registry.example.com/web:1.0 .
docker run --rm -p 8080:80 registry.example.com/web:1.0
docker push registry.example.com/web:1.0
~~~

The final dot is the build context. The registry in this example is fictional. Replace it with one you can access. For a node to pull the image, we publish it to a source the cluster can reach. The [Kubernetes image documentation](https://kubernetes.io/docs/concepts/containers/images/) explains image references and credentials.

## Tags, digests, and pull policies

A tag such as 1.0 can point to a different image later. A digest identifies image content and prevents a moving tag from silently changing the deployed artifact. For a reproducible version, use tags you control or pin the digest.

If imagePullPolicy is not set, Kubernetes determines it when the object is created. An image tagged latest, or with no tag, normally gets Always. Another tag gets IfNotPresent. Kubernetes does not recalculate that default if the image reference changes later. Always checks the registry when starting, although local layers can still be reused. IfNotPresent uses a local image when available, while Never does not attempt a pull.

A private registry requires credentials. Create a docker-registry Secret in the same namespace and reference it in the Pod:

~~~yaml
spec:
  imagePullSecrets:
    - name: registry-login
  containers:
    - name: web
      image: registry.example.com/web:1.0
~~~

Do not put passwords in a Dockerfile or public manifest. The [Secrets article](/en/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/) explains how to create and protect this data.

If ImagePullBackOff appears, check the image name, tag or digest, credentials, connectivity, and events:

~~~bash
kubectl describe pod web
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

A pull policy cannot fix incorrect credentials or a reference that does not exist.
