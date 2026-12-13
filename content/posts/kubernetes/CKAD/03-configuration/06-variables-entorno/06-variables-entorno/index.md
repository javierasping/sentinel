---
title: "Variables de entorno en Kubernetes"
description: "Configura procesos mediante env, envFrom, referencias a otros recursos y Downward API."
tags: [Kubernetes, CKAD, Configuración, Variables de entorno]
date: 2026-10-28T00:00:00+02:00
weight: 30
draft: true
---

Una aplicación suele recibir parte de su configuración mediante variables de entorno. Kubernetes permite declararlas en el contenedor, leerlas desde un ConfigMap o Secret y exponer algunos datos del propio Pod mediante Downward API.

## Valores directos y compartidos

Para un valor sencillo usamos <code>env</code>:

~~~yaml
env:
  - name: LOG_LEVEL
    value: "info"
~~~

Si varias claves vienen de un ConfigMap, <code>envFrom</code> las importa como variables:

~~~yaml
envFrom:
  - configMapRef:
      name: app-settings
~~~

También podemos elegir una clave concreta, o leerla de un Secret:

~~~yaml
env:
  - name: FEATURE_MODE
    valueFrom:
      configMapKeyRef:
        name: app-settings
        key: mode
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: database
        key: password
~~~

Así podemos cambiar valores entre entornos sin reconstruir la imagen. No pongas contraseñas en <code>value</code> ni en ConfigMaps. Los [ConfigMaps](/posts/kubernetes/ckad/03-configuration/07-configmaps/07-configmaps/) y [Secrets](/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/) desarrollan esas opciones.

## Downward API

La Downward API pasa metadatos o algunos recursos asignados al contenedor sin que la aplicación tenga que consultar el API Server:

~~~yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
~~~

No es una credencial de acceso a Kubernetes. Solo expone los campos permitidos en el Pod spec.

## Cambios y comprobación

Las variables se fijan al arrancar el proceso del contenedor. Cambiar un ConfigMap usado como fuente de variables no actualiza automáticamente un proceso que ya está en marcha. Normalmente hay que recrear los Pods, por ejemplo actualizando la plantilla de un Deployment.

~~~bash
kubectl exec deploy/web -- printenv LOG_LEVEL
kubectl describe pod -l app=web
~~~

Evita volcar secretos en terminales compartidas o logs. Para configuración que deba cambiar sin reiniciar, valora montar un ConfigMap como archivos y comprobar cómo la aplicación detecta esos cambios.
