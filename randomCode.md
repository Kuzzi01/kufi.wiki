# randomCode

```js
randomCode(num);
```

__Uso__

Te permitirá generar un código random del cual tu puedes elegir que cantidad de caracteres que tendrá.

__Parámetros__

1. `num`: Es el número de la cantidad de caracteres que quieres que se genere el código.

__Salida__

Retorna un `string` con la cantidad de caracteres ingresados por parámetro. 

> **NOTA**
>
> Por defecto se generará un código de 9 caracteres. Por lo que no tendrás problemas si no especifícas la cantidad de caracteres.

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let codigo = kufi.randomCode(5); // En este caso quiero que la funcion me genere un codigo de 5 caracteres
console.log(codigo);
```

```js
//Ejemplo 2
const kufi = require('kufi');

let codigo = kufi.randomCode();

console.log(codigo); // Retorna un codigo de 9 caracteres
```
