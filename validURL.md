# validURL

```js
validURL(str);
```

__Uso__

Verifica si la cadena de texto es un enlance.

__Parámetros__ 

1. `str`: Será la cadena de texto que queremos verificar que sea un enlace.

__Salida__

Retorna un valor de tipo `bolean` (*true* or *false*).

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let data = "https://github.com/Kuzzi01";

if(kufi.validNum(data)){
    console.log("Retorna true y se cumple la condición");
}
```

```js
//Ejemplo 2
const kufi = require('kufi');

let data = "Tengo sueño";

if(kufi.validURL(data)){
    //retorna false y no se cumple la condicion por que data no es un enlace
}
```