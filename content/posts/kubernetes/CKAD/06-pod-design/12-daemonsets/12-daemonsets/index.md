---
title: "DaemonSets en Kubernetes"
description: "Mantén un Pod en cada nodo elegible para agentes y servicios asociados al nodo."
tags: [Kubernetes, CKAD, DaemonSets, Workloads]
date: 2026-12-13T00:00:00+01:00
weight: 50
draft: true
---

Un **DaemonSet** asegura que exista un Pod en cada nodo que cumpla sus reglas de selección. Si se añade un nodo elegible, el controlador crea allí un Pod. Si un nodo deja de cumplir las condiciones, elimina el Pod asociado. No declaramos un número fijo de réplicas como en un Deployment.

Un caso habitual es un agente que debe ejecutarse en cada nodo, como un recolector de logs o un componente de red. No suele ser la opción adecuada para una API que escala según el tráfico.

~~~yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      nodeSelector:
        workload: general
      containers:
        - name: agent
          image: example/node-agent:1.0
~~~

El selector y las labels de la plantilla deben coincidir. nodeSelector limita qué nodos son elegibles. También puede utilizarse node affinity. El DaemonSet crea Pods en los nodos que satisfacen ambas condiciones y las restricciones restantes. No asumas que se ejecutará en todos los nodos. Algunos taints pueden impedirlo.

## Actualización y diagnóstico

El controlador actualiza los Pods según updateStrategy. De forma predeterminada utiliza una actualización gradual. Comprueba qué nodos tienen un Pod y consulta los eventos si falta alguno:

~~~bash
kubectl get daemonset node-agent
kubectl get pods -l app=node-agent -o wide
kubectl describe daemonset node-agent
~~~

Usa DaemonSets cuando la unidad de trabajo está ligada a cada nodo. Para una cantidad controlada de réplicas de una aplicación, el recurso habitual sigue siendo un Deployment.
