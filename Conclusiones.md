### Comparación de Endpoints

Como se esperaba, el orden de los endpoints que más carga soportan, de mayor a menor, es:

1. Ping
1. Async
1. Sync
1. Heavy

Ping es el superior, ya que recibe la request y rápidamente responde, sin ir a bbox. 

Async es superior a sync gracias al uso de programación asincrónica, que permite continuar procesando otras requests cuando se utilizan operaciones que requieren dejar al procesador esperando por algún recurso. 

Por último, el endpoint heavy era evidente que iba a ser el que menos carga soportase, ya que requiere del uso de procesador de manera continua durante un tiempo prolongado.

### Comparación de Nodo Único y Multinodo

Los endpoints sync y async no sufren modificaciones considerables en lo que se refiere a soporte de carga. Esto era de esperarse, ya que no se hizo modificaciones en lo que respecta a Bbox, siendo este servicio el cuello de botella para estos endpoints.

En cuanto al endpoint heavy, se nota una mejoría en un principio, soportando una mayor carga inicial, pero igualmente falla rápidamente ya que no le da tiempo a terminar los pedidos anteriores. Aún así, si este endpoint se lo utilizase de manera correcta, es decir, sin saturarlo, podría escalar añadiendo nodos de node siempre y cuando queden núcleos libres en el procesador que puedan realizar la tarea.

Por último, si bien se esperaba una mejoría con respecto al endpoint de ping, ya que no utiliza el servicio de Bbox, no se notaron diferencias considerables en la ejecución de los escenarios. Para este ultimo caso seria interesante repetir las cargas utilizando algun servidor remoto, con el objetivo de descartar a la PC local como cuello de botella.