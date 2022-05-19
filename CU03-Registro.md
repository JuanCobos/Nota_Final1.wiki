### Registro de varios estudiantes.
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre |Registro de varios estudiantes. |
| Descripción | Cuando se ingrese el codigo de un estudiante ya registrado, deben aparecer en la tabla los datos ya ingresados del estudiante . |
| Datos entrada|  Código del estudiante(Obligatorio). |
| Datos salida| Tabla con los datos|
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![poo project 1](https://user-images.githubusercontent.com/99378761/169229224-dbb6d3c7-abca-4eb2-a01c-b35591ae6487.png)|
| Autor | Cobos - 15/05/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Ingresar el codigo del estudiante|  |
| 2. Hacer click sobre botón "Validar"| 3. Validar que el codigo ya este registrado  |
| | 4. Generar Tabla con datos. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. El estudiante no esta registrado | 3.1. No ha sido registrado  |
|  | 3.2. Mensaje en pantalla "El estudiante no esta registrado"|
|  | 3.3. Volver a la pantalla de generar nota|