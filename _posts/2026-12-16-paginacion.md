---
layout: post
title: Hoy los datos cargan rápido. ¿Y en un tiempo?
date: 2026-12-16 01:00:00 -0300
categories: ia
tags: adviento2026 paginacion offset cursor
published: true
---

[![Hoy los datos cargan rápido. ¿Y en un tiempo?]({{ site.url }}/assets/2026-12-16-paginacion.png){: width="40%" }]({{ site.url }}/assets/2026-12-16-paginacion.png){: .thickbox title="" }

Si el endpoint que generó la IA trae todos los datos, hay un problema aunque todavía no se vea.

> 🎄 **Este es el post del día 16 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Supongamos que la IA genera un endpoint que devuelve una lista de registros y consulta todos los resultados disponibles, sin establecer un límite.

Por ejemplo, una API que devuelve todos los productos de un catálogo, aunque la tienda tenga miles o millones.

## El riesgo

La respuesta puede ser correcta, pero el sistema tiene que recuperar, procesar y transferir una cantidad de datos que crece continuamente.

Esto puede aumentar el consumo de memoria, el tiempo de respuesta y la carga sobre la base de datos.

Y si varios usuarios hacen la misma consulta simultáneamente, el impacto puede multiplicarse.

## Qué revisar en el código generado por IA

* Que las consultas tengan un límite de resultados,
* Que los endpoints que devuelven listas implementen paginación,
* Que el servidor imponga un máximo de registros que se pueden pedir,
* Que la paginación mantenga un orden estable entre páginas,
* Que se recuperen solamente los campos necesarios.

A la hora de probar, deberíamos cargar algo así como 100.000 filas de prueba y medir tiempo y tamaño de respuesta. Con solo 20 datos de prueba el bug no se ve.

## Usá una estrategia de paginación adecuada

* Offset / limit: sencilla y útil para conjuntos de datos pequeños o medianos.
* Cursor: suele ser más eficiente y estable en conjuntos grandes o que cambian frecuentemente.

Además, usá un tamaño máximo de página en el servidor. No permitas que el cliente pida cantidades ilimitadas de datos.
