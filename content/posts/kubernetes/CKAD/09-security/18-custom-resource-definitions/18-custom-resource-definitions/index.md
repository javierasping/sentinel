---
title: "CRDs, Custom Controllers y Operators"
description: "Cómo ampliar la API de Kubernetes y dar comportamiento a recursos personalizados."
tags: [Kubernetes, CKAD, CRD, Operators]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/09-security/19-custom-controllers/19-custom-controllers/
  - /posts/kubernetes/ckad/09-security/20-operator-framework/20-operator-framework/
draft: true
---

Kubernetes permite ampliar su API con una **CustomResourceDefinition (CRD)**. La CRD registra un nuevo tipo de objeto que podemos crear con manifiestos, igual que un Deployment. Pero registrar el tipo no implementa por sí solo el comportamiento de la aplicación.

Esta definición crea un recurso Widget namespaced con una propiedad replicas:

~~~yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: widgets
    singular: widget
    kind: Widget
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                replicas:
                  type: integer
~~~

Una vez registrada, el API Server puede aceptar un Custom Resource:

~~~yaml
apiVersion: example.com/v1
kind: Widget
metadata:
  name: sample
spec:
  replicas: 2
~~~

## El controlador aporta el comportamiento

Un **controller** observa recursos y compara estado real con estado deseado. Si la CRD define la forma del objeto, el controller contiene la lógica que reacciona a él, por ejemplo crear recursos dependientes y actualizarlos cuando cambie la especificación.

Un **Operator** combina una API personalizada con un controller que codifica conocimiento operativo sobre una aplicación. Puede encargarse de instalarla, escalarla, actualizarla o recuperarla. No es un tipo de recurso distinto ni garantiza automáticamente una alta disponibilidad.

En un clúster sin controller, el objeto Widget puede guardarse pero nadie implementará la acción solicitada por replicas. Para inspeccionar extensiones existentes:

~~~bash
kubectl get crd
kubectl api-resources --api-group=example.com
kubectl get widgets
~~~

Como desarrolladores CKAD, nos interesa reconocer cómo descubrir y usar estos recursos. Diseñar un Operator completo corresponde a otro nivel de trabajo.
