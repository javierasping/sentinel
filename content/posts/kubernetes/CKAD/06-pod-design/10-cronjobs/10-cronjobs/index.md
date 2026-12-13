---
title: "CronJobs en Kubernetes"
description: "Programa Jobs recurrentes y decide cómo tratar las ejecuciones solapadas."
tags: [Kubernetes, CKAD, CronJobs, Jobs]
date: 2026-10-28T00:00:00+02:00
weight: 40
draft: true
---

Un **CronJob** crea Jobs siguiendo una programación. La especificación contiene el calendario y una plantilla de Job. El Job define la plantilla del Pod.

~~~yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "30 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: report
              image: busybox:1.36
              command: ["sh", "-c", "echo report"]
~~~

La expresión solicita una ejecución diaria a las 02:30 UTC. `timeZone` permite indicar una zona horaria y está disponible de forma estable desde Kubernetes 1.27. Si se omite, el controlador usa su zona horaria local. Conviene declararla para evitar sorpresas al cambiar el entorno.

## Evitar solapamientos y revisar ejecuciones

Con `concurrencyPolicy` podemos elegir `Allow` para permitir que los Jobs se solapen, `Forbid` para omitir una ejecución mientras la anterior siga activa o `Replace` para reemplazar la ejecución activa. `suspend: true` pausa nuevas ejecuciones, pero no detiene los Jobs que ya existen.

La programación es aproximada. No uses un CronJob si necesitas que una tarea se ejecute exactamente una vez o en un instante preciso. Una ejecución puede retrasarse, omitirse o repetirse, así que la tarea debe ser idempotente. Elige la política según las consecuencias que tendría solapar ejecuciones.

~~~bash
kubectl get cronjob,jobs
kubectl describe cronjob nightly-report
kubectl get pods --sort-by=.metadata.creationTimestamp
~~~

`successfulJobsHistoryLimit` y `failedJobsHistoryLimit` determinan cuántos Jobs terminados se conservan para consultarlos. Revisa también los fallos del Job y sus Pods. Antes de borrar un CronJob y sus Jobs dependientes, confirma qué registros necesitas conservar.

La [documentación oficial de CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) describe el calendario y las políticas de concurrencia.
