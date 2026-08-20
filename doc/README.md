
# HiLeS (High Level Specification)

HiLeS es una metodología de diseño basada en una especificación gráfica de alto nivel que permite describir y modelar de forma sencilla el comportamiento de sistemas complejos sin limitar su construcción posterior (implementación).

A diferencia de otros modelos gráficos como SDL o UML, que requieren diagramas separados para representar el flujo de datos y el flujo de control, HiLeS unifica ambos flujos dentro de un mismo diagrama. Esto facilita una comprensión integral del funcionamiento del sistema y permite mitigar la complejidad jerárquicamente en bloques más simples.

-----

## Características Principales

  * **Modelado Concurrente Natural**: Mientras que metodologías tradicionales utilizan Máquinas de Estados Finitos (FSM) que limitan o complican la representación de procesos simultáneos, HiLeS emplea una Red de Petri (RdP) modificada para gestionar el flujo de control de manera concurrente y natural.
  * **Integración de Flujos**: Coexisten en un mismo entorno el flujo de datos y el de control, con la capacidad añadida de intercambiar datos booleanos y sincronizar ambos bloques mediante nodos específicos.
  * **Versatilidad de Implementación**: Al ser una especificación independiente de la arquitectura final, a partir de un mismo modelo se pueden derivar múltiples implementaciones según costos, potencia o velocidad, tales como código en Java para computadores personales o descripciones en VHDL para FPGAs.
  * **Soporte Multidominio**: Es un marco idóneo para modelar Sistemas Micro-Electro-Mecánicos (MEMS), sistemas de tiempo real y sistemas distribuidos.

-----

## Componentes del Modelo

El lenguaje gráfico de HiLeS se define a través de la interacción de tres tipos de conexiones orientadas y diversos nodos especializados:

### Tipos de Flechas

  * **Flecha de Token** (Línea punteada, flecha hueca): Transmite tokens discretos de la Red de Petri que representan eventos y no contienen datos intrínsecos.
  * **Flecha de Datos** (Línea continua, flecha rellena): Transporta información continua en el tiempo. Se etiqueta con una "b" si es de naturaleza booleana o con una "t" si representa magnitudes de tiempo.
  * **Flecha de Canal** (Línea continua, flecha hueca): Conduce paquetes de información discretos en el tiempo, simulando transmisiones de red en sistemas distribuidos.

### Nodos del Sistema

  * **Lugares y Transiciones**: Elementos puros de la Red de Petri donde se gestionan los tokens. En HiLeS, de los lugares pueden emerger datos booleanos (verdadero si contienen tokens) y a las transiciones les pueden ingresar datos que condicionen o temporicen su disparo.
  * **Ecuación**: Nodo exclusivo del flujo de datos (representado por un óvalo) restringido únicamente a la entrada y salida de flechas de datos para resolver operaciones lógicas o matemáticas.
  * **Sampled & Hold**: Nodos de interfaz que integran y desintegran flujos continuos y discretos. *Sampled* realiza un muestreo de los datos ante un evento y genera un paquete por un canal. *Hold* recibe el paquete, congela la información para volverla continua y despacha un token de control.
  * **Bloque**: Estructuras que facilitan la construcción jerárquica modular y las transmisiones de datos en formato broadcast, respectivamente.


