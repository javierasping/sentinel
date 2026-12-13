---
title: "PersistentVolumes y PersistentVolumeClaims"
description: "Cómo solicitar almacenamiento persistente y entender el vínculo entre una claim y un volumen."
tags: [Kubernetes, CKAD, PersistentVolumes, PersistentVolumeClaims]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/06-persistent-volume-claims/06-persistent-volume-claims/
  - /posts/kubernetes/ckad/08-state-persistence/07-solucion-lab-persistent-volumes-claims/07-solucion-lab-persistent-volumes-claims/
draft: true
---

Una aplicación puede necesitar conservar datos aunque un Pod se elimine o cambie de nodo. Kubernetes separa la petición de la aplicación del almacenamiento que ofrece el clúster:

- Un **PersistentVolume (PV)** representa capacidad de almacenamiento disponible y tiene alcance de clúster.
- Un **PersistentVolumeClaim (PVC)** pide capacidad y características dentro de un namespace.
- El Pod referencia el PVC y lo monta como volumen.

El PV puede crearse de forma estática antes de la petición o aprovisionarse dinámicamente cuando un PVC solicita una StorageClass. El PVC se enlaza con un PV compatible. El estado `Bound` indica que se ha encontrado esa relación.

## Solicitar y consumir capacidad

Este PVC pide 1 GiB de una StorageClass llamada `fast`:

~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast
  resources:
    requests:
      storage: 1Gi
~~~

El Pod usa la claim en vez de nombrar el disco directamente:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: example/app:1.0
      volumeMounts:
        - name: data
          mountPath: /var/lib/app
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
~~~

Al vincular, Kubernetes compara capacidad, modos de acceso, StorageClass y, si se declara, el selector del PVC. Si no hay PV compatible ni provisionamiento dinámico, la claim permanece `Pending`. Las [StorageClasses](/posts/kubernetes/ckad/08-state-persistence/08-storage-classes/08-storage-classes/) explican cómo funciona este último caso.

## Qué significan los modos de acceso

`ReadWriteOnce` permite montar el volumen para lectura y escritura desde un nodo. Puede haber varios Pods en ese mismo nodo. No significa por sí solo que un único proceso pueda escribir. `ReadOnlyMany` y `ReadWriteMany` permiten montajes desde varios nodos si el backend ofrece ese soporte. `ReadWriteOncePod` restringe el volumen a un solo Pod y requiere un driver CSI compatible. Es estable desde Kubernetes 1.29.

Los modos ayudan a encontrar un PV compatible, pero no son una política general de permisos de escritura una vez montado el volumen. Comprueba qué ofrece el proveedor de almacenamiento antes de elegir uno.

## Borrado y reclamación

Al borrar un PVC, la política `persistentVolumeReclaimPolicy` determina qué solicita Kubernetes para el almacenamiento. `Retain` conserva el PV y sus datos para una recuperación manual. El volumen suele quedar `Released` hasta que alguien lo revise. `Delete` solicita que el provisioner elimine el almacenamiento si lo admite. `Recycle` está obsoleto.

~~~bash
kubectl get pvc,pv
kubectl describe pvc app-data
kubectl get storageclass
~~~

No borres una claim para resolver un Pod `Pending` sin revisar primero la causa y la política del volumen, porque podrías perder datos. Un PV/PVC tampoco equivale a una copia de seguridad. La retención y la recuperación dependen del backend. La [documentación oficial de volúmenes persistentes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) detalla el vínculo y sus políticas.
