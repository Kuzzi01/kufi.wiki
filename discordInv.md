# Funcion

```js
discordInv(str);
```

__Uso__

Nos permite verificar si la cadena de texto es una invitación de discord.

__Parámetros__

1. `str`: La cadena de texto que queremos verificar.

__Salida__

Retorna un valor de tipo `bolean` (*true* or *false*).

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let data = "https://discord.gg/kPZWmMZzJ6";

if(kufi.validNum(data)){
    console.log("Retorna true y se cumple la condición");
}
```

```js
//Ejemplo 2
const kufi = require('kufi');

let data = "urlcoffe.ga/sadslakd";

if(kufi.validNum(data)){
    // Retorna false por que data no es un correo electronico valido.
}
```