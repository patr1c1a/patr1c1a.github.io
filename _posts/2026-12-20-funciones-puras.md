---
layout: post
title: Una función puede modificar algo que no esperabas
date: 2026-12-20 01:00:00 -0300
categories: ia
tags: adviento2026 funciones puras
published: true
---

[![Una función puede modificar algo que no esperabas]({{ site.url }}/assets/.2026-12-20-funciones-puras.png){: width="40%" }]({{ site.url }}/assets/2026-12-20-funciones-puras.png){: .thickbox title="" }

El código generado por IA puede modificar los argumentos y provocar cambios inesperados en otras partes de la aplicación.

> 🎄 **Este es el post del día 20 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

La IA genera una función que recibe un objeto y modifica algunas de sus propiedades directamente.
Ejemplo: buscar productos más baratos:

```python
def tres_mas_baratos(productos):
    productos.sort(key=precio)
    return productos[:3]
```

La función devuelve una lista de los 3 productos de menor precio, pero también modificó la lista original.

## El riesgo

El código que llama a la función puede seguir usando esa misma lista sin saber que su contenido cambió.

Por ejemplo, otra parte de la aplicación podría necesitar el orden original para generar un informe.

El problema aparece porque una función produce un efecto secundario que no era evidente al llamarla.

## Qué revisar en el código generado por IA

* Asignaciones a propiedades de objetos recibidos como argumentos.
* Operaciones que agregan, eliminan o modifican elementos de colecciones.
* Funciones que parecen calcular un resultado, pero también alteran datos.
* Objetos compartidos entre distintos componentes de la aplicación.

No todas las modificaciones son incorrectas, pero deberían ser intencionales y estar claras para quien usa la función.

## Es preferible devolver un valor nuevo

En lugar de modificar el objeto recibido, es mejor hacer una copia explícita cuando haga falta.

Pero ¡cuidado! Que no sea una copia "superficial" (shallow copy).

También es conveniente escribir un test que verifique que el argumento original no cambió.
