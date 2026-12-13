---
title: "Scheduling en Kubernetes"
description: "Cómo orientar Pods a nodos con nodeSelector, affinity, taints y tolerations."
tags: [Kubernetes, CKAD, Scheduling, Nodes]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/03-configuration/16-solucion-lab-taints-tolerations/16-solucion-lab-taints-tolerations/
  - /posts/kubernetes/ckad/03-configuration/17-node-selectors/17-node-selectors/
  - /posts/kubernetes/ckad/03-configuration/18-node-affinity/18-node-affinity/
  - /posts/kubernetes/ckad/03-configuration/19-solucion-lab-node-affinity/19-solucion-lab-node-affinity/
  - /posts/kubernetes/ckad/03-configuration/20-taints-tolerations-vs-node-affinity/20-taints-tolerations-vs-node-affinity/
draft: true
---

El **Scheduler** asigna un nodo a cada Pod que todavía no tiene uno. Comprueba los recursos disponibles y las restricciones definidas en el Pod y el nodo. Podemos orientar esa decisión con `nodeSelector` o **Node Affinity**. Los **taints** y **tolerations** sirven para apartar workloads de ciertos nodos.

## Elegir nodos mediante labels

La opción más directa es etiquetar un nodo y pedir esa label en el Pod:

~~~bash
kubectl label node worker-1 workload=compute
~~~

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker
spec:
  nodeSelector:
    workload: compute
  containers:
    - name: app
      image: example/worker:1.0
~~~

Si ningún nodo tiene la label solicitada, el Pod permanece `Pending`. El comando `kubectl label` cambia el objeto Node, por lo que debe ejecutarlo alguien autorizado para administrar ese nodo.

Node Affinity expresa requisitos con operadores o preferencias. Este manifiesto completo exige que la label `workload` sea `compute` o `general`, y prefiere la zona `east` cuando existan varias opciones:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values: [compute, general]
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 1
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: [east]
  containers:
    - name: app
      image: example/worker:1.0
~~~

`required` es una condición obligatoria al programar. `preferred` es solo una preferencia. Si definimos `nodeSelector` y Node Affinity en el mismo Pod, ambas condiciones deben cumplirse. `IgnoredDuringExecution` indica que cambiar la label después de asignar el Pod no lo expulsa automáticamente.

## Apartar nodos con taints

Un taint se añade al nodo y una toleration en el Pod permite que el Scheduler lo coloque allí pese a ese taint:

~~~bash
kubectl taint node worker-1 dedicated=payments:NoSchedule
~~~

~~~yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
~~~

La toleration no selecciona el nodo ni garantiza que el Pod vaya a él. Solo evita que ese taint lo descarte. Por eso se combina con affinity o un selector cuando queremos orientar el Pod a un nodo reservado.

`NoSchedule` evita programar nuevos Pods que no toleren el taint, pero no expulsa los que ya están allí. `PreferNoSchedule` expresa una preferencia del Scheduler. `NoExecute` también afecta a los Pods existentes. Puede expulsarlos salvo que toleren el taint. Con `tolerationSeconds` podemos limitar cuánto tiempo permanecen.

Si el Pod queda pendiente, revisa sus eventos, las labels de los nodos, taints y tolerations:

~~~bash
kubectl describe pod worker-affinity
kubectl get nodes --show-labels
kubectl describe node worker-1
~~~

No elimines un taint de un nodo compartido para “arreglarlo” sin entender por qué está configurado. La [documentación oficial de asignación de Pods](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) y [taints y tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) describen estas reglas.
