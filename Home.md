Bienvenidos a la wiki de twE105_1920-los_chispas!!!!!
![](https://github.com/aigora/twE105_1920-los_chispas/blob/master/logo.png)

En este trabajo hemos querido realizar un banal homenaje a una consola que marcó la infancia de muchos de nosotros, la GAMEBOY, relazando un programa que te permite seleccionar uno de los siguientes juegos, el Ahorcado, uno modo de juego llamado Batalla(Basado en los juegos de Pokemon de esta consola), el Tres en raya y el Hundir la Flota.
En un comienzo pensamos en preparar también un par de juegos extra que iban a ser el trivial y una aventura en la que podías  ir seleccionando opciones para avanzar en una historia. Por desgracia a causa de factores ajenos a nuestro control tuvimos que suprimir esos dos juegos extra por falta de tiempo.

Para comenzar con el programa hemos usado un archivo .c llamado principal dentro de la carpeta proyecto desde donde llamamos a los distintos juegos utilizando distintas librerías para cada juego y de este modo hacer más ordenado y legible nuestro código principal.

```
#include "ahorcadolib.h"
#include "batallalib.h"
#include "rayalib.h"
``` 



