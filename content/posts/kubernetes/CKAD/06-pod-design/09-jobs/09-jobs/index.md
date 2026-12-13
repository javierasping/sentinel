---
title: "Jobs en Kubernetes"
description: "Ejecuta tareas finitas y controla sus repeticiones, paralelismo y reintentos."
tags: [Kubernetes, CKAD, Jobs]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/06-pod-design/11-solucion-lab-jobs-cronjobs/11-solucion-lab-jobs-cronjobs/
draft: true
---

Un proceso que genera un informe o procesa un lote termina cuando acaba su trabajo. Un **Job** crea Pods para completar esa tarea y mantiene el estado de cuántas ejecuciones han terminado correctamente. Si lo que necesitamos es mantener una aplicación en marcha, usamos un [Deployment](/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/).

~~~yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report
spec:
  completions: 3
  parallelism: 2
  backoffLimit: 4
  activeDeadlineSeconds: 300
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo report-ready"]
~~~

`completions` indica cuántas ejecuciones correctas buscamos. `parallelism` limita cuántos Pods pueden correr a la vez. Con tres completions y parallelism dos, el Job intenta completar el trabajo en lotes de hasta dos Pods. En la plantilla del Pod, `restartPolicy` debe ser `Never` o `OnFailure`.

Si una ejecución falla, `backoffLimit` acota los reintentos. `activeDeadlineSeconds` fija el tiempo máximo del Job completo y tiene prioridad sobre backoffLimit. Aunque solo queramos una ejecución, diseña la tarea para tolerar reintentos. Un fallo puede hacer que el mismo trabajo se inicie más de una vez.

## Consultar el resultado y limpiar

~~~bash
kubectl apply -f job.yaml
kubectl get jobs,pods
kubectl describe job report
kubectl logs job/report
~~~

El Job y sus Pods terminados se conservan para inspeccionar su estado y logs. El campo `ttlSecondsAfterFinished` de este ejemplo solicita que Kubernetes borre el Job terminado y sus Pods después de una hora. También podemos borrar el Job a mano con `kubectl delete job report`. Comprueba los logs antes de limpiar si necesitas diagnosticar una ejecución.

Para revisar reintentos y mensajes del controlador, utiliza `kubectl describe job report` y los eventos de los Pods. Una tarea que produce efectos externos, como enviar un pago o insertar filas, debería comprobar si ya se completó antes de intentarlo otra vez.

La [documentación oficial de Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) recoge sus reintentos, límites y limpieza.
