### Registro de varios estudiantes.
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre |Registro de varios estudiantes. |
| Descripción | Registrar el nombre del profesor y permitirle el ingreso de varios estudiantes. |
| Datos entrada| Nombre del profesor, código del estudiante, nombre del estudiante y las 4 notas (Obligatorio). |
| Datos salida| Tabla con los datos de entrada y la nota final .|
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Poo 1](https://user-images.githubusercontent.com/99378761/168490025-ba6ac81c-6d12-48f1-a83c-1b17a43b6c29.png)|
| |![Poo 2](https://user-images.githubusercontent.com/99378761/168490032-1c58136c-b7c9-489e-ad0b-d7ba0ad0ce54.png)|
| Autor | Cobos - 15/05/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Registrar el nombre del profesor|  |
| 2. Hacer click sobre botón "Ok"| 3. Validar que el campo no este vacio  |
| | 4. Pasar a la pantalla de generar nota final. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. El campo no es vacio | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Ingrese el nombre"|
|  | 3.3. Volver a la pantalla de ingresar profesor|