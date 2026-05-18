# Arquitectura del proyecto
Es una arquitectura modular, separando cada responsabilidad en varios archivos para que sea más fácil su entendimiento y se usó la herencia para poder escalar el programa en un futuro, por ejemplo si fuera necesario en un tiempo gestionar el personal administrativo solo deberiamos crear una clase que herede de Persona sin romper el esquema que ya hay creado.

## **Estructura de archivos:**

Gestión de un instituto
* **main.py** - Programa principal.
* **modelos.py** - Clases necesarias del programa.
* **utilidades.py** - Funciones necesarias para el programa.
* **persistencia.py** - Exportación y salidas del programa.
* **README.md**
* **documentos**
    * `documentacion.md`
    * `arquitectura.md`

<img width="789" height="255" alt="image" src="https://github.com/user-attachments/assets/4478fa63-37e3-4eb4-93e7-73c836015dbf" />

## Detalles de los Módulos
#### **1.** main.py
Es el núcleo del sistema. Se encarga de coordinar la ejecución, solicitar los datos al usuario y llamar a los demás módulos en el orden correcto.
#### **2.** modelos.py
Contiene la definición de las entidades del instituto. Aquí se encuentra la lógica de **Programación Orientada a Objetos (POO)** mediante el uso de clases para representar a Alumnos y Profesores.
#### **3.** utilidades.py
Centraliza la lógica de procesamiento. Incluye funciones críticas como la validación de correos electrónicos mediante **Regex**, el cálculo de medias académicas y los motores de búsqueda de datos.
#### **4.** persistencia.py
Gestiona la interacción con el almacenamiento externo. Se encarga de la lectura del archivo CSV de entrada y de la generación del archivo `salida.csv` con los resultados finales.

## Conceptos Clave de Diseño

#### **1. Herencia y Polimorfismo**
Se crea una clase base **`Persona`** de la que heredan **`Alumno`** y **`Profesor`**. Esta estructura permite tratar a cualquier usuario de forma genérica, facilitando que funciones como la de búsqueda escalen sin necesidad de modificar el código principal al añadir nuevos roles.

#### **2. Validación de datos (Regex)**
La integridad de los datos de las personas del archivo se asegura mediante **Expresiones Regulares**. se realiza una validación completa del email para formar personas con datos reales y válidos.

#### **3. Manejo de Excepciones**
El software es resiliente y está diseñado para gestionar fallos críticos sin interrumpir la ejecución:
* **`FileNotFoundError`**: Gestión de rutas de archivos inexistentes.
* **`ValueError`**: Control de datos numéricos (notas o salarios) corruptos o mal formateados.
* **`PermissionError`**: Manejo de bloqueos en el archivo de salida.