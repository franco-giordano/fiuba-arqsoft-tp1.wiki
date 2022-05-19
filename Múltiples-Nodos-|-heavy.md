<details>
  <summary>Caracteristicas de la PC</summary>
  
  Las pruebas a continuacion se realizaron con una computadora de las siguientes caracteristicas:
  - Intel i7-8700, 6 cores, 2 threads/core
  - 16gb RAM
  - Linux Mint 20.1
</details>

### Escenario: Heavy

Al igual que en el caso de único nodo, se espera que este endpoint aguante poca carga. Al instanciar 3 nodos de node, se espera que soporte al menos 3 veces más carga que en nodo único. La configuración utilizada es la misma que en el primer caso:

```yaml
phases:
  - name: Slow Ramp # used by slow endpoints
    duration: 300   # seconds
    arrivalRate: 1
    rampTo: 20
```

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req1.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req2.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req3.png)
![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-req4.png)

Se puede observar que, al igual que en el caso de único nodo, el servicio rompe rápidamente. En este caso, logró completar 4 requests de manera exitosa y luego no pudo continuar, generando errores en cada uno de los pedidos siguientes.

A continuación, se muestran las métricas de recursos:

![](https://github.com/franco-giordano/fiuba-arqsoft-tp1/blob/0cf0323e9a786a9185ecee8d39fc1b89b9aaa06c/perf/results/multinode/breakpoint/heavy/heavy%20breakpoint/breakpoint-heavy-res.png)

En este caso se puede observar un 100% de uso de cpu en los 3 nodos. Esto muestra que los 3 nodos están efectivamente procesando la request. Aún así, con 3 nodos no es capaz de procesar continuamente pedidos.

Al igual que en el anterior caso, no se procederá a realizar distintos escenarios dado que no tiene sentido para este endpoint.