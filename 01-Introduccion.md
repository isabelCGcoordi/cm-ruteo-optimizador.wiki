La herramienta de ruteo de Coordinadora permite hallar el orden en que un vehículo debe visitar un conjunto de paradas previamente asignadas respetando un conjunto de restricciones y minimizando una función de costo. Es decir, este problema solo consiste en la secuenciación de paradas y no la asignación de paradas de los vehículos. En términos de la literatura especializada en ruteo de vehículos este problema se pude definir como un problema del agente viajero enriquecido (Rich TSP por sus siglas en ingles), debido a la cantidad de restricciones y parámetros que debe considerar. En [01.1 Problema de Optimización](01.1-Problema-Optimizacion) se encuentran la explicación detallada de las restricciones, parámetros y función objetivo del problema.




Está diseñada para solucionar un problema de ruteo de vehículos conocido como “Travelling Salesman Problem” (TSP) enriquecido, donde se tienen decisiones de secuenciación,



se tiene certeza completa de los servicios que finalmente atenderá el equipo, por lo tanto, es necesario realizar la secuenciación definitiva. E

Se toman decisiones sobre la secuencia del equipo nominal y de los equipos de apoyo en caso
de aplicar.
La función objetivo, al igual que en el PR1, es minimizar el costo total. Sin embargo, los
componentes del costo total en el PR2 son distintos.
En el caso del PR2, se pudo identificar que el costo total consiste en:
Un costo debido a la distancia recorrida por un equipo.
Un costo asociado al tiempo de espera de los equipos.
Un costo por las horas extra trabajadas por cada equipo.
Teniendo en cuenta estos componentes, la función objetivo puede representarse de la siguiente
forma:
Costo total = distancia recorrida x costo unidad de distancia
+ tiempo de espera x costo tiempo espera + horas extra x costo hora extra
Las restricciones que se tienen durante el PR2, es decir, las condiciones que hay que tener en
cuenta al momento de tomar las decisiones, incluyen:
Ventanas de tiempo
Turno de trabajo
Recolección de dinero
Acceso a zonas
Clientes prioritarios
Depósitos de origen y fin


 , es decir, poder determinar la ruta que debe realizar un equipo buscando optimizar el costo de esta. Cuando hablamos de determinar una ruta, nos referimos a definir una secuencia, o sea, el orden en que un equipo debe realizar las entregas y recogidas que le corresponden, pero sin entrar a detallar cuál es el camino o trayecto a seguir por el vehículo.

Para hablar de la herramienta de ruteo, hay algunos conceptos claves que deben tenerse claros, los cuales se encuentran en la sección [10 Diccionario](10-Diccionario)

El proyecto de ruteo tiene dos frentes de trabajo principales: la herramienta de ruteo, compuesta por un módulo de optimización y un módulo receptor, y el módulo gestor de ruteo.
* El módulo de optimización es donde se aloja el algoritmo de ruteo, un algoritmo basado en métodos matemáticos que busca la solución para la ruta solicitada. El módulo recibe un archivo de entrada en formato json, llamado instancia, que contiene la información correspondiente a la ruta que se va a optimizar según una configuración definida. Esta instancia es procesada por el módulo y se devuelve un archivo de salida en formato json igualmente con la ruta optimizada. 
* El módulo receptor se encarga de hacer las validaciones sobre las peticiones y la información que llega a la herramienta, antes de que entren al proceso de optimización. Igualmente, se encarga de comunicar la salida de la herramienta de acuerdo con la solución entregada por el módulo de optimización. 
* El módulo gestor funciona como el intermediario entre la herramienta y las diferentes APIs que consumen el servicio de ruteo. Este módulo es el encargado de consolidar desde distintas fuentes los datos de entrada necesarios para el ruteo, transformarlos y ajustarlos al formato requerido para construir el archivo de entrada y enviarlo a la herramienta. Así mismo, es el que recibe el archivo de salida para procesarlo y poner la solución disponible para el consumo de los diferentes flujos/aplicativos. El detalle del funcionamiento de este módulo se encuentra en [01.3 Módulo gestor](01.3-Modulo-Gestor).

El siguiente diagrama muestra un esquema general del funcionamiento descrito anteriormente:

<p align="center">
  <img src="https://user-images.githubusercontent.com/108532045/198063589-09a238c5-c1a3-4905-a863-f09aa535b5b3.png" width="700">
</p>

Para cada ruta que se desee calcular, la cual está asociada a un equipo (junto con un vehículo) y un conjunto de visitas que este debe realizar, se tiene que construir un archivo de entrada independiente, pues el módulo de optimización devuelve un archivo de salida por cada ruta. Estos archivos tienen una información y un formato establecido, descrito en [Documentación Herramienta de Ruteo](https://github.com/isabelCGcoordi/cm-ruteo-optimizador/wiki)

La herramienta de ruteo está diseñada para ser usada en distintos momentos de la operación y desde distintos flujos, de acuerdo con esos escenarios hay tres opciones de ejecución:
1. Optimización: se usa cuando se va a calcular una ruta nueva. Se puede dar por ejemplo cuando el coordinador de plataforma termina el proceso de autorización de la carga de trabajo de un equipo y se quiere calcular su ruta para salir a la calle. 
2. Reoptimización "best insertion" (BI): se usa cuando se necesita determinar el orden de una nueva visita dentro de una ruta que está en proceso o activa. Se puede dar por ejemplo cuando el equipo ya está en la calle y le asignan una nueva recogida.
3. Reoptimización "re-routing" (RR): se usa cuando se necesita recalcular el orden de una ruta que está en proceso o activa. Se puede dar por ejemplo cuando el equipo está en la calle y por alguna situación, la ruta planeada ya no será posible ejecutarla por falta de tiempo, entonces es necesario cambiar la planeación de esta. 

La opción en que se ejecuta el ruteo se indica a la herramienta en el archivo de entrada por medio del objeto "ParametrosProblema" en los atributos "reoptimizacion" y "tipoReoptimizacion". Cada vez que se quiera ejecutar el ruteo en cualquiera de estas tres configuraciones, es necesario construir un nuevo archivo de entrada con la información de las visitas que van a estar implicadas.

La solución entregada por la herramienta de ruteo puede ser consultada por diferentes flujos, ya sea para análisis o visualización de esta. El módulo gestor se encarga de transformar la solución entregada por la herramienta para que esto sea posible. Un ejemplo de uno de los principales consumidores del ruteo, es la aplicación movil Goo, acá el orden en que se muestran inicialmente las tarjetas corresponde a la solución dada por la herramienta de ruteo. Otro aplicativo donde puede visualizarse el ruteo, es Sigoo Recogidas y Entregas. 


Agregar enlaces a diagramas (impact mapping, user story map, diagramas, etc)


| See [description](arc42-template-EN#system-scope-and-context) |

***
| ^ [index](https://github.com/coordinadora-mercantil/cm-rutero/wiki) | [02 Diagrama Tecnico Detallado](02-Diagrama-Tecnico-Detallado)  > |

