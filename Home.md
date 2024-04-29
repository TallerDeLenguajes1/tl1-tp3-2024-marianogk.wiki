Welcome to the tl1-tp3-2024-marianogk wiki!
Cada repositorio en GitHub.com viene equipado con una sección para alojar documentación, llamada wiki. Puede utilizar la wiki de su repositorio para compartir contenido extenso sobre su proyecto, como cómo usarlo, cómo lo diseñó o sus principios básicos.

La diferencia entre memoria estatica y memoria dinamica, es que la memoria dinamica se asigna en tiempo de ejecucion y la memoria estatica se asigna de antemano.

Memoria estatica:
. Se determina antes de que el programa se ejecute
. Las variables existen solo durante la ejecucion del programa
. Las variables se inicializan una sola vez
. Es mas eficiente en terminos de velocidad

Se debe usar:
Cuando el tamaño de los datos son conocidos antes de la ejecucion del programa.
Cuando se necesita acceso rapido y eficiente a los datos.
Para variables globales y constantes.

Memoria dinamica:
. Se asigna y se libera en tiempo de ejecucion
. La cantidad de memoria puede variar durante la ejecucion del programa
. La memoria dinamica se asigna en el heap
. Las variables tienen una duracion que puede ser controlada y deben ser liberadas cuando ya no se necesiten.
. Capacidad para manejar grandes cantidades de datos de tamaño variable

Se debe usar:
Cuando el tamaño de los datos se desconoce o varia durante la ejecucion del programa.
Para estructuras de datos complejas como listas enlazadas.
Cuando se necesita conservar memoria