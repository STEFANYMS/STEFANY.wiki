| Adicionar Datos  |  |
| ------------- | ------------- |
| Código | CU1 |
| Nombre | Adicionar Datos |
|Actor| Usuario |
| Descripción |Ingresará el nombre completo, cédula (números) y teléfono (números) del comprador o vendedor. Se ingresa una característica del producto a dejar en la compra-venta al cual el usuario le asigna un valor.|
|Datos de Entrada |Datos del comprador / vendedor  y características del producto.|
|Datos de Salida| N/A|
|Requerimiento Base| R.1|
|Pre-condiciones |N/A|
|Pos-condiciones|N/A|
|Dependencias| N/A|
|Mackup|![Diagrama sin título drawio](https://user-images.githubusercontent.com/112135213/194418470-74637c26-3d12-441f-8653-ab6ce296dfdb.png)
|Autor| Stefany Moreno Samudio - 27 / 09 / 2022


| Flujo |  |
| ------------- | ------------- |
| Actor | Sistema|
| 1. Escribir datos de entrada|3.Verificar campos vacíos
| 2. Dar aceptar en el botón "ingresar datos y descripción" | 4. Guardar el ingreso de datos y la descripción del articulo|
||5. Mostrar mensaje  de "información guardada "|


| Flujo Alterno|  |
| ------------- | ------------- |
| Paso | Solución|
| 3. Verificar campos vacíos
| 4. Guardar el ingreso de datos y la descripción del articulo| 3.1. Mostrar el mensaje "Ingresar todos los datos solicitados"|
||4.1. Mensaje "Los datos y la descripción no han sido guardados satisfactoriamente"|


| Excepciones |  |
| ------------- | ------------- |
| Excepción | Solución |
| Los datos y la descripción no quedaron guardados|Intentar ingresarlo nuevamente |
