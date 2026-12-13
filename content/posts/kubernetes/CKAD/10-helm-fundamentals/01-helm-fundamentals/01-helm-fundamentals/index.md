---
title: "Introducción a Helm: charts, valores y releases"
date: 2026-11-18T00:00:00+01:00
description: "Qué problema resuelve Helm y cómo se relacionan los charts, sus valores y las releases."
tags: [Kubernetes, CKAD, Helm]
weight: 10
aliases:
  - /posts/kubernetes/ckad/10-helm-fundamentals/02-install-helm/02-install-helm/
  - /posts/kubernetes/ckad/10-helm-fundamentals/03-solucion-lab-instalacion-helm/03-solucion-lab-instalacion-helm/
draft: true
---

Una aplicación de Kubernetes suele componerse de varios recursos que deben funcionar juntos. Mantener sus manifiestos por separado está bien para una aplicación pequeña. Cuando queremos distribuirla, instalar varias instancias o configurar distintos entornos, necesitamos agrupar y reutilizar esa configuración. **Helm** nos permite hacerlo con charts y releases.

![Un chart combina plantillas con valores para producir recursos Kubernetes. Helm permite instalar y gestionar cada release](/kubernetes/ckad/10-helm-fundamentals/01-helm-fundamentals/img/helm-chart-release.es.svg)

## Qué contiene un chart

Un **chart** es el paquete que describe una aplicación de Kubernetes. Puede contener metadatos, valores por defecto, plantillas y otros archivos:

~~~text
mi-chart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
~~~

Chart.yaml identifica el paquete. values.yaml define valores que pueden personalizarse. Las plantillas, dentro de templates/, generan manifiestos Kubernetes a partir de esos valores. Por ejemplo, una plantilla puede usar un valor para elegir la imagen o el número de réplicas. Cada chart decide qué claves ofrece y cómo se usan. No existe un values.yaml universal.

Antes de instalar un chart ajeno, revisa su README y los valores disponibles. También conviene renderizar sus manifiestos y entender qué recursos crea. Helm ofrece helm template para generar esa salida sin aplicarla al clúster:

~~~bash
helm show values ./mi-chart
helm template web ./mi-chart -f production-values.yaml
~~~

La salida de helm template es YAML. Revisarla ayuda a detectar configuraciones antes de enviar nada a la API de Kubernetes.

## Una instalación se llama release

Al instalar un chart, Helm crea una **release** con un nombre y una configuración. Podemos usar el mismo chart para dos instalaciones distintas:

~~~bash
helm install web-dev ./mi-chart -f dev-values.yaml
helm install web-prod ./mi-chart -f production-values.yaml
helm list
~~~

Cada release tiene sus propios valores y revisiones. Helm coordina sus recursos, pero Kubernetes sigue ejecutando los Pods y controladores. Si una aplicación migra una base de datos o cambia datos persistentes, Helm no puede deshacer por sí solo esos efectos externos.

Para usar Helm hay que instalar su CLI en el equipo de trabajo. Esto no instala un clúster. La [guía oficial de instalación](https://helm.sh/docs/intro/install/) y el comando helm version permiten consultar el cliente disponible.
