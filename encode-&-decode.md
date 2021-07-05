# Funciones

```js
encode(str); // Codificar texto
decode(str); // Decodificar texto
```

__Uso__

**Encode** lo podemos utilizar para codificar una cadena de text.

**Decode** lo podemos usar para decodificar una cadena de texto ya codificada.

__Parámetros__

1. `str`: Cadena de texto que quedemos codificar o decodificar.

__Salida__

Retorna un valor de tipo `string` con la cadena de texto codificada o descodificada, según sea el caso.

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let data = "Eres vida";

console.log(kufi.encode(data));//retorna la cadena de texto "data" codificada => 2&#69k2&#114k2&#101k2&#115k2&#32k2&#118k2&#105k2&#100k2&#97k
```

```js
//Ejemplo 2
const kufi = require('kufi');

let data = "2&#69k2&#114k2&#101k2&#115k2&#32k2&#118k2&#105k2&#100k2&#97k";

console.log(kufi.decode(data)); // Retorna la cadena de texto "data" decodificada => Eres vida
```