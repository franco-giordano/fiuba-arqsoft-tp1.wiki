
<details>
  <summary>Características de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una Notebook de las siguientes características:
  - Intel i7-8550U, 4 cores, 2 threads/core
  - 8gb RAM
  - Pop!_OS 22.04
</details>

Este endpoint, ante una request, envia una petición a `http://bbox:9091` y devuelve su resultado. De pruebas anteriores se dedujo que el puerto `9091` corresponde al servicio de espera sincrónico de bbox, por lo que se adopto esta nomenclatura para nuestra aplicacion en Node.JS.

Si bien podríamos probar su performance al contar con múltiples nodos, la realidad es que la misma no deberia cambiar para nada pues seguimos teniendo a bbox como un solo nodo. Por ello, haremos solo tests de breakpoint y load para confirmar que los cambios no son significativos. Realizar estos tests nos sirven para confirmar que, en el endpoint sync, el cuello de botella no es nuestra aplicacion sino bbox.

### Escenario: Breakpoint

Al igual que antes, comenzaremos con una carga lineal incremental para determinar el punto de quiebre del sistema. Siendo un endpoint mas sensible, incrementaremos la carga mas suavemente:
```yaml
- name: Slow Ramp
  duration: 300   # seconds
  arrivalRate: 1
  rampTo: 100
```

Vemos ahora los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/sync/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/sync/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/sync/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/sync/req-state.png?raw=true)

Viendo el grafico de Requests por Segundo resulta evidente que **el endpoint soportara hasta 6.5-7 rps aproximadamente**, lo cual coincide con las pruebas en un nodo. De esta forma, confirmamos que el punto de quiebre no cambia.

Para estar seguros haremos un load test para estudiar el comportamiento durante pruebas mas extensas.

### Escenario: Load

A fin de testear el umbral de 6-7 rps, diseñaremos un test como el siguiente:
```yaml
- name: Slow Ramp
  duration: 45   # seconds
  arrivalRate: 1
  rampTo: 6
- name: Plain Line
  duration: 100
  arrivalRate: 6 # Artillery no acepta numeros decimales (ej. 6.5)
- name: Heavy Plain Line
  duration: 600
  arrivalRate: 7
```

Obtenemos los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/sync/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/sync/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/sync/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/sync/req-state.png?raw=true)

Terminamos de confirmar lo que sospechábamos: la performance de sync no se ve afectada al escalar nuestra aplicacion horizontalmente. Por lo tanto, el cuello de botella será bbox.

