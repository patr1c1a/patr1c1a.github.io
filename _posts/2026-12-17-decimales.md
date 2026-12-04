---
layout: post
title: Por qué a tu app le pueden faltar centavos en los cálculos
date: 2026-12-17 01:00:00 -0300
categories: ia
tags: adviento2026 decimal bigdecimal punto_flotante
published: true
---

[![Por qué a tu app le pueden faltar centavos en los cálculos]({{ site.url }}/assets/2026-12-17-decimales.png){: width="40%" }]({{ site.url }}/assets/2026-12-17-decimales.png){: .thickbox title="" }

Un error casi indetectable, repetido miles de veces, puede convertirse en una diferencia que importa mucho.

> 🎄 **Este es el post del día 17 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

La IA implementa un cálculo de precios, descuentos o impuestos usando números de punto flotante (float o double).

Pero los números de punto flotante no siempre representan los valores decimales de manera exacta.

Por eso, el tipo de dato elegido puede introducir pequeñas imprecisiones aunque el código parezca correcto y las operaciones matemáticas también.

## El riesgo

Operaciones aparentemente simples pueden producir resultados como: `0.1 + 0.2 = 0.30000000000000004`.

En cálculos monetarios, esas diferencias pueden acumularse y provocar importes incorrectos, especialmente al aplicar descuentos, impuestos o distribuir importes entre varios conceptos.

## Qué revisar en el código generado por IA

* ¿Qué tipo de dato se utiliza para representar importes?
* ¿Se realizan operaciones monetarias con float o double?
* ¿En qué momento y con qué criterio se redondean los resultados?
* ¿Se mantiene una precisión consistente entre la aplicación y la base de datos?
* Se contemplan las reglas de redondeo del negocio?

## ¿Cómo representar importes monetarios?

Dos alternativas que se suelen aplicar:

* Usar tipos decimales de precisión fija o arbitraria, como Decimal o BigDecimal.
* Almacenar los importes como números enteros en unidades mínimas (por ejemplo, centavos).

En ambos casos, deberías definir explícitamente cómo y cuándo se redondean los resultados.
