---
title: "Gestión de recursos en Kubernetes"
description: "Qué expresan requests y limits, y cómo ResourceQuota y LimitRange controlan el consumo."
tags: [Kubernetes, CKAD, CPU, Memoria, ResourceQuota]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/03-configuration/14-solucion-lab-resource-requirements/14-solucion-lab-resource-requirements/
draft: true
---

El Scheduler necesita saber si un nodo tiene capacidad para colocar un Pod. Para eso mira las **requests** que declaran sus contenedores. Los **limits** marcan el máximo de CPU o memoria que puede usar cada contenedor.

~~~yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "1"
    memory: "256Mi"
~~~

Un core de CPU equivale a 1000m. La memoria se expresa normalmente en Mi o Gi. Una request sirve para evaluar la capacidad disponible al programar el Pod. No reserva una CPU física exclusiva. Si la aplicación supera su request y el nodo tiene recursos, puede utilizar más, hasta el límite configurado.

CPU y memoria se comportan de forma distinta al alcanzar el límite. Un límite de CPU aplica throttling. Reduce el tiempo de CPU disponible, pero no termina el contenedor. Al rebasar el límite de memoria, el kernel puede terminar un proceso. En Kubernetes suele aparecer como `OOMKilled`. Una request demasiado alta puede dejar el Pod en `Pending` si no hay ningún nodo con capacidad suficiente.

## Aplicar valores por defecto y límites al namespace

Un **LimitRange** puede proporcionar valores por defecto y establecer mínimos o máximos por contenedor. Así, una aplicación que omite un valor puede recibir uno al admitirse el Pod:

~~~yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: app-limits
  namespace: testing
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      default:
        cpu: "500m"
        memory: "256Mi"
      min:
        cpu: "50m"
        memory: "64Mi"
      max:
        cpu: "2"
        memory: "1Gi"
~~~

Un **ResourceQuota** limita el consumo agregado o la cantidad de objetos del namespace:

~~~yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-budget
  namespace: testing
spec:
  hard:
    requests.cpu: "2"
    requests.memory: "2Gi"
    limits.cpu: "4"
    limits.memory: "4Gi"
    pods: "10"
~~~

Al agotar una cuota, el API Server puede rechazar nuevos objetos aunque el YAML sea válido. Si la cuota controla requests o limits y el Pod no declara esos valores, un LimitRange puede proporcionar defaults. Sin ellos, la creación puede fallar.

Para diagnosticar, distingue un Pod que no cabe en ningún nodo de un contenedor que se queda sin memoria:

~~~bash
kubectl describe pod mi-app
kubectl describe resourcequota app-budget -n testing
kubectl top pods -n testing --containers
~~~

`kubectl top` depende de que Metrics Server esté instalado y disponible. `describe` y los eventos ayudan a encontrar el motivo de un `Pending`. El estado y la última terminación del contenedor ayudan a identificar `OOMKilled`. Ajusta requests y limits con datos de uso de la aplicación en lugar de copiar valores de otro entorno.

La [documentación oficial de gestión de recursos](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) detalla cómo se aplican.
