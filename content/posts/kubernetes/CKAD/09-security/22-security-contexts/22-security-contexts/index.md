---
title: "Security Contexts en Kubernetes"
description: "Reduce privilegios de Pods y contenedores mediante usuarios, capabilities y sistemas de archivos de solo lectura."
tags: [Kubernetes, CKAD, SecurityContext, Containers]
date: 2026-12-13T00:00:00+01:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/03-configuration/10-seguridad-docker/10-seguridad-docker/
  - /posts/kubernetes/ckad/03-configuration/11-security-contexts/11-security-contexts/
  - /posts/kubernetes/ckad/03-configuration/12-solucion-lab-security-contexts/12-solucion-lab-security-contexts/
draft: true
---

Un **Security Context** establece cómo se ejecuta un Pod o un contenedor. Define su usuario y grupo, las capabilities de Linux, el acceso al sistema de archivos y otras restricciones. Forma parte de la configuración de la aplicación y ayuda a limitar el impacto de una vulnerabilidad.

Este Pod ejecuta BusyBox sin privilegios de root. Su proceso solo escribe en el volumen temporal montado en /tmp:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-worker
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sh", "-c", "touch /tmp/ready && sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
~~~

runAsNonRoot pide que Kubernetes no ejecute el proceso como UID 0. runAsUser y runAsGroup definen la identidad numérica. La imagen debe poder arrancar con ese usuario. fsGroup puede facilitar el acceso a volúmenes, aunque su efecto depende del tipo de almacenamiento.

En este ejemplo no añadimos capabilities porque el proceso no las necesita. Si una aplicación requiere una función concreta del kernel, podemos añadir solo esa capability. privileged: true concede muchos más permisos, así que no debería ser una solución rápida a un error de permisos. allowPrivilegeEscalation: false limita ciertas vías para elevar privilegios. Con readOnlyRootFilesystem, monta volúmenes en las rutas donde la aplicación necesite escribir.

## Comprobar la identidad y los permisos

~~~bash
kubectl apply -f secure-worker.yaml
kubectl exec pod/secure-worker -- id
kubectl describe pod secure-worker
~~~

Si el contenedor termina con permission denied, revisa UID/GID, permisos de los volúmenes, capabilities y rutas temporales. Antes de quitar una restricción, comprueba qué operación necesita realmente el proceso. La [documentación de Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) describe el alcance de estos campos.
