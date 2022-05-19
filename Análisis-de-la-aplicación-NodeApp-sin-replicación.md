A continuación comenzaremos una serie de estudios sobre la aplicación, sin utilizar replicación del servicio node.
El siguiente diagrama de Componentes y Conectores muestra una vista de la arquitectura de la aplicación en runtime, es decir, cómo los distintos procesos se comunican para resolver peticiones de los clientes.

<p align="center">
  <img src="https://user-images.githubusercontent.com/43799596/169158747-68670e0c-27d9-4a88-9a53-d8d598d2f331.png" />
</p>

Notar que contamos con una sola instancia (contenedor) de nuestra aplicacion Node, y que la interaccion entre Node y BBox no utiliza NGINX.

