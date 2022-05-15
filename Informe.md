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

En el siguiente gráfico vemos la latencia de cada request enviada.

![image](https://user-images.githubusercontent.com/43799596/168494361-bdfa6045-de5f-4836-8645-7cb94be65865.png)

Observamos que bajo la primera fase del escenario, en la cuál se recibía baja carga, la latencia se mantuvo en un valor constante de 1.47ms.
Sin embargo, a partir del instante 17:08:30 el p95 comienza a aumentar paulatinamente. Si observamos el gráfico de requests por segundo presentado anteriormente, veremos que en dicho instante la tasa de envío había aumentado a 6.6 req/seg.
Si continuamos observando este gráfico, vemos como la latencia comienza a aumentar aún más a medida que la tasa de envío sigue aumentando, por lo que podríamos afirmar que la tasa de atención de request máxima que soporta este endpoint se sitúa al rededor de los 6.6 a 6.9 req/seg. Veamos que este dato se corresponde con nuestra observación del gráfico de requests por segundo, en donde la tasa de envío alcanzaba un máximo de 6.9 r/s.

Podemos estimar la cantidad de workers asignados a este endpoint de la siguiente forma


<img src="http://www.sciweavers.org/tex2img.php?eq=%0A%5Clambda%20_i%3A%20%5Ctext%7BTasa%20de%20recepcion%20de%20requests%7D%0A%0A%5Clambda%20_p%3A%20%5Ctext%7BTasa%20de%20procesamiento%20de%20requests%20del%20endpoint%7D%0A%0A%5Clambda%20_w%3A%20%5Ctext%7BTasa%20de%20procesamiento%20de%20requests%20de%20un%20worker%20del%20endpoint%7D%0A%0AW%3A%20%5Ctext%7BNumero%20de%20workers%20asignados%20al%20endpoint%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="\lambda _i: \text{Tasa de recepcion de requests}\lambda _p: \text{Tasa de procesamiento de requests del endpoint}\lambda _w: \text{Tasa de procesamiento de requests de un worker del endpoint}W: \text{Numero de workers asignados al endpoint}" width="558" height="79" />

Veremos que, la tasa de procesamiento total del endpoint está relacionada con la tasa de procesamiento por worker y el número de workers asignados.
$$
\lambda _w = \lambda_p . W
$$
Sabemos que el punto de quiebre del sistema se producirá cuando la tasa de recepción de requests supere a la tasa de procesamiento, por lo tanto podemos estimar la cantidad de workers del sistema de la siguiente forma:


$$
\lambda_i = \lambda_p \newline
\lambda_i = \lambda_w . W \newline
W = \frac{\lambda_i}{\lambda_w}
$$
En dicha relación, la tasa de recepción corresponde al punto de quiebre que hemos hayado, aproximadamente 6.7 r/s.

La tasa de procesamiento por worker la podemos obtener a partir del dato de latencia del sistema, que resulto ser 1.47 s

Por ende la estimación de la cantidad de workers es:
$$
W = \frac{6.7}{1/1.47} = 9.849 ≃ 10
$$


### Análisis para el endpoint asincrónico



### Comparación de resultados

ACA PIDIERON QUE PONGAMOS UNA TABLA
