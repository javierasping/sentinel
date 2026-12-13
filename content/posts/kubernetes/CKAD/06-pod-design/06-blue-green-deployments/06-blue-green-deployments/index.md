---
title: "Estrategias Blue-Green y Canary"
description: "Cómo comparar versiones y cambiar gradualmente el tráfico con recursos nativos de Kubernetes."
tags: [Kubernetes, CKAD, Deployments, Blue-Green, Canary]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/06-pod-design/07-canary-deployments/07-canary-deployments/
  - /posts/kubernetes/ckad/06-pod-design/08-solucion-lab-deployment-strategies/08-solucion-lab-deployment-strategies/
draft: true
---

Blue-Green y Canary permiten introducir una versión nueva con más control que reemplazar todos los Pods de golpe. Kubernetes aporta Deployments y Services para construir estos flujos. Un Service por sí solo no permite asignar porcentajes ponderados de tráfico.

## Cambiar de Blue a Green

En Blue-Green mantenemos dos versiones listas y elegimos cuál recibe tráfico cambiando el selector de un Service. La versión activa se llama Blue. Preparamos Green en paralelo, verificamos la aplicación y luego cambiamos el Service:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shop
      track: blue
  template:
    metadata:
      labels:
        app: shop
        track: blue
    spec:
      containers:
        - name: app
          image: example/shop:1.0
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
    track: blue
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

Creamos otro Deployment con `track: green` y la nueva imagen. Mientras el Service seleccione `blue`, las peticiones siguen llegando a la versión anterior. Cuando Green está lista, cambiamos su selector a `track: green`. Para volver atrás, seleccionamos Blue otra vez.

Esta estrategia facilita el cambio de destino, pero hay que prever capacidad para mantener ambas versiones, sesiones persistentes, migraciones de datos y compatibilidad entre versiones.

## Introducir una Canary

Una Canary recibe una parte pequeña del tráfico mientras observamos la versión nueva. Podemos tener cuatro Pods estables y uno nuevo detrás del mismo Service:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-stable
spec:
  replicas: 4
  selector:
    matchLabels:
      app: shop
      track: stable
  template:
    metadata:
      labels:
        app: shop
        track: stable
    spec:
      containers:
        - name: app
          image: example/shop:1.0
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop
      track: canary
  template:
    metadata:
      labels:
        app: shop
        track: canary
    spec:
      containers:
        - name: app
          image: example/shop:1.1
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

Cada Deployment tiene un selector propio, así que no compiten por adoptar los Pods del otro. El Service selecciona ambos. Con cinco endpoints, la Canary puede recibir cerca de una quinta parte del tráfico. No es un porcentaje garantizado de peticiones porque el balanceo ocurre sobre conexiones y depende de los clientes, las sesiones y la red.

Observa errores y métricas antes de aumentar las réplicas Canary. Para repartir tráfico con un porcentaje explícito por ruta, request o peso, suele hacer falta un Ingress Controller o service mesh que ofrezca esa función.
