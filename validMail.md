# validMail

```js
validMail(str);
```

__Uso__

Nos permite verificar si la cadena de texto es un correo electrónico.

__Parámetros__

1. `str`: La cadena de texto que queremos verificar.

__Salida__

Retorna un valor de tipo `bolean` (*true* or *false*).

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let data = "micorreo@dominio.com";

if(kufi.validNum(data)){
    console.log("Retorna true y se cumple la condición");
}
```

```js
//Ejemplo 2
const kufi = require('kufi');

let data = "micorreo#gatos.xyz";

if(kufi.validNum(data)){
    //Retorna false por que data no es un correo electronico valido.
}
```