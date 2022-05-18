<details>
  <summary>Caracteristicas de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una computadora de las siguientes caracteristicas:
  - Intel i7-8700, 6 cores, 2 threads/core
  - 16gb RAM
  - Linux Mint 20.1
</details>

Este endpoint simula un procesamiento de alta carga de procesamiento mediante "busy waiting" durante 5 segundos. Al finalizar responde con un mensaje "OK".

### Escenario: Breakpoint

Dado que se está analizando un endpoint sincrónico de alta carga en procesamiento, se espera que falle rápidamente, por lo que no tiene sentido crear un escenario donde crezca mucho la cantidad de requests/s. La configuración utilizada es la siguiente:

```yaml
phases:
  - name: Slow Ramp # used by slow endpoints
    duration: 300   # seconds
    arrivalRate: 1
    rampTo: 20
```

Se crea una rampa de lento crecimiento. Si bien Artillery intentará llegar a las 20 requests/s, es evidente que no logrará conseguirlo.

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req1.png)

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req2.png)

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req3.png)

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req4.png)

Se puede observar que se recibe una request y el sistema crece rápidamente en latencia. A partir de la segunda request, el sistema ya comienza a fallar por timeout.

En cuanto al consumo de recurso, se puede observar que se utiliza el 100% de cpu (un núcleo), mientras que nginx prácticamente no utiliza cpu ya que el sistema falla rápidamente.

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/803f6c5f5097c1927bb56877893169f64cfebfeb/perf/results/single-node/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-res.png)

Dado que este endpoint falla rápidamente, no tiene sentido realizar distintos tipos de escenario como carga o spike.