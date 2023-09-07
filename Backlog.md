## AI (Action Items)

:triangular_flag_on_post: Prioridad alta

----

Others: 
- :triangular_flag_on_post: Asociar sub-dominio de matsudaiko.com.ar 
- Quitar código en desuso 
- Agregar validación para que no se permita modificar reservas concretadas (Estado OCUPPIED) 
- :triangular_flag_on_post: Probar el CORS para que sea especificamente de una request del front y no el '*' que dejamos ahora
- :triangular_flag_on_post: Agregar logica de conversion de TimeZone
- :triangular_flag_on_post: Agregar el seller al momento de hacer los cambios de estado

Para Rodri: 
- Mapa de las butacas vacantes y ocupadas (Ver si es posible, colocar: row y column) -> tool tip (?) 

Alertas&Trobleshooting:
- Definir que alertar
- :triangular_flag_on_post: Enviar mail cuando se produce una excepción StackTrace (Analizar)
- Analizar alertas de AWS
- :triangular_flag_on_post: Enviar un mail cuando el usuario finaliza el proceso de reserva (Enviar json con los datos de la reserva para utilizar ante un incidente en la base de datos)
- :triangular_flag_on_post: Verificar funcionamiento del back-up diario
- :triangular_flag_on_post: Enviar mail cuando se supera el 90% de memory usage (used/committed)

Testing:
- Testing de todo que debemos tener un coverage del 10..20% jajajajaja
- Pruebas de edicion de asientos en paralelo

Para los admins:
- Crear cuentas de admins
- Proceso automatico para enviar mail todos los dias (Listado de código de booking a vencer + Hacer el botón y endpoint (GET) que modifique el estado del pago/reserva)
- :triangular_flag_on_post: Agregar seguridad al endpoint de cambio de estado de booking/payment que usan los admins (user + password)
- Agregar endpoint para generar una reserva personalizada (Que no este pre-reservado, este vacante, sin recomendación)

Nice to have:
- Analizar implementación para obtener IP de origen para evitar spam
- Analizar si se debe colocar limite de reservas por DNI

----

Previo a PROD: 
- Finalizado el desarrollo y pruebas, limpiar la base de datos
- Crear las butacas
- Setear los precios de las butacas
- Setear cantidad de días de reserva provisoria para pago en cash.
- Setear cantidad de días de reserva provisoria para pago por Mercado Pago.
- Sacar la opcion de Mercado Pago en la primer salida a Members&Family

----

## WIP

- :construction: :rice_ball: **WIP-TAKA** Crear endpoint de reporte general de ventas (Esto seria lo de estadistica): GET /v1/reports. Rodri dejo un formato que podriamos seguir para que puedan ponerse listas como values



----

## DONE
- :white_check_mark: Crear endpoint para setear PAGADO una reserva: PUT /v1/payments
- :white_check_mark: Sacar el phoneType 
- :white_check_mark: Crear endpoint GET /v3/bookings/{codigo} que devuelve unicamente el estado 
- :white_check_mark: Modificar la implementación del código de reserva para que el código no quede asociado al DNI del usuario. 
- :white_check_mark: Crear endpoint GET /v1/reports/bookings/{codigo} 
- :white_check_mark: Crear endpoint PUT /seat/prereserve -  Body: List<Seats>. Este endpoint debe de actualizar los lastUpdated de los seats y devolver 400 en caso de que el lastUpdated ya este dentro de los 5 minutos. Hay q agregar el lastUpdated a los seats. Agregar logica de que los asientos vacantes son los que tengan el estado VACANT y el lastUpdated sea mayor a 5 minutos desde ahora
- :white_check_mark: Agregar al endpoint de POST /v2/bookings de que si pasaron los 5 minutos de los asientos, entonces no se cree la reserva y devuelva un 408 (Request Timeout podria ser)  
- :white_check_mark: Setear formato de mails junto con los Admin de Confirmacion de reserva y Confirmacion de Pago. Tambien definir que procedimiento adoptar: Expirado automatico o manual 
- :white_check_mark: Seteo de expiration_date respecto del metodo de pago. 
Para el caso Cash: Logica de que Sabado ofrecer dependiendo de la fecha. Si es Sab-Dom-Lun-Mar ofrecer este sabado, si es Mier-Jue-Vie ofrecer este Sabado o el Otro. 
Para el caso MP: Ofrecer solo 24hrs??
- :white_check_mark: Creacion del Job diario a las 00:00hrs, que se encargue de liberar asientos que superen (expiration_date + 48hrs) para el caso de MP y (expiration_date + 24hrs ??) para Cash
- :white_check_mark: GET endpoint que devuelva todos los asientos del teatro en el mismo formato que /recommendation para poder renderizar el estado de todos los asientos
- :white_check_mark: solicitar y verificar renovación de dominio de matsuridaiko.com.ar - Fecha de vencimiento: 
- :white_check_mark: Fix endpoint GET -> /v2/bookings/{bookingCode}/contacts/{dni}, retorna HttpStatus500 al consultar una reserva. Quitar verificación de hashCode de BCrypt
- :white_check_mark: Implementar logica de fechas de pago y entrega de tickets; FECHA - HOR_INI - HOR_FIN - LUGAR - ENCARGADO
- :white_check_mark: Endpoint de fechas habiles de admin dependiendo metodo de pago
- :white_check_mark: Booking List

Para el usuario final: 
- :white_check_mark: Mail para cuándo el cliente reservó las butacas desde la web.
- :white_check_mark: Mail para cuándo el cliente pagó las entradas
- :white_check_mark: Mail para cuándo se le venció la fecha de pago al cliente.