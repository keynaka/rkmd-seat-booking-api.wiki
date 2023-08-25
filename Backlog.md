# Pending Task

1. Pruebas de edicion de asientos en paralelo
 
2. Flujo final de envio de mails  
- [ ] Buscar service de AWS para envio de mails  
- [ ] Implementacion de Templates para los 3 mails
   - Dejar aclarado que no se olvide ese codigo de reserva porque es necesario.
   - Tipos de mails: 
      - Mail para cuándo el cliente reservó las butacas desde la web.
      - Mail para cuándo el cliente pagó las entradas (quizás podría ser sólo para pago por Mercado Pago).
      - Mail para cuándo se le cayó la reserva al cliente.
- [ ] Implementacion de codigo  

3. Implementacion de funciones de Admin

4. Monitoring & Alerts 

5. Crear algun mecanismo para generar un backup diario?

6. Crear Flujo de Reporteria

7. Crear Job que expire los Bookings pasados

8. Consultar tema de expirado de Asientos 
- Vamos a hacer que los Admin triggereen el expirado
- O hacemos que a 1 dia o 2 se venzan automaticamente?

9. Analizar implementación para obtener IP de origen

# Done

* Seat + SeatRecommendation + Contact + Booking (Controller, Services, Repositories, Entities, Dtos)
* First connection with AWS