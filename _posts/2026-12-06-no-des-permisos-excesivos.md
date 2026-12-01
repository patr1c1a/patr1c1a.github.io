---
layout: post
title: No olvides el principio de mínimo privilegio
date: 2026-12-06 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad permisos
published: true
---

[![No olvides el principio de mínimo privilegio]({{ site.url }}/assets/2026-12-06-no-des-permisos-excesivos.png){: width="40%" }]({{ site.url }}/assets/2026-12-06-no-des-permisos-excesivos.png){: .thickbox title="" }

Los permisos excesivos aumentan el impacto de cualquier vulnerabilidad o error. No le des a tu aplicación más permisos de los que necesita.

> 🎄 **Este es el post del día 6 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Supongamos que configuramos la conexión a la base de datos de nuestra aplicación.

Usando una cuenta con permisos de administrador evitaríamos problemas de acceso. La aplicación funcionaría y todas las consultas se ejecutarían correctamente.

Pero esa cuenta tiene muchos más permisos de los que necesita.

## Qué riesgo existe

Si alguien consigue ejecutar una operación no autorizada a través de tu aplicación, el alcance del daño puede agravarse por los permisos disponibles.

Los privilegios excesivos podrían permitir:

* Leer información que la aplicación no necesita.
* Modificar o eliminar datos.
* Crear o modificar estructuras de la base de datos.
* Acceder a otras funcionalidades del servidor de base de datos.

## Qué revisar en el código generado por IA

Preguntate qué permisos necesita realmente cada componente y aplicá el principio de mínimo privilegio:

* Concedé solamente los permisos necesarios.
* Evitá utilizar cuentas de administrador en la aplicación.
* Separá los permisos de desarrollo, pruebas y producción.
* Revisá los permisos de cada servicio y usuario técnico.

Que algo necesite acceso no significa que necesite acceso a todo.

El principio de mínimo privilegio no se limita a las bases de datos. También se aplica a usuarios del sistema operativo, servicios en la nube, cuentas de almacenamiento, tokens y permisos de APIs.
