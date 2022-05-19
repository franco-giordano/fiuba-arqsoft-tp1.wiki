> _1C FIUBA 2022 - Arquitectura de Software. Integrantes: Guido Botta, Franco Giordano, Julian Ventura._

La presente wiki presenta los resultados de las investigaciones para el primer trabajo practico de Arquitectura de Software.

# Metodologia

Dejamos algunos puntos a considerar sobre la forma en que se realizaron las pruebas de carga:

- Algunas pruebas se realizaron en distintas computadoras de distintos integrantes del equipo. Por ello, al comienzo de cada test, se indican las características de la PC donde se ejecutaron las pruebas.
- Todas las pruebas se realizaron sobre la misma computadora que corría los servicios. (es decir, docker-compose + artillery en la misma PC)
- Se dividió el análisis según cada endpoint, dado que cada uno presenta una naturaleza muy distinta.
- En todos los casos, las pruebas simularon múltiples usuarios siempre accediendo al mismo endpoint.
- En general, se realizaron pruebas breakpoint, load y spike, que ejemplificamos con una imagen a continuación:

![index](https://user-images.githubusercontent.com/31712363/169377386-228a79ed-a34e-4b40-b0c7-574cebbfaca1.jpg)

- El objetivo y flujo de trabajo en general, para un endpoint en particular, fue:

  - Encontrar puntos de quiebre y 'valores interesantes' con un breakpoint test.
  - Entender como el sistema reacciona ante cargas altas durante un largo periodo de tiempo, con un load test.
  - Entender si el sistema, ante una carga breve e intensa, puede recuperarse automáticamente y en cuanto tiempo, con un spike test.

---

# Tabla de Contenidos 

## Sección 1

#### Un Nodo

##### [Introducción y Arquitectura](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/An%C3%A1lisis-de-la-aplicaci%C3%B3n-NodeApp-sin-replicaci%C3%B3n)

##### [Un Nodo | ping](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/Un-Nodo-%7C-ping)

##### [Un Nodo | sync](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/Un-Nodo-%7C-sync)

##### [Un Nodo | async](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/Un-nodo-%7C-async)

##### [Un Nodo | heavy](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/Un-nodo-%7C-heavy)

#### Múltiples Nodos

##### [Introducción y Arquitectura](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/An%C3%A1lisis-de-la-aplicaci%C3%B3n-NodeApp-con-replicaci%C3%B3n)

##### [Múltiples Nodos | ping](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/M%C3%BAltiples-Nodos-%7C-ping)

##### [Múltiples Nodos | sync](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/M%C3%BAltiples-Nodos-%7C-sync)

##### [Múltiples Nodos | async](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/M%C3%BAltiples-Nodos-%7C-async)

##### [Múltiples Nodos | heavy](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/M%C3%BAltiples-Nodos-%7C-heavy)

#### Conclusiones

##### [Conclusiones](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/Conclusiones)

## Sección 2

##### [Análisis de Bbox](https://github.com/franco-giordano/fiuba-arqsoft-tp1/wiki/An%C3%A1lisis-de-Bbox)