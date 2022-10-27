La herramienta de ruteo de Coordinadora permite hallar el orden en que un vehículo debe visitar un conjunto de paradas previamente asignadas respetando un conjunto de restricciones y minimizando una función de costo. Es decir, este problema solo consiste en la secuenciación de paradas y no la asignación de paradas de los vehículos. En términos de la literatura especializada en ruteo de vehículos este problema se pude definir como un problema del agente viajero enriquecido (Rich TSP por sus siglas en ingles), debido a la cantidad de restricciones y parámetros que debe considerar. En [01.1 Problema de Optimización](01.1-Problema-Optimizacion) se encuentra la explicación detallada de las restricciones, parámetros y función objetivo del problema.

La herramienta de ruteo está compuesta por un módulo de optimización y un módulo receptor.
* El módulo de optimización es donde se aloja el algoritmo de ruteo, un algoritmo basado en métodos matemáticos que busca la solución para la ruta solicitada. El módulo recibe un archivo de entrada en formato json, llamado instancia, que contiene la información correspondiente a la ruta que se va a optimizar según una configuración definida. Esta instancia es procesada por el módulo y se devuelve un archivo de salida en formato json igualmente con la ruta optimizada. 
* El módulo receptor se encarga de hacer las validaciones sobre las peticiones y la información que llega a la herramienta, antes de que entren al proceso de optimización. Igualmente, se encarga de comunicar la salida de la herramienta de acuerdo con la solución entregada por el módulo de optimización. 

La herramienta de ruteo cuenta con tres opciones de ejecución:
1. Optimización: se usa cuando se va a calcular una ruta nueva.
2. Reoptimización "best insertion" (BI): se usa cuando se necesita determinar el orden de una nueva parada, pero se quiere respetar la secuencia de la ruta que se tenga ya definida. En ese caso, se va buscar la mejor inserción de esas paradas en la ruta definida. En la instancia se debe dar el orden que se tiene planeado y cuáles paradas ya fueron visitadas.
3. Reoptimización "re-routing" (RR): se usa cuando se necesita recalcular el orden de una ruta que está en proceso o activa. En la instancia se debe indicar cuál parada se debe tomar como el nuevo origen y cuáles paradas ya fueron visitadas.

Cada vez que se quiera ejecutar el ruteo en cualquiera de estas tres configuraciones, es necesario enviar la instancia al módulo de optimización, este 
recibe un archivo de entrada y devuelve un archivo de salida por cada ruta, la cual está asociada a un equipo (junto con un vehículo) y un conjunto de visitas que este debe realizar.


Estos archivos tienen una información y un formato establecido, descrito en [Documentación Herramienta de Ruteo](https://github.com/isabelCGcoordi/cm-ruteo-optimizador/wiki)









Para hablar de la herramienta de ruteo, hay algunos conceptos claves que deben tenerse claros, los cuales se encuentran en la sección [10 Diccionario](10-Diccionario)


El siguiente diagrama muestra un esquema general del funcionamiento descrito anteriormente:
<p align="center">
  <img src="https://user-images.githubusercontent.com/108532045/198063589-09a238c5-c1a3-4905-a863-f09aa535b5b3.png" width="700">
</p>




Agregar enlaces a diagramas (impact mapping, user story map, diagramas, etc)


| See [description](arc42-template-EN#system-scope-and-context) |

***
| ^ [index](https://github.com/coordinadora-mercantil/cm-rutero/wiki) | [02 Diagrama Tecnico Detallado](02-Diagrama-Tecnico-Detallado)  > |

