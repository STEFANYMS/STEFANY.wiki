| Asignar Prorroga |  |
| ------------- | ------------- |
| Código | CU2 |
| Nombre | Asignar Prorriga |
|Actor| Usuario |
| Descripción |Se asignara 1 semana de prórroga después de la fecha ingresada, para que el cliente pueda cancelar el valor asignado por el usuario, incrementando el precio en un 5% sobre el valor de la venta.|
|Datos de Entrada |Fecha de ingreso prorroga.|
|Datos de Salida| Fecha de prorroga asignada.|
|Requerimiento Base| R.2|
|Pre-condiciones |N/A|
|Pos-condiciones|N/A|
|Dependencias| N/A|
|Mackup|
|Autor| Stefany Moreno Samudio - 27 / 09 / 2022


| Flujo |  |
| ------------- | ------------- |
| Actor | Sistema|
| 1.Asignar fecha de prorroga|
| 2. Aceptar fecha de prorroga | 3.Verificar asignación de prorroga del articulo|
|| 4.Guardar asignación de prorroga| 5.Enviar mensaje “Asignación de prorroga ingresada”|


| Flujo Alterno|  |
| ------------- | ------------- |
| Paso | Solución|
| 3. Verificar asignación de prorroga dentro del plazo establecido
| 4.Guardar la actualización de prorroga| 3.1. Mensaje “La fecha de prorroga excede el plazo establecido de 15 días.”|
||4.1. Mensaje “La fecha de prorroga no ha sido actualizada”|


| Excepciones |  |
| ------------- | ------------- |
| Excepción | Solución |
| La fecha de prorroga no ha sido actualizada|Ingresar nuevamente la fecha|