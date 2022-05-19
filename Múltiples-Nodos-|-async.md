<details>
  <summary>Características de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una computadora de las siguientes características:
  - Intel i7-8700, 6 cores, 2 threads/core
  - 16gb RAM
  - Linux Mint 20.1
</details>

Se analizará el mismo endpoint async, pero con 3 nodos de node. Para este caso no se espera un cambio en ninguno de los escenarios, ya que se da por supuesto que el cuello de botella está siendo generado en Bbox. Aún así, se pondrá a prueba los distintos escenarios.

### Escenario: Breakpoint

Se utilizará el mismo archivo de configuración para el escenario:

```yaml
phases:
  - name: Ramp
    duration: 400   # seconds
    arrivalRate: 10
    rampTo: 1100
```

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/async/async%20breakpoint/breakpoint-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/async/async%20breakpoint/breakpoint-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/async/async%20breakpoint/breakpoint-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/async/async%20breakpoint/breakpoint-async-req4.png)

Se puede observar que el comportamiento es muy similar a lo visto en nodo único. Esto era esperado, y si bien hay ciertas diferencias muy pequeñas con respecto al de nodo único, se cree que no tiene que ver con tener múltiples instancias de node, sino que son pequeñas fluctuaciones particulares de la corrida.

### Escenario: Load

Por la similitud del escenario breakpoint, se tomó el mismo escenario para el de carga:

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

Resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-req4.png)

Al igual que en el anterior escenario, el comportamiento es muy similar al de nodo único. No parece haber diferencias en este escenario.

Se puede analiar si el comportamiento cambia en cuanto al uso de recursos:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-res.png)

Se puede notar un decrecimiento en el uso de cpu y un crecimiento en el uso de memoria, al igual que en el caso de nodo único. Lo que si se puede observar es un menor porcentaje en el pico máximo gracias a la distribución de carga. Lo mismo ocurre con el uso de la memoria.

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/3f57b3f9464c81908a629903fa9b5b31bbb1e9b1/perf/results/multinode/load/async/async%20load/load-async-res2.png)

Donde sí se ve un cambio es en el uso de recursos de nginx, donde no se observa ese comportamiento oscilante como en el anterior caso.

Por lo tanto, se puede concluir que en este escenario el comportamiento es el mismo, pero el uso de recursos cambia, ya que se distribuye la carga.

### Escenario: Spike

Por la similitud del escenario breakpoint, se tomó el mismo escenario para el de spike:

```yaml
phases:
  - name: Ramp
    duration: 60   # seconds
    arrivalRate: 1
    rampTo: 300
  - name: RampSpike
    duration: 20
    arrivalRate: 300
    rampTo: 600
  - name: Spike
    duration: 30
    arrivalRate: 600
  - name: Ramp
    duration: 10
    arrivalRate: 500
  - name: Ramp
    duration: 10
    arrivalRate: 400
  - name: Plain
    duration: 180
    arrivalRate: 300
  - name: RampSpike
    duration: 20
    arrivalRate: 300
    rampTo: 800
  - name: Spike
    duration: 30
    arrivalRate: 800
  - name: Ramp
    duration: 10
    arrivalRate: 600
  - name: Ramp
    duration: 10
    arrivalRate: 400
  - name: Plain
    duration: 240
    arrivalRate: 300
```
Resultados:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/e3b0d06b521638bab497a897385d7ed0d63831a7/perf/results/multinode/spike/async/async%20spike/spike-async-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/e3b0d06b521638bab497a897385d7ed0d63831a7/perf/results/multinode/spike/async/async%20spike/spike-async-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/e3b0d06b521638bab497a897385d7ed0d63831a7/perf/results/multinode/spike/async/async%20spike/spike-async-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/e3b0d06b521638bab497a897385d7ed0d63831a7/perf/results/multinode/spike/async/async%20spike/spike-async-req4.png)

Al igual que los casos anteriores, se puede observar el mismo comportamiento que en nodo único, sin ningún cambio relevante.

En cuanto al consumo de recursos, si bien no se realizó un análisis en el caso de nodo único ya que no se observó nada que pareciera de importancia, el comportamiento es similar en cada uno de los nodos.