| Mostrar Recibo |  |
| ------------- | ------------- |
| Código | CU3 |
| Nombre | Mostrar Recibo  |
|Actor| Usuario |
| Descripción |Se mostrara el recibo al final de ingresar la compra / venta.|
|Datos de Entrada |N/A|
|Datos de Salida| Recibo impreso|
|Requerimiento Base| R.3|
|Pre-condiciones |N/A|
|Pos-condiciones|N/A|
|Dependencias| N/A|
|Mackup|
|Autor| Stefany Moreno Samudio - 27 / 09 / 2022


| Flujo |  |
| ------------- | ------------- |
| Actor | Sistema|
| 1. Mostrar  recibo|2.Verificar recibo final |

| Flujo Alterno|  |
| ------------- | ------------- |
| Paso | Solución|
| 3. Verificar campos vacíos
| 4. Guardar el ingreso de datos y la descripción del articulo| 3.1. Mostrar el mensaje "Ingresar todos los datos solicitados"|
||4.1. Mensaje "Los datos y la descripción no han sido guardados satisfactoriamente"|


| Excepciones |  |
| ------------- | ------------- |
| Excepción | Solución |
| Recibo no puede mostrarse |Verificar Datos del Recibo |