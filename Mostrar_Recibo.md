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
| 2. Verificar recibo final|| 2.1. Mensaje “Recibo no generado.”|



| Excepciones |  |
| ------------- | ------------- |
| Excepción | Solución |
| Recibo no puede mostrarse |Verificar Datos del Recibo |