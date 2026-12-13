---
title: "Ingress en Kubernetes"
description: "Publica rutas HTTP y HTTPS hacia Services mediante un Ingress Controller."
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

Un recurso **Ingress** describe cómo enrutar tráfico HTTP o HTTPS por host y path. Para que las reglas tengan efecto, el clúster necesita un **Ingress Controller** que observe el recurso y configure un proxy. Crear un Ingress sin controlador no publica una aplicación.

## Enviar una ruta hacia un Service

El backend apunta a un Service, no directamente a un Pod. IngressClass indica qué controlador debe interpretar la regla:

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

El Service `shop` debe existir en el mismo namespace que el Ingress. `pathType` puede ser `Exact`, `Prefix` o `ImplementationSpecific`. `Prefix` compara segmentos de la ruta. Por ejemplo, `/catalog` también coincide con `/catalog/books`, pero no con `/catalogue`.

Podemos generar una base imperativamente con `kubectl create ingress shop --class=nginx --rule="shop.example.test/*=shop:80"` y completar después el manifiesto.

## TLS y reglas específicas del controlador

Para HTTPS, `tls` referencia un Secret de tipo `kubernetes.io/tls` en el mismo namespace, con el certificado y su clave. Por ejemplo, `kubectl create secret tls shop-tls --cert=./tls.crt --key=./tls.key` crea el Secret que usa el manifiesto. El controlador termina TLS y reenvía la petición según su configuración.

Las anotaciones son específicas de cada controlador y no forman parte del contrato general de Ingress. Por ejemplo, ingress-nginx admite `rewrite-target`. Este manifiesto conserva la parte capturada después de `/api` y la envía al Service:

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

Con esa expresión, `/api/orders` llega como `/orders` al backend. La sintaxis depende de ingress-nginx y otro controlador puede requerir una configuración distinta. Sus anotaciones de regex o rewrite también pueden afectar a otras rutas que comparten el mismo host. Revisa todas las reglas de ese host antes de aplicarlas.

Comprueba la regla, su clase y los destinos asociados:

~~~bash
kubectl get ingress
kubectl describe ingress shop
kubectl get ingressclass
kubectl get services,endpointslices
~~~

La API Ingress sigue disponible, aunque su desarrollo está congelado. Gateway API cubre necesidades de enrutamiento más avanzadas. Esto es independiente del controlador comunitario `kubernetes/ingress-nginx`, retirado en marzo de 2026 y sin nuevas correcciones de seguridad. Las anotaciones del ejemplo ayudan a entender configuraciones existentes. Comprueba qué controlador está soportado antes de elegir uno nuevo. Consulta el [aviso oficial sobre el retiro de Ingress NGINX](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/) y la [documentación de Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) sobre hosts, paths y TLS. Las [anotaciones de ingress-nginx](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/) y su [ejemplo de rewrite](https://kubernetes.github.io/ingress-nginx/examples/rewrite/) muestran el comportamiento específico de ese controlador.
