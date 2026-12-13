---
title: "Multi-Container Pods y patrones de diseño"
description: "Cuándo agrupar contenedores en un Pod y cómo se relacionan los patrones sidecar, adapter y ambassador."
tags: [Kubernetes, CKAD, Pods, Multi-Container]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/04-multi-container-pods/02-multi-container-pods-design-patterns/02-multi-container-pods-design-patterns/
draft: true
---

Podemos poner varios contenedores en un Pod cuando necesitan ejecutarse y escalar juntos. Que pertenezcan a la misma aplicación no es motivo suficiente. Kubernetes los programa como una unidad y comparten la red del Pod. Para compartir archivos, el Pod declara un volumen que ambos contenedores montan.

~~~yaml
spec:
  containers:
    - name: app
      image: example/api:1.0
    - name: log-forwarder
      image: example/forwarder:1.0
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
~~~

Cada contenedor tiene su propio sistema de archivos y proceso. Comparten la IP del Pod y pueden comunicarse por <code>localhost</code>, así que deben coordinar los puertos. Este <code>emptyDir</code> dura lo mismo que el Pod. No es almacenamiento persistente.

## Adapter y Ambassador

Un **sidecar** añade una función auxiliar al proceso principal, como recoger logs o servir un proxy local. Un **adapter** transforma la salida de la aplicación a un formato que espera otro sistema. El contenedor principal no necesita conocer ese formato. Un **ambassador** actúa como proxy local y presenta una conexión más sencilla a un servicio remoto, por ejemplo ocultando detalles de reintentos o destinos.

Son patrones de diseño, no tipos distintos de recurso Kubernetes. Elegimos un Pod compartido cuando el auxiliar tiene el mismo ciclo de vida y debe estar junto a la aplicación. Si debe desplegarse, escalarse o recuperarse de forma independiente, suele ser mejor otro workload con su propio Service.

No confundas este patrón con un [Init Container](/posts/kubernetes/ckad/04-multi-container-pods/03-init-containers/03-init-containers/) ni con los [sidecars nativos](/posts/kubernetes/ckad/04-multi-container-pods/04-sidecar-containers/04-sidecar-containers/), que tienen un ciclo de vida específico.
