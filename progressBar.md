# Funcion

```js
progressBar(total, current, [opciones]);
```

__Uso__

Nos permite crear una barra de prograso.

__Parámetros__

|Orden|Nombre del parametro|     Type|    Default|Necesario|                         Descripción|
|-----|--------------|     ----|    :-----:|           ----|--------------------------------|
|1    |total|            Entero|         No|             Si|   Determina el porcentaje de la barra.|
|2    |current|            Entero|         No|           Si|    Determina el prograso de la barra.|
|3    |size|            Entero|         10|              No|   Determina la longitud de la barra.|
|4    |line|             String|    ▬ & □|               No|    Determina la parte estatica de la barra|
|5    |slider|           String|   🔘 & ■|               No|    Determina la parte progresiva de la barra.|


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