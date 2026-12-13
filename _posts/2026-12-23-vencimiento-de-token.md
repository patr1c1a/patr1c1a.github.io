---
layout: post
title: ¿Tu enlace para recuperar la contraseña nunca vence?
date: 2026-12-22 01:00:00 -0300
categories: ia
tags: adviento2026 token cuentas
published: true
---

[![Tu enlace para recuperar la contraseña nunca vence?]({{ site.url }}/assets/2026-12-23-vencimiento-de-token.png){: width="40%" }]({{ site.url }}/assets/2026-12-23-vencimiento-de-token.png){: .thickbox title="" }

La IA puede implementar la recuperación de cuentas y dejar una puerta abierta para que alguien las robe.

> 🎄 **Este es el post del día 23 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

La aplicación permite recuperar una contraseña mediante un enlace enviado por correo electrónico.

La IA genera lógica que usa un token, lo incluye en el enlace y eso permite elegir una nueva contraseña.

Pero no implementa un vencimiento ni invalida el token después de usarlo…

## El riesgo

Imaginá que alguien consigue el enlace.

Si el token aún es válido podría usarlo, incluso mucho tiempo después, para cambiar la contraseña y robar la cuenta.

Además, si el enlace puede reutilizarse, podría volver a hacerlo después de que el usuario haya recuperado el acceso.

## Qué revisar en el código generado por IA

Un flujo seguro de recuperación de contraseña debería contemplar:

* Tokens difíciles de adivinar.
* Vencimiento después de cierto tiempo.
* Invalidación del token después de usarlo.
* Invalidación de solicitudes anteriores cuando corresponda.
* Respuestas que no permitan descubrir fácilmente si una cuenta existe.

## Un token de recuperación solo debería poder usarse una vez

El flujo esperado es:

1. El usuario solicita recuperar su contraseña.
2. Recibe un enlace con un token temporal.
3. Usa el enlace y elige nueva contraseña.
4. El token queda invalidado.

Si alguien intenta usarlo nuevamente, la operación debe rechazarse.
