Bienvenidos a la wiki de twE105_1920-los_chispas!!!!!
![](https://github.com/aigora/twE105_1920-los_chispas/blob/master/logo.png)
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
INTRODUCCIÓN

En este trabajo hemos querido realizar un banal homenaje a una consola que marcó la infancia de muchos de nosotros, la GAMEBOY, relazando un programa que te permite seleccionar uno de los siguientes juegos, el Ahorcado, uno modo de juego llamado Batalla(Basado en los juegos de Pokemon de esta consola), el Tres en raya y el Hundir la Flota.
En un comienzo pensamos en preparar también un par de juegos extra que iban a ser el trivial y una aventura en la que podías  ir seleccionando opciones para avanzar en una historia. Por desgracia a causa de factores ajenos a nuestro control tuvimos que suprimir esos dos juegos extra por falta de tiempo.

Para comenzar con el programa hemos usado un archivo .c llamado principal dentro de la carpeta proyecto desde donde llamamos a los distintos juegos utilizando distintas librerías para cada juego y de este modo hacer más ordenado y legible nuestro código principal.

```
#include "ahorcadolib.h"
#include "batallalib.h"
#include "rayalib.h"
```

LOS JUEGOS
////////// 
En nuestro grupo cada uno ha sido responsable de realizar uno de los cuatro juegos Pablo se encargó del Tres en raya, David del Batalla, Enrique del Hundir la Flota y Javier del Ahorcado. Los juegos se prepararon de forma independiente y una vez terminados los adaptamos para meterlos en las librerías.

Para comenzar a jugar tan solo debes seguir las instrucciones de la pantalla y escoger un juego para poder continuar acto seguido comenzará tu pequeña aventura.

1)El Ahorcado.
Para el Ahorcado utilizamos 5 funciones además del main, una función para el número aleatorio, una función juego entorno a la que giran las demás funciones, una función que se encarga del ahorcado en si, una función para dibujar el ahorcado y la ultima para guardar las puntuaciones en fichero llamado `puntuacion_ahorcado.txt`, en dicho fichero se guardará un nombre o apodo y la puntuación que hallas conseguido, que se guardara a menos que se borre en el .txt directamente, de esta forma podrás competir con tus amigos o contigo mismo parra ver quien es más rápido e ir mejorando tus marcas.
```
int numaleatorio(int n);//1
void juego(char adivinapalabra[D], char cadena[D]);//2
int ahorcado(char adivinapalabra[D], char cadena[D]);//3
int imp_ahorcado(int intentos);//4
void Puntuaciones(usuario lista_punt[F],FILE *leer);//5
```  
Hablando propiamente del juego encontramos tres categorías de entre las cuales hay una serie de opciones de cadenas a seleccionar aleatoriamente gracias a la función `int numaleatorio(int n)`, dichas categorías son películas, series y equipos de fútbol. Una vez seleccionada la categoría comienza el juego. Tienes hasta 7 intentos para ir seleccionando las letras que componen la respuesta. La puntuación que obtengas dependerá de el tiempo en el que logres resolverlo.
Has elegido la categoria de Peliculas
```
_ _ _   _ _ _ _ _ _ _ _ _ _     Te quedan 7 intentos

 _______
/        |
|
|
|
|
|
|__

        Llevas seleccionadas las siguientes letras:

        Introduce nueva letra
```

2)Batalla

3)Tres en raya

4)Hundir la flota




