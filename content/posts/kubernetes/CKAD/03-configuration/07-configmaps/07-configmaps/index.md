---
title: "ConfigMaps: configurando aplicaciones sin modificar sus imágenes"
description: "Separa la configuración de una aplicación de su imagen con ConfigMaps."
tags: [Kubernetes, CKAD, ConfigMaps]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/03-configuration/07-solucion-lab-configmaps/07-solucion-lab-configmaps/
draft: true
---

Una misma imagen puede necesitar un nivel de logs distinto en desarrollo y producción. Reconstruirla cada vez que cambia la configuración mezcla esos ajustes con el código. Un **ConfigMap** guarda datos de configuración que no son confidenciales y permite pasarlos al contenedor como variables de entorno o archivos.

## Crear una configuración y consumirla

Podemos generar un ConfigMap a partir de un literal y un archivo:

~~~bash
kubectl create configmap app-settings --from-literal=LOG_LEVEL=debug --from-file=app.conf
kubectl get configmap app-settings -o yaml
~~~

También podemos describir sus datos en un manifiesto:

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-settings
data:
  LOG_LEVEL: "info"
  app.conf: |
    server.port=8080
    feature.enabled=true
~~~

El Pod puede leer una clave como variable y montar el contenido en una ruta:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: example/app:1.0
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-settings
              key: LOG_LEVEL
      volumeMounts:
        - name: settings
          mountPath: /etc/app
          readOnly: true
  volumes:
    - name: settings
      configMap:
        name: app-settings
~~~

El archivo `app.conf` aparecerá en `/etc/app/app.conf`. La variable `LOG_LEVEL` se configura a partir de una clave concreta. Si la aplicación necesita importar varias claves válidas como variables de entorno, podemos usar `envFrom`:

~~~yaml
containers:
  - name: app
    envFrom:
      - configMapRef:
          name: app-settings
~~~

Para datos que son archivos, el montaje suele ser más apropiado.

## Qué ocurre al cambiarlo

Una variable de entorno se fija cuando arranca el proceso. Si actualizamos el ConfigMap, el proceso existente no recibe el cambio automáticamente. Necesitamos recrear sus Pods, por ejemplo modificando la plantilla de un Deployment.

Kubernetes va propagando los cambios a los archivos montados desde un ConfigMap, pero la aplicación debe volver a leerlos. Un montaje con subPath no refleja las actualizaciones. Si necesitamos que el Pod se reinicie cuando cambia la configuración, podemos incluir un hash o una anotación en la plantilla del Deployment.

~~~bash
kubectl describe configmap app-settings
kubectl exec pod/app -- printenv LOG_LEVEL
kubectl describe pod app
~~~

Los ConfigMaps no están diseñados para secretos. Las contraseñas, los tokens y las claves privadas deben ir en [Secrets](/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/). También tienen un límite de tamaño, así que no uses uno para distribuir archivos grandes. La [documentación oficial de ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) describe sus límites y formas de consumo.
