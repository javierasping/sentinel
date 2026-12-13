---
title: "Ingress in Kubernetes"
description: "Publish HTTP and HTTPS routes to Services through an Ingress Controller."
tags: [Kubernetes, CKAD, Ingress, Networking]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/07-services-networking/05-ingress-api-updates/05-ingress-api-updates/
  - /posts/kubernetes/ckad/07-services-networking/06-solucion-lab-ingress-networking-1/06-solucion-lab-ingress-networking-1/
  - /posts/kubernetes/ckad/07-services-networking/07-solucion-lab-ingress-networking-2/07-solucion-lab-ingress-networking-2/
  - /posts/kubernetes/ckad/07-services-networking/08-faq-rewrite-target/08-faq-rewrite-target/
draft: true
---

An **Ingress** resource describes how to route HTTP or HTTPS traffic by host and path. For its rules to take effect, the cluster needs an **Ingress Controller** to watch the resource and configure a proxy. Creating an Ingress without a controller does not publish an application.

## Routing a path to a Service

The backend points to a Service, not directly to a Pod. IngressClass tells the controller which rules to interpret:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - shop.example.test
      secretName: shop-tls
  rules:
    - host: shop.example.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: shop
                port:
                  number: 80
~~~

The `shop` Service must exist in the same namespace as the Ingress. `pathType` can be `Exact`, `Prefix`, or `ImplementationSpecific`. `Prefix` matches path segments. For example, `/catalog` also matches `/catalog/books`, but not `/catalogue`.

We can generate a starting point imperatively with `kubectl create ingress shop --class=nginx --rule="shop.example.test/*=shop:80"` and then complete the manifest.

## TLS and controller-specific rules

For HTTPS, `tls` references a `kubernetes.io/tls` Secret in the same namespace, containing the certificate and its private key. For example, `kubectl create secret tls shop-tls --cert=./tls.crt --key=./tls.key` creates the Secret used by the manifest. The controller terminates TLS and forwards the request according to its configuration.

Annotations are specific to each controller and are not part of the general Ingress contract. For example, ingress-nginx supports `rewrite-target`. This manifest keeps the part captured after `/api` and sends it to the Service:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-api
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - host: api.shop.example.test
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: shop
                port:
                  number: 80
~~~

With that expression, `/api/orders` reaches the backend as `/orders`. The syntax depends on ingress-nginx, and another controller may need different configuration. Its regex or rewrite annotations can also affect other paths that share the same host. Review every rule on that host before applying them.

Check the rule, its class, and the associated destinations:

~~~bash
kubectl get ingress
kubectl describe ingress shop
kubectl get ingressclass
kubectl get services,endpointslices
~~~

The Ingress API is still available, although its development is frozen. Gateway API addresses more advanced routing needs. This is separate from the community `kubernetes/ingress-nginx` controller, which retired in March 2026 and no longer receives security fixes. The annotations here help explain existing configurations. Check which controller is supported before choosing a new one. See the [official Ingress NGINX retirement notice](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/) and [Ingress documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/) for hosts, paths, and TLS. The [ingress-nginx annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/) and its [rewrite example](https://kubernetes.github.io/ingress-nginx/examples/rewrite/) show controller-specific behavior.
