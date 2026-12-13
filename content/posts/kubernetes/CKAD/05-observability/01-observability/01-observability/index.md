---
title: "Probes: cómo sabe Kubernetes si nuestra aplicación funciona"
description: "Cómo readiness, liveness y startup probes comunican el estado de una aplicación."
tags: [Kubernetes, CKAD, Probes, Health Checks]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/05-observability/02-liveness-probes/02-liveness-probes/
  - /posts/kubernetes/ckad/05-observability/03-solucion-lab-readiness-liveness/03-solucion-lab-readiness-liveness-probes/
draft: true
---

Que un proceso siga ejecutándose no significa que la aplicación pueda atender peticiones. Kubernetes tampoco puede deducirlo mirando el contenedor. Cada **probe** ayuda a Kubernetes a decidir si debe dejar de enviar tráfico, reiniciar el contenedor o esperar a que la aplicación arranque.

## Tres comprobaciones, tres propósitos

- **Readiness** indica si el contenedor puede atender peticiones. Si falla, Kubernetes lo retira temporalmente de los endpoints listos de sus Services, pero no lo reinicia por esa razón.
- **Liveness** comprueba si el proceso está bloqueado y debe reiniciarse. No la uses para comprobar una dependencia remota como una base de datos: un fallo compartido podría provocar reinicios en cadena.
- **Startup** da tiempo a una aplicación lenta para inicializarse. Mientras no tenga éxito, Kubernetes espera antes de ejecutar readiness y liveness.

En un Deployment, cada probe se configura dentro del contenedor que se quiere comprobar:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: app
          image: example/app:1.0
          ports:
            - name: http
              containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
~~~

El ejemplo supone que la aplicación implementa esos endpoints. El tiempo asignado al arranque se aproxima a periodSeconds por failureThreshold. Con estos valores, Kubernetes espera hasta unos 150 segundos antes de considerar que ha fallado. Ajusta timeoutSeconds, successThreshold, initialDelaySeconds y failureThreshold según el comportamiento real de la aplicación.

## Métodos y diagnóstico

Una probe puede usar httpGet, tcpSocket, exec o grpc si la aplicación implementa el protocolo de salud. Una comprobación HTTP considera satisfactorias las respuestas entre 200 y 399. Una probe TCP solo confirma que se puede abrir la conexión. No demuestra que la aplicación procese bien una petición.

Si el Deployment tiene un Service que selecciona sus Pods, también podemos revisar sus EndpointSlices:

~~~bash
kubectl describe pod -l app=web
kubectl get pods -l app=web
kubectl get endpointslices -l kubernetes.io/service-name=web
~~~

Una readiness fallida suele retirar tráfico. Una liveness fallida reinicia el contenedor. Si la aplicación tarda mucho en arrancar, una startup probe expresa mejor esa condición que un initialDelaySeconds enorme. La [documentación oficial de probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) detalla sus parámetros y resultados.
