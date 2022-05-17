# Seccion 1 - Análisis de Endpoints Creados

## Primer Caso - Un nodo

### Endpoint: /ping

#### Breakpoint

Analizaremos primero este endpoint para descubrir las limitaciones del sistema. Al tomar un endpoint tan simple como este esperamos que sus resultados sirvan como una 'referencia maxima' para el resto de los endpoints: evidentemente /ping tendra mucho mejor performance que /sync, /async y /heavy.

Comenzamos con un breakpoint test para encontrar el punto de quiebre del mismo, teniendo una configuracion como la siguiente:
```yaml
phases:
  - name: Ramp
    duration: 250 # seconds
    arrivalRate: 10
    rampTo: 1000
```

Recordar que el plan no sera alcanzar los 1000 usuarios, sino cortar el test cuando se evidencien las fallas en el sistema. Luego de ejectuar una prueba durante 3 minutos aproximadamente, encontramos el punto:
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/req-state.png?raw=true)

Vemos primero que el servicio comienza a degradarse (empeorar su latencia) aproximadamente a las 23:10:15. Esto significa que **/ping podra responder a las peticiones normalmente (latencia menor a 20ms) siempre y cuando tengamos menos de ~350 requests/s**.

Pasado este punto el sistema seguira respondiendo con una latencia menor a 500ms para un p95. Vemos luego que a las 23:11:15 la latencia comienza a aumentar considerablemente, lanzando sus primeros errores segundos despues.

Este segundo punto sera a los **~550 requests/s**, donde definiremos el **punto de quiebre del endpoint ping**. 

#### Load

Tomando ambos puntos de referencia, probaremos ahora el comportamiento del endpoint cuando mantenemos una carga alta pero constante. Para ello, usaremos una configuracion como la siguiente:
```yaml
- name: Slow Ramp
  duration: 45   # seconds
  arrivalRate: 10
  rampTo: 450
- name: Plain Line
  duration: 600  # seconds
  arrivalRate: 450 # rps
```

Siendo que en el test anterior tuvimos un servicio degradado al lanzar entre 350 y 550 rps, mantendremos una carga constante de 450 rps durante 10 minutos para observar su comportamiento. A continuacion los resultados:
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/req-state.png?raw=true)

Observamos algunas caracteristicas interesantes:
- El servicio jamas lanzo errores, confirmando que si mantenemos menos de ~550rps podremos completar (eventualmente) nuestras peticiones con exito.
- La latencia vario durante la prueba, pero de forma periodica y en disminucion.
- La latencia se estabiliza pasadas las 23:59:00, sugiriendo que podra continuar soportando normalmente esta carga de forma indefinida.

Basta con observar el uso de recursos para comprender la mejora en latencia del sistema:
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/resources.png?raw=true)

# Seccion 2 - Análisis de Bbox

De los resultados obtenidos en los análisis previos, observamos que uno de los endpoints de bbox tiene una baja tolerancia a un nivel medio de requests por segundo. Nuestra hipótesis es que dicho endpoint fue implementado de forma sincrónica con un número desconocido de threads. Al recibir una request, esta será asignada a algún thread libre el cuál se bloqueará en ella hasta poder dar una respuesta al cliente.

Relizaremos un estudio sobre ambos endpoints para caracterizarlos. 
El análisis comienza con un escenario que envía una request por segundo, con el objetivo de medir el tiempo de respuesta de ambos endpoints con baja carga.
Luego, la carga comienza a aumentar de forma lineal hasta alcanzar unas 8 request por segundo, punto en el que observamos que el presunto endpoint sincrónico comenzaba a fatigarse.

## Análisis para el endpoint sincrónico

En el siguiente gráfico se observa la cantidad ideal de requests generadas por Artillery en función del tiempo. Es decir, en base al escenario propuesto cuántas requests deberían enviarse al servidor. 

![image](https://user-images.githubusercontent.com/43799596/168493377-72fc5151-d93a-48b5-b430-c998c4dbe54d.png)

En el siguiente gráfico se observa la tasa efectiva de generación de Artillery.

![image](https://user-images.githubusercontent.com/43799596/168494259-95ca0ba3-055d-408d-869a-b45431048f61.png)

Observamos que la tasa máxima de envío se estanca en 6.9 r/s, cuando la tasa máxima del caso ideal subió hasta 8 r/s. Esto nos quiere decir que el servidor ha comenzado a saturarse y Artillery está manteniendo la tasa de envío al máximo valor posible. Esto toma mayor evidencia cuando se compara el momento 17:09:20, en donde la cantidad de requests por segundo ideal desciende de su valor máximo de 8 a 5.8, sin embargo la curva de request enviadas se mantiene en 6.9, dando una idea de retraso de la segunda respecto a la primera.

En el siguiente gráfico vemos la latencia de cada request enviada.

![image](https://user-images.githubusercontent.com/43799596/168494361-bdfa6045-de5f-4836-8645-7cb94be65865.png)

Observamos que bajo la primera fase del escenario, en la cuál se recibía baja carga, la latencia se mantuvo en un valor constante de 1.47 s.

Sin embargo, a partir del instante 17:08:30 el p95 comienza a aumentar paulatinamente. Si observamos el gráfico de requests por segundo presentado anteriormente, veremos que en dicho instante la tasa de envío había aumentado a 6.6 req/seg.

Si continuamos observando este gráfico, vemos como la latencia comienza a aumentar aún más a medida que la tasa de envío sigue aumentando, por lo que podríamos afirmar que la tasa de atención de request máxima que soporta este endpoint se sitúa al rededor de los 6.6 a 6.9 req/seg. Veamos que este dato se corresponde con nuestra observación del gráfico de requests por segundo, en donde la tasa de envío alcanzaba un máximo de 6.9 r/s.

Podemos estimar la cantidad de workers asignados a este endpoint de la siguiente forma

![image](https://user-images.githubusercontent.com/43799596/168496767-975ac688-a525-4259-8eab-52275bb81b51.png)

Veremos que, la tasa de procesamiento total del endpoint está relacionada con la tasa de procesamiento por worker y el número de workers asignados.

![image](https://user-images.githubusercontent.com/43799596/168496832-9c449cb6-1064-4181-9dac-f97e082b4ac5.png)

Sabemos que el punto de quiebre del sistema se producirá cuando la tasa de recepción de requests supere a la tasa de procesamiento, por lo tanto podemos estimar la cantidad de workers del sistema de la siguiente forma:

![image](https://user-images.githubusercontent.com/43799596/168496875-23c18913-b33e-42fb-9e26-1af24504d779.png)

En dicha relación, la tasa de recepción corresponde al punto de quiebre que hemos hayado, aproximadamente 6.75 r/s.

La tasa de procesamiento por worker la podemos obtener a partir del dato de latencia del sistema, que resulto ser 1.47 s

Por ende la estimación de la cantidad de workers es:

![image](https://user-images.githubusercontent.com/43799596/168497041-940019c5-7fd9-40d2-8cd3-2c0138d06bda.png)


## Análisis para el endpoint asincrónico

Repetiremos el análisis para el endpoint que consideramos asincrónico, esta vez aumentando el número máximo de requests por segundo a enviar a un pico de 140 r/s con el objetivo de eliminar cualquier tipo de factor externo de los resultados obtenidos.

En el siguiente gráfico se observa la cantidad ideal de requests generadas por Artillery en función del tiempo.

![scenarios-created-async](https://user-images.githubusercontent.com/43799596/168498465-38d72cf3-af24-49ef-b1d0-236f943184b3.png)

En el siguiente gráfico se observa la tasa efectiva de generación de Artillery.

![rquest-per-second-async](https://user-images.githubusercontent.com/43799596/168498475-cd73d9b3-a546-4aa9-8e4a-1ced56bc7293.png)

Observamos que ambos gráficos son practicamente idénticos, por lo que Artillery no se vió en la necesidad de aplicar throttling al envío de requests como si sucedió en el endpoint anterior.

En el siguiente gráfico vemos la latencia de cada request enviada.

![latency-async](https://user-images.githubusercontent.com/43799596/168498487-b24a282a-3357-4556-81a1-00eea9f9a90c.png)

Observamos que la latencia se mantuvo en un valor constante de 1.52 s a lo largo de toda la prueba, con pequeñas oscilaciones de unos pocos milisegundos, que coinciden con pequeños picos en la tasa de request por segundo enviadas.

Analizando los 3 gráficos es claro ver que este endpoint no tuvo mayor problema al procesar esta cantidad de request, mucho mayor a la utilizada para el análisis del endpoint anterior. 

De esta forma podemos afirmar nuestras hipótesis concluyendo que bbox implementa este endpoint, situado en el puerto 9090, de forma asincrónica, mientras que el endpoint antes estudiado, situado en el puerto 9091, se encuentra implementado de forma sincrónica con un total de 10 workers asignados.

### Comparación de resultados

A continuación se presenta una tabla con los resultados obtenidos de este análisis realizado

| Puerto | Implementacion | Latencia (baja carga) | Cantidad de Workers  o  Event Loops | Punto de Quiebre    |
|--------|----------------|-----------------------|:-----------------------------------:|---------------------|
| 9090   | Asincrónica    | 1.52 seg              | Desconocido                         | SACAR DE LA PARTE 1 |
| 9091   | Sincrónica     | 1.47 seg              | 10                                  | 6.6 - 6.9 req/seg   |
