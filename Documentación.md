**Introducción**

En el ámbito de los sistemas operativos, la interacción entre el software y el hardware se habilita mediante una arquitectura de capas que incluye controladores de dispositivos (drivers), bibliotecas de enlace, y aplicaciones de usuario. Esta estructura modular permite que el sistema operativo abstraiga las particularidades del hardware físico y proporcione interfaces estandarizadas para su control. El desarrollo de drivers personalizados es clave cuando se trata de habilitar dispositivos diseñados a medida, lo cual requiere conocer el modelo de ejecución del kernel, el manejo de interrupciones, operaciones de entrada/salida (I/O), y la gestión de recursos del sistema.

Otro componente central en los sistemas modernos es el procesamiento distribuido, que busca dividir tareas computacionales entre múltiples nodos o procesadores con el fin de mejorar el rendimiento, disponibilidad y escalabilidad. Tecnologías como OpenMPI permiten implementar paralelismo a nivel de procesos, favoreciendo la colaboración entre nodos que comparten una tarea común. En el contexto de este proyecto, la distribución del procesamiento es esencial para analizar grandes volúmenes de datos en menos tiempo. En cuanto a seguridad, la incorporación de algoritmos de cifrado garantiza la confidencialidad de los datos durante la transmisión y procesamiento. 

Este proyecto integra todas estas áreas mediante el desarrollo de un sistema completo que simula una “mano robótica” capaz de escribir sobre una superficie como un teclado la palabra con más apariciones de un texto, bajo las órdenes de un servidor central que coordina el procesamiento paralelo con 3 nodos. A través de una arquitectura en capas, el proyecto contempla el diseño físico del dispositivo, el desarrollo de un driver en C para su manejo desde el sistema operativo Linux, una biblioteca de funciones para la interacción desde el espacio de usuario, y una infraestructura cliente-servidor para el manejo y distribución de la información. En las siguientes secciones se detalla el diseño, implementación y resultados del proyecto, destacando su relevancia en la formación de ingenieros en computadores para resolver problemas complejos de sistemas concurrentes.




**Ambiente de desarrollo**

_Sistema Operativo y Hardware_
* SO: Linux
* Arquitectura: x86 64
* Kernel: Linux versión 5.x o superior, con soporte para la compilación e inserción de módulos personalizados
* Arduino: placa embebida compatible con Linux para el prototipo físico
* Servomotores: para simular la presión de teclas

_Lenguajes de programación_
* C: Utilizado para desarrollar el driver y la biblioteca que interactúa con él, cliente-servidor y nodos, algoritmos
* Python: script de traducción de binario a ascii

_Herramientas de compilación_
* Compilador: GCC (version minima recomendada: 9.4.0) y 
* Make: Herramienta para automatizar la compilación de los distintos módulos

_Control de versiones y documentación_
* GitHub: controlador de versiones 
* GitHub Wiki: Utilizado como espacio para la documentación externa

_Biblioteca_
* Tkinter: para script visualizar binario a ascii



**Detalles del diseño**

_Diagrama de bloques del sistema_

<img src="https://github.com/user-attachments/assets/b998974c-e95f-4dba-8b8a-c24e3a54ff93" width="800" />




_Lógica sistema distribuido_

La imagen muestra el flujo del sistema, primeramente un cliente envia al servidor un archivo de texto cifrado (con xor) , el servidor lo recibe y lo desencripta, luego cuenta la cantidad de palabras totales y lo divide en 3 fragmentos iguales, cada uno de estos se dirige a un nodo. El nodo por su parte cuenta con dos algoritmos, el preprocesado que se encarga de preparar el archivo de texto, eliminando caracteres especiales, números, mayúsculas, de forma que el texto quede con un formato "uniforme" para luego con un algoritmo de conteo hacer un mapeo de todas las palabras y la cantidad de repeticiones. Este proceso lo realizan los 3 modos en paralelo, pues estos son como miniservidores. Finalmente, los nodos envian el conteo individualizado al servidor, el cual sintetiza esto y elige la palabras más repetida para enviarla al driver.

<img src="https://github.com/user-attachments/assets/42bf9c3c-adb6-444a-aa71-382356387e51" width="1000" />



_Prototipo de hardware_

Una vez el driver recibe la palabra más repetida debe mostrarse de alguna forma en el hardware, la solución propuesta fue realizar una especie de pistón el cual con la ayuda del ángulo de un servomotor mueve un palito de madera que presionará una tecla. Esto se realiza dos veces, pues se pensó en utilizar código binario, de esa forma cada letra se puede representar con 8 bits y posteriormente con un script de python traducirse a ascii.
<img src="https://github.com/user-attachments/assets/71a6f476-1164-4c39-b5a5-218adaa34eb1" width="700" />


_Diseño de hardware realizado_

Se puede observar el hardware construido por los estudiantes y completamente funcional. Se debe recordar que son 2 estructuras de estas, una que presiona una tecla "0's" y otra que presiona "1's". Una vez se termina de escribir la palabra se enciende un led indicador. Las debidas conexiones son realizadad en protoboard.


<img src="https://github.com/user-attachments/assets/80b980e5-a40b-4dd9-a1a2-dbf21dc80edd" width="300" />



_Script de python_

Esta es la ventana que verá el usuario, se van colocando en tiempo real los 0's y 1's que van presionando los pistones y a la vez se ve la traducción y finalmente la palabra que más se repite en el texto.

<img src="https://github.com/user-attachments/assets/7ad59749-aa06-4b38-a6de-477ba1e0ae62" width="400" /> 








