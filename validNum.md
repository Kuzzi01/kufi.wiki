# validNum

```js
validNum(n);
```

__Uso__

Verifica si un caracter es un número o no.

__Parámetros__

1. `n`: El caracter que quieres verificar si es un número.

__Salida__

Retorna un valor de tipo `bolean` (*true* or *false*).

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let data = 9362;

if(kufi.validNum(data)){
    console.log("Restorna true y se cumple la condición");
}
```

```js
//Ejemplo 2
const kufi = require('kufi');

let data = "Test";

if(kufi.validNum(data)){
    // Retorna false por que data en igual a "Test" que no es un numero; no se cumple la condicion
}
```
