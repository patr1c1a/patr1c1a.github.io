---
layout: post
title: Con otra estructura de datos tardamos 200 veces menos
date: 2026-12-22 01:00:00 -0300
categories: ia
tags: adviento2026 estructuras optimización
published: true
---

[![Con otra estructura de datos tardamos 200 veces menos]({{ site.url }}/assets/2026-12-22-estructura-optima.png){: width="40%" }]({{ site.url }}/assets/2026-12-22-estructura-optima.png){: .thickbox title="" }

Con pocos datos no se nota. Con miles o millones, la aplicación se arrastra.

> 🎄 **Este es el post del día 22 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

La IA suele implementar búsquedas recorriendo una lista hasta encontrar el elemento que necesita.

```javascript
function buscarUsuario(usuarios, id) {
    return usuarios.find(usuario => usuario.id === id);
}
```

Esa búsqueda funciona correctamente pero, si la lista tiene muchos elementos, puede tener que recorrerlos todos.

## El riesgo

Buscar un elemento en una lista tiene un costo computacional que crece proporcionalmente con la cantidad de elementos.

Si la operación se hace seguido, puede ser problemático.

El problema no está en la implementación de la búsqueda, sino en utilizar una estructura de datos que no es adecuada para la frecuencia y el volumen de las operaciones.

## Qué revisar en el código generado por IA

No todas las estructuras de datos son igual de eficientes para todas las operaciones.

Prestá atención a:

* Búsquedas repetidas dentro de bucles.
* Consultas a listas grandes para encontrar elementos por identificador.
* Operaciones que podrían usar un conjunto (Set) o un diccionario (Map).
* Estructuras que se construyen repetidamente cuando podrían reutilizarse.

## Elegí la estructura según la operación que necesites hacer

* Lista: útil para recorrer elementos y mantener una secuencia ordenada.
* Conjunto (Set): útil para comprobar pertenencia y evitar elementos duplicados.
* Diccionario o mapa (Map): útil para buscar valores asociados a una clave.
