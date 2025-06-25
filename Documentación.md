**Introducción**

En el ámbito de los sistemas operativos, la interacción entre el software y el hardware se habilita mediante una arquitectura de capas que incluye controladores de dispositivos (drivers), bibliotecas de enlace, y aplicaciones de usuario. Esta estructura modular permite que el sistema operativo abstraiga las particularidades del hardware físico y proporcione interfaces estandarizadas para su control. El desarrollo de drivers personalizados es clave cuando se trata de habilitar dispositivos diseñados a medida, lo cual requiere conocer el modelo de ejecución del kernel, el manejo de interrupciones, operaciones de entrada/salida (I/O), y la gestión de recursos del sistema.

Otro componente central en los sistemas modernos es el procesamiento distribuido, que busca dividir tareas computacionales entre múltiples nodos o procesadores con el fin de mejorar el rendimiento, disponibilidad y escalabilidad. Tecnologías como OpenMPI permiten implementar paralelismo a nivel de procesos, favoreciendo la colaboración entre nodos que comparten una tarea común. En el contexto de este proyecto, la distribución del procesamiento es esencial para analizar grandes volúmenes de datos en menos tiempo. En cuanto a seguridad, la incorporación de algoritmos de cifrado garantiza la confidencialidad de los datos durante la transmisión y procesamiento. 

Este proyecto integra todas estas áreas mediante el desarrollo de un sistema completo que simula una “mano robótica” capaz de escribir sobre una superficie como un teclado, bajo las órdenes de un servidor central que coordina el procesamiento paralelo de un texto cifrado. A través de una arquitectura en capas, el proyecto contempla el diseño físico del dispositivo, el desarrollo de un driver en C para su manejo desde el sistema operativo Linux, una biblioteca de funciones para la interacción desde el espacio de usuario, y una infraestructura cliente-servidor para el manejo y distribución de la información. En las siguientes secciones se detalla el diseño, implementación y resultados del proyecto, destacando su relevancia en la formación de ingenieros en computadores para resolver problemas complejos de sistemas concurrentes.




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

![d1 (1)](https://github.com/user-attachments/assets/b998974c-e95f-4dba-8b8a-c24e3a54ff93)


_Lógica sistema distribuido_
![d2](https://github.com/user-attachments/assets/42bf9c3c-adb6-444a-aa71-382356387e51)


_Prototipo de hardware_
![vv](https://github.com/user-attachments/assets/71a6f476-1164-4c39-b5a5-218adaa34eb1)

_Prototipo de hardware_
![f1](https://github.com/user-attachments/assets/80b980e5-a40b-4dd9-a1a2-dbf21dc80edd)











