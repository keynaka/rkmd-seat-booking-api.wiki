## AI (Action Items) :rice_ball:

:triangular_flag_on_post: Prioridad alta

----

Mailing:
- :triangular_flag_on_post: Terminar ultima version de los mails. Agregarle las fechas disponibles para que puedan ir a retirar

Others: 
- :triangular_flag_on_post: Asociar sub-dominio de matsudaiko.com.ar 
- :triangular_flag_on_post: Probar el CORS para que sea especificamente de una request del front y no el '*' que dejamos ahora

Alertas&Trobleshooting:
- Definir que alertar
- :triangular_flag_on_post: Enviar mail cuando se produce una excepción StackTrace (Analizar)
- Analizar alertas de AWS
- :triangular_flag_on_post: Verificar funcionamiento del back-up diario
- :triangular_flag_on_post: Enviar mail cuando se supera el 90% de memory usage (used/committed)

Testing:
- Testing de todo que debemos tener un coverage del 10..20% jajajajaja

Nice to have:
- Analizar implementación para obtener IP de origen para evitar spam
- Analizar si se debe colocar limite de reservas por DNI
- Proceso automatico para enviar mail todos los dias (Listado de código de booking a vencer + Hacer el botón y endpoint (GET) que modifique el estado del pago/reserva)

----

## WIP :construction: 
- :triangular_flag_on_post: **WIP-TAKA** Revisar por que no se envian los mails en copia 
- :triangular_flag_on_post: **WIP-TAKA** Mail de backup cuando la reserva cambia de estado (a pagado, a expirado, a reservado, a pre-expirado, a cancelado)
- :triangular_flag_on_post: **WIP-TAKA** Agregar EntityGraph en las queries n+1
- :triangular_flag_on_post: **WIP-KEY** Devolver todos los TODOs para que vuelvan a setear la fecha de expiracion de Cash como corresponde (Cuando termine la prueba del 15/09 a las 00:00 verificando que no se envie el mail de expiracion)
- :triangular_flag_on_post: **WIP-KEY** Agregar endpoint para generar una reserva personalizada (Que no este pre-reservado, este vacante, sin recomendación)
- :triangular_flag_on_post: **WIP-KEY** Modificar orden en el que se ejecuta el envio de mails para evitar el envio de una confirmación erronea
----

## DONE :white_check_mark:
-  Crear endpoint para setear PAGADO una reserva: PUT /v1/payments
- Sacar el phoneType 
- Crear endpoint GET /v3/bookings/{codigo} que devuelve unicamente el estado 
- Modificar la implementación del código de reserva para que el código no quede asociado al DNI del usuario. 
- Crear endpoint GET /v1/reports/bookings/{codigo} 
- Crear endpoint PUT /seat/prereserve -  Body: List<Seats>. Este endpoint debe de actualizar los lastUpdated de los seats y devolver 400 en caso de que el lastUpdated ya este dentro de los 5 minutos. Hay q agregar el lastUpdated a los seats. Agregar logica de que los asientos vacantes son los que tengan el estado VACANT y el lastUpdated sea mayor a 5 minutos desde ahora
- Agregar al endpoint de POST /v2/bookings de que si pasaron los 5 minutos de los asientos, entonces no se cree la reserva y devuelva un 408 (Request Timeout podria ser)  
- Setear formato de mails junto con los Admin de Confirmacion de reserva y Confirmacion de Pago. Tambien definir que procedimiento adoptar: Expirado automatico o manual 
- Seteo de expiration_date respecto del metodo de pago. 
Para el caso Cash: Logica de que Sabado ofrecer dependiendo de la fecha. Si es Sab-Dom-Lun-Mar ofrecer este sabado, si es Mier-Jue-Vie ofrecer este Sabado o el Otro. 
Para el caso MP: Ofrecer solo 24hrs??
- Creacion del Job diario a las 00:00hrs, que se encargue de liberar asientos que superen (expiration_date + 48hrs) para el caso de MP y (expiration_date + 24hrs ??) para Cash
- GET endpoint que devuelva todos los asientos del teatro en el mismo formato que /recommendation para poder renderizar el estado de todos los asientos
- Solicitar y verificar renovación de dominio de matsuridaiko.com.ar - Fecha de vencimiento: 
- Mail para cuándo el cliente reservó las butacas desde la web.
- Mail para cuándo el cliente pagó las entradas
- Mail para cuándo se le venció la fecha de pago al cliente.
- Fix endpoint GET -> /v2/bookings/{bookingCode}/contacts/{dni}, retorna HttpStatus500 al consultar una reserva. Quitar verificación de hashCode de BCrypt
- Implementar logica de fechas de pago y entrega de tickets; FECHA - HOR_INI - HOR_FIN - LUGAR - ENCARGADO
- Endpoint de fechas habiles de admin dependiendo metodo de pago
- Booking List
- Crear endpoint de reporte general de ventas (Esto seria lo de estadistica): GET /v1/reports. Rodri dejo un formato que podriamos seguir para que puedan ponerse listas como values
- Enviar un mail cuando el usuario finaliza el proceso de reserva (Enviar json con los datos de la reserva para utilizar ante un incidente en la base de datos)
- Agregar el seller al momento de hacer los cambios de estado
- Agregar seguridad al endpoint de cambio de estado de booking/payment que usan los admins (user + password)
- Agregar validación para que no se permita modificar reservas concretadas (Estado OCUPPIED) 
- Agregar status = PRE-EXPIRED al endpoint de reports
- Pruebas de edicion de asientos en paralelo
- Hidratar con dateCreated + lastUpdated + Seller al endpoint de bookingList
- Agregar un random para q se ordene distinto la lista de recomendados
- Agregar endpoint que devuelva maximo tamaño disponible para combos
- Agregar logica de conversion de TimeZone