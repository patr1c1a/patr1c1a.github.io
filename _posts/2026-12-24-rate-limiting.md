---
layout: post
title: Un solo usuario puede dejar tu app sin servicio
date: 2026-12-24 01:00:00 -0300
categories: ia
tags: adviento2026 token cuentas
published: true
---

[![Un solo usuario puede dejar tu app sin servicio]({{ site.url }}/assets/2026-12-23-vencimiento-de-token.png){: width="40%" }]({{ site.url }}/assets/2026-12-23-vencimiento-de-token.png){: .thickbox title="" }

Con repetir una petición sin parar alcanza. El código que genera la IA suele no ponerle freno.

> 🎄 **Este es el post del día 24 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Supongamos que tu app corre en un servicio con ciertos límites de uso. Por encima de eso, tendrías que pagar más por el mantenimiento del servicio.

Otro caso: tu app permite iniciar sesión. La IA implementa la autenticación, pero no limita cuántos intentos hacer.

## El riesgo

Ahora imaginemos que alguien decide hacer muchísimas solicitudes a tu app.

Podría ser un atacante automatizando un proceso para probar distintas contraseñas y robar cuentas.

Pero no hace falta que sea un ataque: una aplicación mal configurada o un bot podría generar tantas solicitudes que termine consumiendo los recursos del servidor.

## Qué revisar en el código generado por IA

En los endpoints que podrían ser usados de forma abusiva o consumir muchos recursos:

* Establecé límites de solicitudes por usuario, IP o período de tiempo.
* Definí qué ocurre cuando se supera el límite.
* Verificá que los límites se apliquen también cuando hay múltiples instancias de la aplicación.

## Superar el límite debería tener una respuesta controlada

Si se supera la cantidad de solicitudes permitidas, la API podría responder con:

```txt
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

El código 429 indica que se hicieron demasiadas solicitudes y Retry-After informa cuánto tiempo esperar antes de reintentar.
