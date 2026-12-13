---
title: "StorageClasses en Kubernetes"
description: "Solicita almacenamiento estático o dinámico y entiende cómo se elige un provisioner."
tags: [Kubernetes, CKAD, StorageClasses, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/03-volume-driver-plugins/03-volume-driver-plugins/
draft: true
---

Una **StorageClass** describe cómo aprovisionar un tipo de almacenamiento. Sin ella, alguien puede crear un PV de forma estática y una claim compatible lo enlaza. Con aprovisionamiento dinámico, un PVC que solicita la clase puede provocar que el provisioner cree un volumen.

~~~yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: csi.example.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: fast-ssd
reclaimPolicy: Delete
allowVolumeExpansion: true
~~~

El provisioner y los parámetros dependen del driver del clúster. Los nombres del ejemplo son ilustrativos, así que no copies una StorageClass a otro clúster sin confirmar que ese provisioner existe.

## Cuándo se crea el volumen

Con Immediate, el volumen se aprovisiona al crear la claim. WaitForFirstConsumer espera a que exista un Pod consumidor para tener en cuenta su nodo y restricciones de topología, lo que evita enlazar almacenamiento en una zona incompatible.

Un PVC puede solicitar la clase por nombre. Si no especifica storageClassName, Kubernetes puede asignar la clase predeterminada del clúster. storageClassName: "" indica que no se solicite ninguna clase. Revisa el YAML del PVC si queda Pending.

~~~bash
kubectl get storageclass
kubectl describe storageclass fast
kubectl get pvc,pv
~~~

Las StorageClasses también pueden definir una reclaimPolicy y permitir la expansión si el provisioner lo soporta. Cambiar una clase no migra por sí solo los datos de volúmenes existentes. La clase decide cómo se crea el almacenamiento. El PVC sigue siendo la solicitud que usa la aplicación.
