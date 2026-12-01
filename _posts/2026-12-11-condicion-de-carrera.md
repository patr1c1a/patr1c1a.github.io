---
layout: post
title: ¡Dos usuarios pueden comprar el mismo producto!
date: 2026-12-11 01:00:00 -0300
categories: ia
tags: adviento2026 race_condition concurrencia
published: true
---

[![¡Dos usuarios pueden comprar el mismo producto!]({{ site.url }}/assets/2026-12-11-condicion-de-carrera.png){: width="40%" }]({{ site.url }}/assets/2026-12-11-condicion-de-carrera.png){: .thickbox title="" }

Aunque tengas una validación de stock, la IA podría generar código que no sea seguro cuando hay operaciones simultáneas.

> 🎄 **Este es el post del día 11 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## Cuál es el problema

Imaginá que queda una sola unidad de un producto. La aplicación verifica el stock antes de confirmar una compra:

```python
if hay_stock(producto):
    confirmar_compra(producto)
    descontar_stock(producto)
```

Parece suficiente. Pero ¿qué ocurre si dos usuarios intentan comprar al mismo tiempo?

## El riesgo

Las operaciones pueden intercalarse:

* Usuario A consulta el stock: hay 1 unidad.
* Usuario B consulta el stock: hay 1 unidad.
* Usuario A confirma la compra.
* Usuario B confirma la compra.
* Ambos pedidos se registran.

¡Vendiste dos unidades cuando solamente tenías una!

Esto se conoce como **condición de carrera** ("race condition").

## Qué revisar en el código generado por IA

Prestá atención a las operaciones del tipo:

* Consultar un valor y después modificarlo.
* Comprobar que un recurso está disponible y luego reservarlo.
* Leer un estado y tomar una decisión basándote en él.

Si entre la consulta y la modificación otro proceso puede cambiar ese dato, hay un posible problema de **concurrencia**.

## ¿Cómo detectar condiciones de carrera?

No alcanza con probar una operación por vez. También hay que probar escenarios con solicitudes simultáneas y verificar que los datos sigan siendo consistentes.

Para solucionar estos problemas existen mecanismos como:

* Bloqueos ("locks").
* Actualizaciones atómicas.
* Restricciones en la base de datos.
* Control de concurrencia optimista.
