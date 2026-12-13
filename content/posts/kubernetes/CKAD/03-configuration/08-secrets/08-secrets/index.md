---
title: "Secrets en Kubernetes"
description: "Cómo consumir credenciales y otros datos sensibles sin confundir codificación con cifrado."
tags: [Kubernetes, CKAD, Secrets, Seguridad]
date: 2026-10-28T00:00:00+02:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/03-configuration/08-solucion-lab-secrets/08-solucion-lab-secrets/
  - /posts/kubernetes/ckad/03-configuration/09-cifrado-secrets-en-reposo/09-cifrado-secrets-en-reposo/
draft: true
---

Un **Secret** permite separar credenciales y otros datos sensibles del manifiesto principal de la aplicación. Kubernetes puede exponerlo como variables de entorno o archivos. El recurso ayuda a organizar el acceso, pero por sí solo no garantiza que el dato esté cifrado ni que solo una persona autorizada pueda leerlo.

## Crear y usar un Secret

Podemos generarlo desde archivos:

~~~bash
kubectl create secret generic db-auth --from-file=./username --from-file=./password
kubectl describe secret db-auth
~~~

Guarda esos archivos con permisos locales adecuados y evita escribir valores reales en el historial del shell. Otra opción es un manifiesto con stringData. El texto de este ejemplo es un marcador, no una contraseña:

~~~yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-auth
type: Opaque
stringData:
  username: app
  password: REPLACE_WITH_A_SECRET
~~~

Un Pod puede leer una clave concreta como variable y montar el Secret como archivos:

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
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-auth
              key: username
      volumeMounts:
        - name: credentials
          mountPath: /run/credentials
          readOnly: true
  volumes:
    - name: credentials
      secret:
        secretName: db-auth
~~~

Las variables se fijan al inicio del proceso. Un volumen refleja las actualizaciones de forma eventual, salvo si se monta con subPath. La aplicación debe volver a leer el archivo. Si el Secret no existe o no contiene la clave solicitada, el Pod puede no arrancar correctamente.

## Registries y protección

Para autenticar una descarga de registry, crea un Secret de tipo `kubernetes.io/dockerconfigjson` en el mismo namespace y referencia su nombre desde `spec.imagePullSecrets` del Pod:

~~~yaml
spec:
  imagePullSecrets:
    - name: private-registry
~~~

No guardes el contenido del Secret en un repositorio público.

Los valores bajo data se representan en Base64, un formato de codificación, no de cifrado. stringData acepta texto y el API Server lo transforma para guardarlo bajo data. No supongas que etcd cifra Secrets automáticamente. El cifrado en reposo depende de la configuración del clúster, que debe gestionar la persona administradora.

Limita quién puede leer Secrets con RBAC, evita imprimirlos en logs y no los incluyas en imágenes. La [documentación oficial de Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) explica sus tipos, consumo y limitaciones.
