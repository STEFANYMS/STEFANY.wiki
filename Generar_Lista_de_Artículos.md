| Mostrar Recibo |  |
| ------------- | ------------- |
| Código | CU4 |
| Nombre | Generar Lista de Artículos |
|Actor| Usuario |
| Descripción |Se dará la opción de generar una lista de artículos de compra y venta ingresados del día.|
|Datos de Entrada |N/A|
|Datos de Salida| Lista de artículos ingresados|
|Requerimiento Base| R.4|
|Pre-condiciones |N/A|
|Pos-condiciones|N/A|
|Dependencias| N/A|
|Mackup|
|Autor| Stefany Moreno Samudio - 27 / 09 / 2022


| Flujo |  |
| ------------- | ------------- |
| Actor | Sistema|
| 1. Mostrar  lista de artículos|2.Generar lista de artículos ingresados en el día |

| Flujo Alterno|  |
| ------------- | ------------- |
| Paso | Solución|
| 2. Generar lista de artículos ingresados en el día| 2.1. Mensaje “Lista no generada”|



| Excepciones |  |
| ------------- | ------------- |
| Excepción | Solución |
| Lista no puede generarse |Validar datos de los artículos guardados en el sistema.|

  