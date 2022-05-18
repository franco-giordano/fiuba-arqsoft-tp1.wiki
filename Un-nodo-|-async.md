<details>
  <summary>Caracteristicas de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una computadora de las siguientes caracteristicas:
  - Intel i7-8700, 6 cores, 2 threads/core
  - 16gb RAM
  - Linux Mint 20.1
</details>

Este endpoint, ante una request, envía una petición a `http://bbox:9090` y devuelve su resultado. De pruebas anteriores, se dedujo que el puerto `9090` corresponde al servicio asincrónico de bbox, por lo que se adoptó esta nomenclatura para nuestra aplicación en Node.JS.

### Escenario: Breakpoint

Comenzamos realizando una carga lineal incrementar para determinar el punto de quiebre del sistema. Al igual que ping, la performance se espera que sea mejor que la de sync, por lo que la rampa configurada es mayor a la de sync:

```yaml
phases:
  - name: Ramp
    duration: 400   # seconds
    arrivalRate: 10
    rampTo: 1100
```

Si bien no se esperaba llegar a las 1100 request/s, la intención de este test es detectar en qué situación comienza a fallar el endpoint y cuándo falla completamente.

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/async/async%20breakpoint/breakpoint-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/async/async%20breakpoint/breakpoint-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/async/async%20breakpoint/breakpoint-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/async/async%20breakpoint/breakpoint-async-req4.png)

Podemos ver que el servicio empieza a degradarse a partir de las 450 requests/s, donde comienza a subir la latencia del p95 y también comienzan a aparecer los primeros errores.

Rápidamente los errores y la latencia comienza a crecer a un ritmo muy elevado y, si bien se sigue creciendo el número de requests creados por Artillery, las requests/s recibidas en el servidor oscila por unos minutos hasta caer prácticamente a cero. En este último tramo los errores crecen hasta casi el 100% y la latencia crece 5 veces con respecto a la inicial.

Con este análisis, podemos concluir que el punto de quiebre está alrededor de los 450 requests/s.

### Escenario: Load

Conociendo que la aplicación comienza a tener fallas a los, aproximadamente, 450 requests/s, entonces se realizará un test de carga alcanzando y manteniendo 400 requests/s. Para ello, utilizaremos la siguiente configuración:

```yaml
phases:
  - name: Ramp
    duration: 60   # seconds
    arrivalRate: 1
    rampTo: 400
  - name: Plain Line
    duration: 360
    arrivalRate: 400
```

A continuación se muestran los resultados de la ejecución:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/load/async/async%20load/load-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/load/async/async%20load/load-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/load/async/async%20load/load-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3e334dc36081fb4fa942c2879da10961edde6b55/perf/results/single-node/load/async/async%20load/load-async-req4.png)

Se puede observar que con una carga de 400 requests/s, el servidor no sufrió grandes oscilaciones en lo que respecta a latencia, requests recibidas y requests completadas. Se puede decir que funcionó correctamente de manera constante durante los 6 minutos que duró la carga.

No ocurrieron errores con este nivel de carga, por lo que podríamos concluir que es estable el servidor con dicha carga. A continuación analizaremos también el consumo de recursos:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/load/async/async%20load/load-async-res.png)

Se puede observar que en un principio, tanto los nodos de Node como de Bbox tienen un pico de consumo en lo que respecta al procesador. Mientras que el consumo de memoria va en aumento los primeros minutos. En cuando el consumo de memoria se estabiliza, también lo hace el uso de procesador. Manteniéndose ambos en niveles estables durante el resto de la ejecución.

En el nodo de nginx podemos observar un comportamiento similar en el consumo de memoria, pero no en el uso de procesador. En este caso, el uso del procesador oscila entre 40% y 150% a lo largo de la ejecución.

### Escenario: Spike

COMPLETAR

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/spike/async/async%20spike/spike-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/spike/async/async%20spike/spike-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/spike/async/async%20spike/spike-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/spike/async/async%20spike/spike-async-req4.png)

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/spike/async/async%20spike/spike-async-res.png)