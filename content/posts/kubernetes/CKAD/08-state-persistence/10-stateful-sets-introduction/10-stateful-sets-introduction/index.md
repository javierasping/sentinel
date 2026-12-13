---
title: "StatefulSets en Kubernetes"
description: "Gestiona aplicaciones con identidad estable, almacenamiento individual y orden de Pods."
tags: [Kubernetes, CKAD, StatefulSets, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/09-why-stateful-sets/09-why-stateful-sets/
  - /posts/kubernetes/ckad/08-state-persistence/11-headless-services/11-headless-services/
  - /posts/kubernetes/ckad/08-state-persistence/12-storage-in-stateful-sets/12-storage-in-stateful-sets/
draft: true
---

Algunas aplicaciones distribuidas distinguen sus miembros por nombre y necesitan conservar almacenamiento propio para cada uno. Un **StatefulSet** mantiene una identidad estable por réplica y puede crear una claim de almacenamiento para cada Pod. Para una aplicación sin esa necesidad suele bastar un [Deployment](/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/).

El StatefulSet se asocia a un Service headless. Este Service no asigna una IP virtual compartida. DNS puede publicar cada Pod con un nombre estable:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - name: db
      port: 5432
      targetPort: db
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
spec:
  serviceName: database
  replicas: 2
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
        - name: db
          image: example/database:1.0
          ports:
            - name: db
              containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/database
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 1Gi
~~~

El controlador asigna nombres como `database-0` y `database-1`. El nombre DNS de un Pod sigue el patrón `pod.service.namespace.svc.cluster.local`. Por ejemplo, si está en el namespace `testing`, su nombre podría ser `database-0.database.testing.svc.cluster.local`. Cada claim se crea a partir de `volumeClaimTemplates`, como `data-database-0`. Para aprovisionar ese almacenamiento hace falta una StorageClass compatible o un PersistentVolume disponible. Puedes revisar [PV y PVC](/posts/kubernetes/ckad/08-state-persistence/05-persistent-volumes/05-persistent-volumes/) para saber más sobre las claims. El Service debe seleccionar los Pods del StatefulSet. Si la aplicación necesita descubrir una réplica antes de que esté lista, revisa `publishNotReadyAddresses`. Antes de activarlo, ten en cuenta qué tráfico podría recibir un Pod que aún no está preparado.

Por defecto, el StatefulSet crea y elimina réplicas en orden y espera a que cada Pod esté listo antes de avanzar. `podManagementPolicy: Parallel` permite operaciones de escala paralelas. `updateStrategy` controla cómo se actualiza la plantilla. Este comportamiento ordenado ayuda a las aplicaciones que necesitan inicializar miembros en secuencia, pero no reemplaza sus mecanismos propios de replicación de datos.

Las PVC creadas se conservan por defecto al borrar o reducir el StatefulSet, salvo que se configure otra política de retención. Esto ayuda a evitar pérdidas accidentales. No crea copias de seguridad ni recupera una base de datos. Revisa Pods, claims y eventos cuando una réplica no llegue a estar lista:

~~~bash
kubectl get statefulsets,pods,pvc
kubectl describe statefulset database
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

La [documentación oficial de StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) detalla identidades, orden y almacenamiento.
