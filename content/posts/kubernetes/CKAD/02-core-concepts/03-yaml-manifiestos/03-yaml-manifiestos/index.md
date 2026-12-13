---
title: "YAML y manifiestos de Kubernetes"
description: "Cómo leer la estructura de un manifiesto y describir recursos de Kubernetes de forma declarativa."
tags: [Kubernetes, CKAD, YAML, Manifiestos]
date: 2026-12-13T00:00:00+01:00
weight: 30
draft: true
---

Un manifiesto es un archivo que describe el estado que queremos para un recurso. Kubernetes lo recibe a través de su API e intenta acercar el estado real a esa descripción. El formato más habitual es YAML. Organiza los datos mediante mapas y listas.

## Leer un manifiesto

En un mapa, cada clave se asocia a un valor. En una lista, cada elemento comienza con `-`. La indentación indica la relación entre ellos y debe usar espacios, no tabuladores.

Este Pod muestra la estructura básica:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
```

`apiVersion` indica qué versión de la API entiende el objeto y `kind` qué tipo de recurso queremos crear. `metadata` identifica el objeto y permite añadir labels. `spec` contiene el estado deseado. Sus campos dependen del recurso.

Los manifiestos se leen de arriba abajo y hay que prestar atención a la indentación. `containers` es una lista dentro de `spec` y `ports` es una lista dentro del contenedor. Un espacio de más puede cambiar la estructura o hacer que YAML no se pueda analizar.

## Declarar y aplicar

El enfoque declarativo guarda la configuración en archivos y la envía con `kubectl apply`:

```bash
kubectl apply -f pod.yaml
kubectl get pod web
kubectl describe pod web
```

`apply` crea el recurso si no existe o actualiza los campos gestionados a partir del manifiesto. Podemos usar `kubectl explain` para comprobar los campos admitidos antes de escribir. Para ver las diferencias con el clúster, ejecutamos `kubectl diff -f pod.yaml`.

Durante el aprendizaje, un comando imperativo puede generar un punto de partida sin que tengamos que escribir toda la estructura:

```bash
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml
```

La salida es una plantilla, no una garantía de que incluya todo lo que nuestra aplicación necesita. Revisamos el YAML antes de guardarlo y aplicarlo.

## Errores que merece la pena buscar

Comprueba la indentación, el nombre de la API, el tipo de recurso, los nombres duplicados y los valores que parecen números pero deberían ser texto, como algunos tags. En un Deployment, por ejemplo, labels del selector y de la plantilla deben coincidir. No se puede asumir que `kubectl apply` corrija una estructura que expresa una intención distinta.

En el artículo de [Pods](/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) utilizaremos esta estructura para describir un recurso completo.
