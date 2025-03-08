1.Requerimientos Funcionales:
Realizar operaciones de suma, resta, multiplicación y división sin usar operadores aritméticos (+, -, *, /).
El usuario debe poder seleccionar la opción de la operación a realiza en la vista.
El usuario debe poder ingresar dos números como entrada para las operaciones que lo requieran (suma, resta, multiplicación, división).
La calculadora debe procesar las operaciones con los algoritmos implementados y devolver el resultado correcto.
Se debe validar que los valores ingresados sean números enteros.
Se debe manejar las excepciones tales como la división por cero.
El sistema debe tener un ciclo continuo para permitir múltiples operaciones sin reiniciar el programa.
Se debe tener una opción adicional para finalizar la ejecución ya sea usando una tecla o escribiendo salir.
Se debe mostrar el resultado de la operación o mensajes de error si ocurre alguna excepción.
Requerimientos No Funcionales:
La calculadora debe procesar los resultados en menos de 2 segundo para operaciones.
El programa debe ser fácil de usar, debe tener instrucciones claras para los usuarios que no son técnicos.
La aplicación debe poder manejar los errores comunes de condiciones, como entradas no numéricas, números no enteros o división por cero, sin colapsar.
La arquitectura debe ser modular, permitiendo agregar fácilmente nuevas operaciones sin modificar el flujo principal.

2.Priorización de atributos de calidad.
Escalabilidad baja, media, alta
Extensibilidad (ALTA): el sistema debe poder agregar nuevas funciones si se requiere, sin que la base se modifique.
Usabilidad (Media): debe ser fácil de usar por los clientes.
Eficiencia (A): debe generar los cálculos de manera rápida y eficiente.

3.Definición de ASR’s. 
Extensibilidad: debe poder agregar nuevas funciones si se requiere, sin que la base se modifique.
Decisión: usar una arquitectura basada en modulos.
Eficiencia: debe generar los cálculos de manera rápida y eficiente.
Decisión: implementación de algoritmos eficientes.



