<details>
  <summary>Características de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una Notebook de las siguientes características:
  - Intel i7-8550U, 4 cores, 2 threads/core
  - 8gb RAM
  - Pop!_OS 22.04
</details>

Este endpoint simplemente responde con la cadena "Pong" ante cualquier request, sin hacer uso de ningún servicio externo como bbox. 

### Escenario: Breakpoint

Analizaremos primero este endpoint para descubrir las limitaciones del sistema. Al tomar un endpoint tan simple como este esperamos que sus resultados sirvan como una 'referencia máxima' para el resto de los endpoints: evidentemente /ping tendrá mucho mejor performance que /sync, /async y /heavy.

Comenzamos con un breakpoint test para encontrar el punto de quiebre del mismo, teniendo una configuracion como la siguiente:
```yaml
phases:
  - name: Ramp
    duration: 250 # seconds
    arrivalRate: 10
    rampTo: 1000
```

Recordar que el plan no será alcanzar los 1000 usuarios, sino cortar el test cuando se evidencien las fallas en el sistema. Luego de ejecuutar una prueba durante 3 minutos aproximadamente, encontramos el punto:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/breakpoint/ping/req-state.png?raw=true)

Vemos primero que el servicio comienza a degradarse (empeorar su latencia) aproximadamente a las 23:10:15. Esto significa que **/ping podrá responder a las peticiones normalmente (latencia menor a 20ms) siempre y cuando tengamos menos de ~350 requests/s**.

Pasado este punto el sistema seguirá respondiendo con una latencia menor a 500ms para un p95. Vemos luego que a las 23:11:15 la latencia comienza a aumentar considerablemente, lanzando sus primeros errores segundos despues.

Este segundo punto será a los **~550 requests/s**, donde definiremos el **punto de quiebre del endpoint ping**. 

### Escenario: Load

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
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/req-state.png?raw=true)

Observamos algunas características interesantes:

- El servicio no lanzó errores, confirmando que si mantenemos menos de ~550rps podremos completar (eventualmente) nuestras peticiones con exito.
- La latencia vario durante la prueba, pero de forma periódica y en disminución.
- La latencia se estabiliza pasadas las 23:59:00, sugiriendo que podrá continuar soportando normalmente esta carga de forma indefinida.
- Una vez estabilizada, la latencia ronda los 100ms p50, y 400ms p95.

Siendo que el sistema operativo asigna dinámicamente los recursos a los contenedores, atribuiremos a este ajuste como el causante de los patrones "sinusoidales" de la latencia. Viendo los recursos usados por el sistema:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/load/ping/resources.png?raw=true)

Notamos que el Nodo 1 (nuestra aplicacion) consume cada vez mas memoria RAM hasta estabilizarse en ~70MiB.

Habiendo estudiado el punto de quiebre y la latencia para cargas prolongadas, probaremos ahora con cargas breves pero intensas.

### Escenario: Spike

Sabemos que el servicio de ping se degrada pasados los 350rps y rompe pasados los 550rps. Para testearlo con cargas breves, usaremos un test como el siguiente:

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

De esta forma, tendremos un breve pico de 500rps, un breve pico de 650rps, y un largo pico de 650rps, todos separados por cooldowns de 300rps. A continuacion, los resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/ping/scenarios.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/ping/rps.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/ping/latency.png?raw=true)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/main/perf/results/single-node/spike/ping/req-state.png?raw=true)

_Nota: Graphite reporta incorrectamente los errores entre los puntos A y B, y pasado el punto C. En estos intervalos Artillery informa que no hubo ningún error, pero Graphite arrastra el ultimo valor no nulo. Asi, los únicos errores fueron durante ambos picos de 650rps._

Vemos algunos puntos interesantes:

- Con un breve pico de 500rps el servicio se degrada, no lanza errores, pero se recupera rápidamente.
- Con 650rps obtenemos los primeros errores, pero tambien se recupera rápidamente.
- Finalmente, con un largo pico de 650rps, obtenemos un gran porcentaje de errores pero el sistema se recupera a la brevedad.

Estudiamos asi el comportamiento del endpoint ping bajo distintas cargas y escenarios, utilizando siempre un unico nodo. Continuaremos con el análisis del endpoint /sync, y compararemos los resultados con distintas configuraciones de hardware mas adelante.
