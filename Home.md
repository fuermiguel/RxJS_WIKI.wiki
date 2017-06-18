Es una librería para utilizar en la programación reactiva(Nuevo paradigma). Esto es en programas asíncronos con flujos Observables. Estos flujos se pueden observar y reaccionar en consecuencia. El concepto es que cualquier evento puede ser un stream.

Con esta librería trabajamos con **Observables** y manipular los stream con diferentes operadores como si fueran colecciones de datos.[1]

Podemos combinar el patrón Observer con el patrón Iterator y programación con collections, idela para el manejo de eventos asíncronos como colecciones.

Conceptos:[2]
-  **Observable:** Representa la idea de una colección invocable de valores o eventos futuros.
-  **Observer:** Es una colección de callbacks que sabe escuchar los valores entregados por el Observable.
-  **Subcription:** Representa la ejecución de un Observable, es principalmente útil para cancelar la ejecución.
-  **Operators:** Son funciones puras que permiten un estilo de "programación funcional" para tratar las colecciones con operaciones como map, filter, concat, flatMap, etc.
-  **Subject:** Es el equivalente a un EventEmitter, y la única forma de multidifundir un valor o evento a varios observers.
-  **Schedulers:** Son "despachadores centralizados" para controlar la concurrencia, lo que nos permite coordinar cuando el cálculo ocurre (SetTimeout o requestAnimationFrame u otros).
 

[[1]http://www.intelygenz.es/introduccion-a-reactive-programming-con-rxjs-por-gustavo-marin/](http://www.intelygenz.es/introduccion-a-reactive-programming-con-rxjs-por-gustavo-marin/)
[[2]https://medium.com/@jorgeucano/30-d%C3%ADas-con-rxjs-d%C3%ADa-1-e911e68f6063](https://medium.com/@jorgeucano/30-d%C3%ADas-con-rxjs-d%C3%ADa-1-e911e68f6063)

