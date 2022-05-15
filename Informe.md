# Informe

## Seccion 1 - Análisis de Endpoints Creados

### Primer Caso - Un nodo

#### Endpoint: /ping

Analizaremos primero este endpoint para descubrir las limitaciones del sistema. Al tomar un endpoint tan simple como este esperamos que sus resultados sirvan como una 'referencia maxima' para el resto de los endpoints: evidentemente /ping tendra mucho mejor performance que /sync, /async y /heavy.

Comenzamos con un breakpoint test para encontrar el punto de quiebre del mismo, teniendo una configuracion como la siguiente:
```yaml
phases:
  - name: Ramp
    duration: 300
    arrivalRate: 10
    rampTo: 10000
```

Recordar que el plan no sera alcanzar los 10000 usuarios, sino cortar el test cuando se evidencien las fallas en el sistema. Luego de ejectuar una prueba durante 4 minutos aproximadamente, encontramos el punto:
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/1-breakpoint/ping/run2-cut1.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/1-breakpoint/ping/run2-cut2.png?raw=true)

Vemos primero que el servicio comienza a degradarse justo antes de las 20:05:00. Esto significa que /ping podra responder a las peticiones normalmente siempre y cuando tengamos menos de ~6.5K requests/s.

Pasadas las 6.5K/s el tiempo de respuesta se eleva considerablemente, y obtenemos los primeros errores.

PRUEBA: 

![breakpoint-async-req1](https://user-images.githubusercontent.com/43834276/168492352-3045ecf2-4105-4215-96b9-5c8aa6174160.png)

## Seccion 2 - Análisis de Bbox

De los resultados obtenidos en los análisis previos, observamos que uno de los endpoints de bbox tiene una baja tolerancia a un nivel medio de requests por segundo. Nuestra hipótesis es que dicho endpoint fue implementado de forma sincrónica con un número desconocido de threads. Al recibir una request, esta será asignada a algún thread libre el cuál se bloqueará en ella hasta poder dar una respuesta al cliente.

Relizaremos un estudio sobre ambos endpoints para caracterizarlos. 
El análisis comienza con un escenario que envía una request por segundo, con el objetivo de medir el tiempo de respuesta de ambos endpoints con baja carga.
Luego, la carga comienza a aumentar de forma lineal hasta alcanzar unas 8 request por segundo, punto en el que observamos que el presunto endpoint sincrónico comenzaba a fatigarse.

### Análisis para el endpoint sincrónico

En el siguiente gráfico se observa la cantidad ideal de requests generadas por Artillery en función del tiempo. Es decir, en base al escenario propuesto cuántas requests deberían enviarse al servidor. 

![image](https://user-images.githubusercontent.com/43799596/168493377-72fc5151-d93a-48b5-b430-c998c4dbe54d.png)

En el siguiente gráfico se observa la tasa efectiva de generación de Artillery.

![image](https://user-images.githubusercontent.com/43799596/168494259-95ca0ba3-055d-408d-869a-b45431048f61.png)

Observamos que la tasa máxima de envío se estanca en 6.9 r/s, cuando la tasa máxima del caso ideal subió hasta 8 r/s. Esto nos quiere decir que el servidor ha comenzado a saturarse y Artillery está manteniendo la tasa de envío al máximo valor posible.



### Análisis para el endpoint asincrónico



### Comparación de resultados

ACA PIDIERON QUE PONGAMOS UNA TABLA




