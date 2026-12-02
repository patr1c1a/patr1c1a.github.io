---
layout: post
title: ¿Cuántas consultas hace tu endpoint?
date: 2026-12-13 01:00:00 -0300
categories: ia
tags: adviento2026 n+1 query
published: true
---

[![¿Cuántas consultas hace tu endpoint?]({{ site.url }}/assets/2026-12-13-multiples-consultas.png){: width="40%" }]({{ site.url }}/assets/2026-12-13-multiples-consultas.png){: .thickbox title="" }

Las pruebas con 5 pedidos andan bien. Pero con 100 pedidos todo se pone lento…

> 🎄 **Este es el post del día 13 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema: N+1 consultas

Supongamos que un endpoint devuelve una lista de pedidos y, para cada pedido, obtiene sus productos.

La aplicación hace:

* 1 consulta para obtener los pedidos.
* 1 consulta adicional por cada pedido para obtener sus productos.

Si hay 100 pedidos, terminamos ejecutando 101 consultas.

## El riesgo

Con pocos registros, la diferencia de rendimiento puede ser imperceptible.

Pero, a medida que crece la cantidad de pedidos, también crece la cantidad de consultas. Y cada consulta implica comunicación con la base de datos, procesamiento y transferencia de resultados.

## Qué revisar en el código generado por IA

* ¿Se ejecutan consultas dentro de un bucle?
* ¿Se accede a propiedades que podrían disparar consultas adicionales?
* ¿La aplicación obtiene datos relacionados de manera eficiente?
* ¿Se está trayendo información que realmente se necesita?

No alcanza con revisar cuántos registros devuelve el endpoint: también hay que revisar cuántas consultas ejecuta.

## Evitar consultas repetidas

No toda consulta dentro de un bucle es necesariamente un problema: lo importante es detectar las repetidas, donde la cantidad crece con los resultados.

El problema podría solucionarse usando carga anticipada ("eager loading"), joins o consultas agrupadas, según el caso. De esa forma, traemos los datos relacionados de manera eficiente, con pocas consultas.
