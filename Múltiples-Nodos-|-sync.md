# COMPLETAR
<details>
  <summary>Caracteristicas de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una Notebook de las siguientes caracteristicas:
  - Intel i7-8550U, 4 cores, 2 threads/core
  - 8gb RAM
  - Pop!_OS 22.04
</details>

Este endpoint, ante una request, envia una peticion a `http://bbox:9091` y devuelve su resultado. De pruebas anteriores se dedujo que el puerto `9091` corresponde al servicio de espera sincronico de bbox, por lo que se adopto esta nomenclatura para nuestra aplicacion en Node.JS.

Si bien podriamos probar su performance al contar con multiples nodos, la realidad es que la misma no deberia cambiar para nada pues seguimos teniendo a bbox como un solo nodo. 

### Escenario: Breakpoint

Al igual que antes, comenzaremos con una carga lineal incremental para determinar el punto de quiebre del sistema. Siendo un endpoint mas sensible, incrementaremos la carga mas suavemente:
```yaml
- name: Slow Ramp
  duration: 300   # seconds
  arrivalRate: 1
  rampTo: 100
```

Vemos ahora los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/sync/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/sync/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/sync/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/sync/req-state.png?raw=true)

Viendo el grafico de Requests por Segundo resulta evidente que **el endpoint soportara hasta 6.5-7 rps aproximadamente**. Luego de unos segundos de mantener este throughput comenzamos a tener los primeros errores, sin señales de recuperacion.

Vemos ademas que **en condiciones normales (<6 rps) nuestro endpoint /sync dara 1.47 segundos de latencia** como mediana, lo cual esta claramente relacionado con los timeouts de bbox.

Estudiaremos ahora el comportamiento antes cargas de larga duracion.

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

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/sync/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/sync/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/sync/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/sync/req-state.png?raw=true)

Por lo que concluimos:
- Salvo por un pequeño estres al comienzo, el endpoint soporta sin problemas una carga de 6rps por largos periodos de tiempo.
- En cuanto alcanzamos 7rps, las requests se comienzan a acumular, la latencia comienza a subir y eventualmente lanza errores sin señales de recuperacion.
- No parece haber un punto donde el sistema degrade su servicio pero continue atendiendo sin errores, como si pasaba en /ping.

### Escenario: Spike

Finalmente, probaremos si el endpoint puede recuperarse ante cargas breves e intensas. Para ello usaremos una configuracion del estilo:
```yaml
- name: Plain Line
duration: 45
arrivalRate: 3
- name: Soft Spike
duration: 5     # seconds
arrivalRate: 3
rampTo: 7
- name: Soft Spike Plateau
duration: 25
arrivalRate: 7
- name: Cooldown 1
duration: 100
arrivalRate: 3
- name: Strong Spike
duration: 5     # seconds
arrivalRate: 3
rampTo: 14
- name: Strong Spike Plateau
duration: 25
arrivalRate: 14
- name: Cooldown 2
duration: 140
arrivalRate: 3
- name: Strong Long Spike
duration: 5     # seconds
arrivalRate: 3
rampTo: 14
- name: Strong Long Spike Plateau
duration: 60
arrivalRate: 14
- name: Cooldown 3
duration: 100
arrivalRate: 3
- name: Cooldown 4
duration: 60
arrivalRate: 2
```

Vemos una configuracion similar al que teniamos en ping: un primer spike breve de 7rps, un segundo spike breve de 14rps, y un ultimo mas largo de 14rps. Notar que tendremos dos cooldowns al final, uno de 3rps y otro de 2rps, que resultan evidentes cuando vemos los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/sync/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/sync/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/sync/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/sync/req-state.png?raw=true)

Descubrimos que:
- El sistema soporta breves picos de 7rps sin problemas.
- El sistema no soporta breves picos (25 seg) de 14rps, pero luego de ~1 segundo de terminar el pico vuelve a recuperarse.
- El sistema no soporta largos picos (60 seg) de 14rps, y no parece recuperarse durante 100 segundos de cooldown de 3rps. Recien cuando bajamos a 2rps se estabiliza.

Con esta informacion concluimos que sync podra soportar breves picos de carga, pero que puede quedar en un estado irrecuperable si resultan ser cargas de largas duracion.
