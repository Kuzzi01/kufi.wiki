## Funcion

```js
ms(num, operador);
```

__Uso__

El convertidor `ms` te ayudará a convertir los segundos, minutos y horas a milisegundos con solo una función.

__Parámetros__

1. `num`: Cantidad de segundo/minutos/horas que quieres convertir.

2. `operador`: Es un tipo `string` con las opciones de "`s/m/h`" que equivalen a `s = segundos`, 
`m = minutos`, `h = horas`.

__Salida__

Retorna la conversión de segundos/minutos/horas en milisegundos.

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let cooldown = kufi.ms(5,"s"); // En este caso queremos convertir 5 segundos en milisegundos

console.log(cooldown); // Retornaria 5000
```

```js
//Ejemplo 2
const kufi = require('kufi');

let cooldown = kufi.ms(5,"m"); // En este caso queremos convertir 5 minutos en milisegundos

console.log(cooldown); // Retornaria 300.000
```

```js
//Ejemplo 3
const kufi = require('kufi');

let cooldown = kufi.ms(1,"h"); // En este caso queremos convertir 1 hora en milisegundos

console.log(cooldown); // Retornaria 3.600.000
```
