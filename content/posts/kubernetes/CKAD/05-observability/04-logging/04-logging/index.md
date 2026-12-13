---
title: "Logs en Kubernetes"
description: "Cómo consultar los logs actuales y anteriores de los contenedores de un Pod."
tags: [Kubernetes, CKAD, Logs, kubectl]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/05-observability/05-solucion-lab-logging/05-solucion-lab-logging/
draft: true
---

Cuando un contenedor termina o la aplicación devuelve un error, los logs suelen ser la primera pista. Kubernetes captura la salida estándar y de error del proceso. Podemos consultarla con `kubectl logs` sin entrar al nodo.

~~~bash
kubectl logs pod/web
kubectl logs -f pod/web
kubectl logs pod/web --since=10m
~~~

Si el Pod contiene más de un contenedor, indica cuál:

~~~bash
kubectl logs pod/web -c app
kubectl logs pod/web -c sidecar --follow
~~~

En un Pod gestionado por un Deployment podemos usar el nombre del recurso o el selector, aunque el nombre del Pod cambia al reemplazarse:

~~~bash
kubectl logs deployment/api
kubectl logs -l app=api --all-containers=true --tail=100
~~~

Si el contenedor se reinició, `--previous` muestra los logs de la instancia anterior:

~~~bash
kubectl logs pod/web -c app --previous
kubectl describe pod web
~~~

Los logs de contenedor son temporales y pueden desaparecer cuando se elimina el Pod o rota el runtime. Una aplicación real suele necesitar una solución centralizada, algo que kubectl logs no ofrece. Antes de compartir los logs, revisa si contienen tokens, datos personales u otra información sensible.
