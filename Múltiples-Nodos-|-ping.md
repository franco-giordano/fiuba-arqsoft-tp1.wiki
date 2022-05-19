<details>
  <summary>Características de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una Notebook de las siguientes características:
  - Intel i7-8550U, 4 cores, 2 threads/core
  - 8gb RAM
  - Pop!_OS 22.04
</details>

Este endpoint simplemente responde con la cadena "Pong" ante cualquier request, sin hacer uso de ningún servicio externo como bbox. Probaremos ahora su respuesta ante múltiples cargas pero teniendo 3 nodos a disposición.

### Escenario: Breakpoint

Comenzamos con un breakpoint test para encontrar el punto de quiebre del mismo, teniendo una configuracion idéntica a la que usamos antes:

```yaml
phases:
  - name: Ramp
    duration: 250 # seconds
    arrivalRate: 10
    rampTo: 1000
```

Luego de ejecutar una prueba durante 3 minutos aproximadamente, encontramos el punto:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/req-state.png?raw=true)

Aqui es cuando nos llevamos una sorpresa: tenemos _casi_ el mismo punto de quiebre que con un solo nodo! Previamente logramos alcanzar ~600rps, mientras que ahora alcanzamos ~650rps. Lo esperable seria que, aproximadamente, se triplique su capacidad máxima pero no parece ser el caso.

Para confirmar, estudiamos el uso de recursos de los nodos y nginx:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/resources-nodes.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/breakpoint/ping/resources-nginx.png?raw=true)

Vemos que ningún contenedor alcanzo el 100% de uso por su cuenta. De todas formas, durante las pruebas, el ordenador alcanzo un 100% de uso en todos sus núcleos, por lo que podría ser la misma computadora el cuello de botella. Podríamos descartar esta hipótesis realizando las pruebas con un servidor remoto, lo cual sugerimos como trabajo a futuro.

Si bien el endpoint parece mantener un punto de quiebre muy similar la caso de un solo nodo, puede llegar a presentar otras características para otras cargas. Lo analizaremos a continuacion.

### Escenario: Load

Probaremos ahora el comportamiento del endpoint cuando mantenemos una carga alta pero constante. Para ello, usaremos una configuracion como la que ya usamos con anterioridad:

```yaml
- name: Slow Ramp
  duration: 45   # seconds
  arrivalRate: 10
  rampTo: 450
- name: Plain Line
  duration: 600  # seconds
  arrivalRate: 450 # rps
```

A continuacion los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/ping/req-state.png?raw=true)

Encontramos las primeras diferencias:

- En un nodo teníamos un patrón cíclico descendente. Aqui, en multinodo, tenemos algunos picos pero que parecen estabilizarse al final.
- Antes, los picos máximos rondaban los 6-8 segundos de latencia. Aqui tenemos picos de 2-3 segundos de latencia. Asi, reducimos la latencia para extensas cargas en un tercio.

Para confirmar que estamos haciendo uso de todos los nodos de nuestra app, vemos los recursos usados por el sistema:
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/load/ping/resources-node.png?raw=true)

Notamos tambien que, con un nodo, el mismo utilizaba un 30% del CPU durante la prueba. Teniendo ahora 3 nodos cada uno utiliza solo un 10% del CPU. El uso de memoria se mantiene similar.

### Escenario: Spike

Finalmente, para testearlo con cargas breves, usaremos el mismo test que con un nodo:

```yaml
- name: Slow Ramp
  duration: 10    # seconds
  arrivalRate: 1
  rampTo: 300
- name: Plain Line
  duration: 45
  arrivalRate: 300
- name: Soft Spike
  duration: 5     # seconds
  arrivalRate: 300
  rampTo: 500
- name: Soft Spike Plateau
  duration: 25
  arrivalRate: 500
- name: Cooldown 1
  duration: 100
  arrivalRate: 300
- name: Strong Spike
  duration: 5     # seconds
  arrivalRate: 300
  rampTo: 650
- name: Strong Spike Plateau
  duration: 25
  arrivalRate: 650
- name: Cooldown 2
  duration: 70
  arrivalRate: 300
- name: Strong Long Spike
  duration: 5     # seconds
  arrivalRate: 300
  rampTo: 650
- name: Strong Long Spike Plateau
  duration: 60
  arrivalRate: 650
- name: Cooldown 3
  duration: 100
  arrivalRate: 300
```

A continuación, los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/spike/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/spike/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/spike/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/multinode/spike/ping/req-state.png?raw=true)

_Nota: Graphite reporta incorrectamente los errores... no hay mas errores pasada la marca azul en ~23:12:30._

Vemos algunos puntos interesantes:
- Mejora la latencia: con un nodo teníamos latencias de 6, 8 y 10 segundos para cada pico. Aqui tenemos solo ~100ms, 3 segundos y 10 segundos.
- Menos errores globalmente: con un nodo ya teníamos errores al segundo pico. Aqui solamente tenemos errores en el ultimo caso. 
- Menor pico de errores: con un nodo, en el ultimo pico, llegamos hasta los ~4.5k errores durante 10 segundos. Ahora tenemos solamente 850 errores en 10 segundos.

Concluimos entonces que, si bien a primera vista no pareció cambiar mucho la performance del endpoint, tenemos unas importantes mejoras de latencia y respuesta luego de analizar tests mas exhaustivos.