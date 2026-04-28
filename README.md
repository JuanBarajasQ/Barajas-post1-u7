# Laboratorio: Manejo de Pantalla y Teclado

* **Estudiante:** Juan Carlos Barajas Quintero 
* **Curso:** Arquitectura de Computadores - Unidad 7
* **Institución:** Universidad Francisco de Paula Santander

## Descripción General
Este laboratorio consistió en la implementación de programas en lenguaje ensamblador x86 diseñados para gestionar la salida de texto, controlar la posición del cursor y aplicar atributos de color en modo texto. El objetivo principal fue aprender a interactuar con el hardware de video y los servicios del sistema operativo mediante interrupciones específicas, utilizando el ensamblador **NASM** y el emulador **DOSBox**.

### Entorno de Trabajo
Para el cumplimiento de los objetivos, se utilizó el siguiente software y versiones:
*   **Emulador:** DOSBox 0.74+.
*   **Ensamblador:** NASM versión 2.14+.
*   **Control de Versiones:** Git para la gestión del repositorio.
*   **Editor de Texto:** VS code para la escritura de los archivos .asm.

## Interrupciones y Funciones Utilizadas

### 1. Interrupción INT 21h (Servicios del DOS)
Esta interrupción proporciona el conjunto principal de servicios del sistema operativo para la entrada y salida de datos. Las funciones empleadas fueron:

*   **AH = 01h:** Leer un carácter del teclado con eco (se muestra en pantalla).
*   **AH = 02h:** Escribir un carácter individual en la posición actual del cursor.
*   **AH = 07h:** Leer un carácter del teclado sin eco; se utilizó en el laboratorio para pausar la ejecución hasta que el usuario presione una tecla.
*   **AH = 09h:** Imprimir en pantalla una cadena de texto que debe terminar obligatoriamente con el carácter "$".
*   **AH = 0Ah:** Leer una cadena de texto utilizando un buffer definido.
*   **AH = 4Ch:** Finalizar el proceso y devolver el control al sistema operativo.

### 2. Interrupción INT 10h (Servicios de Video del BIOS)
Se utilizó para realizar un control detallado de la interfaz visual en modo texto. Sus funciones principales en este laboratorio fueron:

*   **AH = 00h:** Establecer el modo de video (por ejemplo, modo texto 80x25).
*   **AH = 02h:** Posicionar el cursor en una fila (DH) y columna (DL) específicas de la pantalla.
*   **AH = 06h:** Realizar un scroll de una región hacia arriba. Se usó con AL=0 para limpiar completamente la pantalla.
*   **AH = 09h:** Escribir un carácter con un atributo de color específico (fondo y texto), permitiendo repetir el carácter varias veces.
*   **AH = 0Eh:** Escribir un carácter en modo teletipo (TTY), lo que avanza automáticamente la posición del cursor tras la escritura.

## Actividades Realizadas

1.  **Programa Base de Salida (post1.asm):** Se creó un programa para imprimir tres líneas de texto consecutivas utilizando la función `09h` de la `INT 21h`, verificando el funcionamiento básico de la salida estándar en DOSBox.
2.  **Control de Cursor y Color (post1b.asm):** Se implementó una rutina para limpiar la pantalla y luego imprimir caracteres individuales ("A" y "U7") en posiciones exactas y con colores personalizados (amarillo sobre azul) mediante la `INT 10h`.
3.  **Impresión de Cadena con Formato (post1c.asm):** Se desarrolló un bucle que recorre una cadena carácter por carácter, posicionando el cursor antes de imprimir cada uno con un atributo de color verde brillante sobre fondo negro.

