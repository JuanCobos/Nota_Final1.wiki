### Cargar Tabla con notas.
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre | Generar Nota Final |
| Descripción | Generar una tabla que muestre los datos del estudiante (código y nombre),las 4 notas (primera: 25%, la segunda: 35%,la tercera: 15% y la cuarta: 25%) y la nota final. Los datos registrados en la tabla deben quedar guardados y si la aplicación vuelve a ser ejecutada, debe mostrar los datos de los registros anteriores |
| Datos entrada| Código del estudiante (Obligatorio), nombre del estudiante (Obligatorio) y las 4 notas (Obligatorio). |
| Datos salida| Código del estudiante, nombre del estudiante, las 4 notas y la nota final |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Listado de casos de uso 2](https://user-images.githubusercontent.com/99378761/164370403-ab7e7325-96f9-4e2c-9eba-ed5904269f48.png)
| Autor | Cobos - 20/04/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Generar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las notas sean mayor que 0 y menor que 5. |
| | 5. Pintar los datos de salida en la tabla. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos no son vacíos | 3.1. No almaceno  |
|  | 1.2. Mensaje en pantalla "Alguno de los datos esta vacio"|
|  | 1.3. Volver a la pantalla de cargar tabla|
| 2. la nota 1 es menor que 0 o mayor que 5 | 2.1. Almaceno incorrectamente  |
|  | 2.2. Mensaje en pantalla "Nota 1 no valida"|
|  | 2.3. Volver a la pantalla de cargar tabla|
| 3. la nota 2 es menor que 0 o mayor que 5 | 3.1. Almaceno incorrectamente  |
|  | 3.2. Mensaje en pantalla "Nota 2 no valida"|
|  | 3.3. Volver a la pantalla de cargar tabla|
| 4. la nota 3 es menor que 0 o mayor que 5 | 4.1. Almaceno incorrectamente  |
|  | 4.2. Mensaje en pantalla "Nota 3 no valida"|
|  | 4.3. Volver a la pantalla de cargar tabla|
| 5. la nota 4 es menor que 0 o mayor que 5 | 5.1. Almaceno incorrectamente  |
|  |m5.2. Mensaje en pantalla "Nota 4 no valida"|
|  | 5.3. Volver a la pantalla de cargar tabla|