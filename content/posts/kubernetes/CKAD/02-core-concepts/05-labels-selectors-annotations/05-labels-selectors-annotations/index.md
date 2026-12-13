---
title: "Labels, Selectors y Annotations"
description: "Cómo etiquetar recursos y conectar Pods con controladores y Services mediante selectores."
tags: [Kubernetes, CKAD, Labels, Selectors, Annotations]
date: 2026-12-13T00:00:00+01:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/06-pod-design/01-pod-design/01-pod-design/
  - /posts/kubernetes/ckad/06-pod-design/02-solucion-lab-labels-selectors/02-solucion-lab-labels-selectors/
draft: true
---

Kubernetes crea muchos objetos y sus nombres no bastan para agruparlos. Las **labels** son pares clave-valor que añadimos a los recursos para clasificarlos. Un **selector** busca recursos que cumplen ciertas condiciones. Un Service lo usa para encontrar sus Pods y un ReplicaSet para identificar los Pods que debe mantener.

## Etiquetar y filtrar

Podemos declarar etiquetas en <code>metadata</code>:

~~~yaml
metadata:
  labels:
    app: tienda
    tier: frontend
    environment: dev
~~~

Para consultarlas y filtrar por igualdad:

~~~bash
kubectl get pods --show-labels
kubectl get pods -l app=tienda
kubectl get pods -l 'environment!=prod'
kubectl get pods -l 'app=tienda,tier=frontend'
~~~

Las expresiones de conjunto permiten más opciones, por ejemplo <code>environment in (dev,staging)</code> o <code>tier notin (database)</code>. <code>Exists</code> comprueba que una clave esté presente y <code>DoesNotExist</code> que no aparezca. Si un selector no encuentra el Pod esperado, compara sus labels con las condiciones del selector. El nombre del recurso no interviene.

## Cómo se relacionan los controladores y los Services

Un ReplicaSet selecciona Pods y su plantilla también declara las labels que recibirán los Pods nuevos. Selector y plantilla deben coincidir. Si dos controladores adoptan accidentalmente los mismos Pods, pueden interferir. En un Deployment dejamos que el controlador gestione el ReplicaSet y evitamos cambiar sus selectores después de crearlo.

Un Service usa su selector para reunir Pods detrás de una dirección estable. Si no tiene endpoints, comprobar el selector y las labels suele ser un buen primer paso:

~~~bash
kubectl get pods -l app=tienda
kubectl get endpointslices
kubectl describe service tienda
~~~

## Labels y annotations no son lo mismo

Las **annotations** también guardan pares clave-valor, pero no se usan para seleccionar objetos. Sirven para asociar metadatos que herramientas o personas necesitan, como una descripción, un identificador externo o configuración específica de un controlador. No guardes contraseñas en labels ni annotations.

Las labels deberían ser pequeñas, estables y útiles para consultar. Antes de diseñar una etiqueta, piensa qué pregunta quieres responder, por ejemplo, qué Pods pertenecen a la aplicación o a qué entorno se despliegan. Así el criterio puede compartirse entre Deployments, Services y comandos de diagnóstico.
