# PROCESO DE ENSAMBLADO DE COMPONENTES
El camino que se ha seguido para el montaje del sistema autónomo es el que se ve en el diagrama 
 ![diagrama](https://github.com/Noelia-vera/TFG-Noelia-Fernandez-Talavera/blob/main/Im%C3%A1genes/Estuctura/Small/ensamblado.png)

# PROGRAMACIÓN DEL AGENTE AUTÓNOMO
De igual forma, su programación esta dividida en el módulo de información y el módulo de movimiento.
* El módulo de información son los sensores que reciben los datos y son leídos por una Arduino. Esta le manda la información a la Raspberry Pi que sube los datos a una BBD y los grafica en tiempo real en Grafana
* El módulo de movimiento lo controla un usuario a través de la Raspberry Pi, que le manda la información a otra Arduino que contiene las funciones de movimiento del agente autónomo.

![programación](https://github.com/Noelia-vera/TFG-Noelia-Fernandez-Talavera/blob/main/Im%C3%A1genes/Estuctura/Small/programaci%C3%B3n.png)

# ESTRUCTURA FINAL DEL AGENTE AUTÓNOMO
El autómata esta dividido en varios niveles de forma modular para poder insertar módulos en un futuro si fuera necesario
![Niveles del autómata](https://github.com/Noelia-vera/TFG-Noelia-Fernandez-Talavera/blob/main/Im%C3%A1genes/Robot/Real/niveles.PNG)

# FUNCIONAMIENTO DEL AGENTE AUTÓNOMO
De igual modo, el funcionamiento del sistema es el que se ve a continuación

![sistema](https://github.com/Noelia-vera/TFG-Noelia-Fernandez-Talavera/blob/main/Im%C3%A1genes/Estuctura/sistema.PNG)

* El camino en verde es el de la información
* El camino rojo es el del movimiento
* El camino azul y amarillo son los modos de movimiento que existen
