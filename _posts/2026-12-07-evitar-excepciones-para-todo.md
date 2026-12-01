---
layout: post
title: Evitemos las excepciones para todo
date: 2026-12-07 01:00:00 -0300
categories: ia
tags: adviento2026 excepciones errores
published: true
---

[![Evitemos las excepciones para todo]({{ site.url }}/assets/2026-12-07-evitar-excepciones-para-todo.png){: width="40%" }]({{ site.url }}/assets/2026-12-07-evitar-excepciones-para-todo.png){: .thickbox title="" }

Evitemos usar errores para resolver situaciones completamente normales.

> 🎄 **Este es el post del día 7 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Necesitamos consultar si un usuario existe en una colección y la IA nos genera este código:

```cs
Usuario ObtenerUsuario(string idUsuario)
{
    try
        return usuarios[idUsuario];
    catch (KeyNotFoundException)
        return null;
}
```

Funciona correctamente. Si el usuario existe, lo devuelve. Si no existe, devuelve null. Pero ¿realmente ocurrió un error?

## El riesgo

Que un usuario no exista puede ser una situación perfectamente esperable.

Utilizar excepciones para manejar situaciones normales puede:

* Dificultar la lectura del código.
* Ocultar errores inesperados si se capturan excepciones demasiado amplias.
* Hacer más difícil distinguir entre un problema real y un resultado esperado.

## Qué revisar en el código generado por IA

* "throw" dentro de funciones de validación o parsing: esas funciones deberían retornar un boolean, null o un objeto de error estructurado.
* Bloques "catch" vacíos: la IA suele escribir bloques catch que solo imprimen el error o retornan null.
* try/catch para manejar lógica de negocios: un bloque "try" debería contener una operación riesgosa (como una lectura de un archivo o algo que requiera uso de red), no un montón de líneas de lógica.
* "catch" para una excepción base: atrapar indiscriminadamente todos los errores oculta los bugs verdaderos.

## Mejores alternativas para errores comunes

* Valores de retorno o códigos de estado (boolean, null, códigos de error…),
* Retornar un tipo que represente específicamente un valor de éxito o una falla esperada,
* Validar las entradas antes de ejecutar lógica que pueda fallar.
