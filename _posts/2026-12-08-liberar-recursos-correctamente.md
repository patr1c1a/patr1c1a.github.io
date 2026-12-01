---
layout: post
title: Liberemos los recursos
date: 2026-12-08 01:00:00 -0300
categories: ia
tags: adviento2026 recursos contexto
published: true
---

[![Liberemos los recursos]({{ site.url }}/assets/2026-12-08-liberar-recursos-correctamente.png){: width="40%" }]({{ site.url }}/assets/2026-12-08-liberar-recursos-correctamente.png){: .thickbox title="" }

La IA no siempre se ocupa de liberar archivos, conexiones y otros recursos correctamente.

> 🎄 **Este es el post del día 8 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Imaginemos que necesitamos leer un archivo y la IA genera esto:

```python
def leer_archivo(ruta):
    archivo = open(ruta, "r")
    contenido = archivo.read()
    return contenido
```

Funciona. Lee el archivo y devuelve su contenido. Pero ¿qué pasa con el archivo después de terminar de leerlo?

## El riesgo

El archivo queda abierto hasta que se cierre explícitamente o el entorno termine liberando el recurso.

Si esto ocurre repetidamente, una aplicación de larga duración puede acumular recursos abiertos.

El mismo problema puede aparecer con conexiones a bases de datos, sockets y otros recursos.

## Qué revisar en el código generado por IA

Debemos verificar que los recursos se liberen, incluso cuando ocurre una excepción. Python tiene un administrador de contexto para solucionar esto:

```python
def leer_archivo(ruta):
    with open(ruta, "r") as archivo:
        return archivo.read()
```

Al salir del bloque `with`, el archivo se cierra automáticamente.

## Algunas cosas que podemos usar para evitar este problema

* Analizadores estáticos y "linters",
* Construcciones que el lenguaje provea para cerrar recursos automáticamente,
* "Pools" de recursos,
* Monitoreo del sistema funcionando bajo carga.
