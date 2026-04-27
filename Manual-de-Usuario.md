# Manual de Funcionamiento
Este manual explica lo que sucede una vez el programa se inicia.
![alt](./img/diagrama_de_flujo)
## 1. Búsqueda.
El programa empieza a buscar a las personas.
* **Búsqueda  parcial:** Si por ejemplo buscaras 'Ana', el encontraría 'Ana López'
* **Ignorar Mayúsculas:** No importa si escribes en mayúsculas o minúsculas, el sistema lo encontrará igual.

## 2. Gestión de alumnos.
Si el programa encuentra un alumno:
* **Calcula la media:** Coge todas las notas del alumno separadas por '|' y realiza la media.
* **Valida el email:** Comprueba que el email tenga el formato correcto.

## 3. Gestión de profesores.
Si el programa encuentra un profesor:
* **Calcula la subida del salario:** Coge el salario y el porcentaje y calcula la subida.
* **Valida el email:** Comprueba que el email tenga el formato correcto.

## 4. Exportación
Al finalizar la ejecución y las consultas, el programa realiza una salida de datos doble:
* **Resumen en Consola:** Muestra estadísticas globales (total de personas, número de alumnos/profesores y media global del instituto).
* **Generación de CSV:** Exporta un archivo llamado `salida.csv` con toda la información procesada, las medias calculadas y los datos limpios.