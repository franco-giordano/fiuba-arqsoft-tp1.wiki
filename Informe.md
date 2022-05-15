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

PRUEBA2: 

<iframe width="560" height="315" src="https://www.youtube.com/embed/v_nhv6aY1Kg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


