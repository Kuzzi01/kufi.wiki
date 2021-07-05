# Funcion

```js
progressBar(total, current, [opciones]);
```

__Uso__

Nos permite crear una barra de prograso.

__Parámetros__

1. `total`: El porcentaje maximo de la barra. {number}
2. `current`: El estado de carga de la barra. {number}
3. `size`: Tamaño de la barra. (Opcional) *por defecto 10* {number}
4. `line`: Simbolo de la linea de la barra. (Opcional) *por defecto □* {string}
5. `slider`: Simbolo deslizador de la barra. (Opcional) *por defecto ■* {string}

__Salida__

Retorna un `objeto`.

__Ejemplos__

```js
//Ejemplo 1
const kufi = require('kufi');

let test = kufi.progressBar(100,35);

console.log(test);//Restorna { barra: '■■■■□□□□□□', porcentaje: 35 }
```

```js
//Ejemplo 2
const kufi = require('kufi');

let test = kufi.progressBar(100,35,20);//El tercer parametro es opcional y edita el tamaño de la barra

console.log(test)//Retorna { barra: '■■■■■■■□□□□□□□□□□□□□', porcentaje: 35 }

//Ejemplo 2.1
const kufi = require('kufi');

let test = kufi.progressBar(100,35,5);

console.log(test)//Retorna { barra: '■■□□□', porcentaje: 35 }//Como se puede observar el tamaño de la barra cambia
```

```js
//Ejemplo 3
const kufi = require('kufi');

let test = kufi.progressBar(100,35,10,"-","=");//Argumentos 3: "-" y 4:"=", editan el background y el deslizador de la barra

console.log(test);//Restorna { barra: '====------', porcentaje: 35 }
```