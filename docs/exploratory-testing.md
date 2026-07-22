> GET GetBookingIds
CT001 - Esperado: Status Code 200 e lista de reservas correspondente aos filtros informados
CT001 - Obtido: Status Code 200 e lista de reservas correspondentes aos filtros informados

CT002 - Esperado: Status Code 200 e lista de reservas cadastradas
CT002 - Obtido: Status Code 200 e lista de reservas cadastradas

CT003 - Esperado: Status Code 200 e lista vazia (confirmar comportamento da API)
CT003 - Obtido: Status Code 200 e lista vazia

CT004 - Esperado: Status Code 200 e estrutura JSON conforme documentação
CT004 - Obtido: Status Code 200 e estrutura JSON conforme documentação

CT005 -	Esperado: Status Code 200 e tempo de resposta inferior a 1000 ms
CT005 - Obtido: Status Code 200 e tempo de resposta inferior a 1000 ms

> GET GetBooking
CT006 - Esperado: Status Code 200 e dados da reserva retornados corretamente
CT006 - Obtido: Status Code 200 e dados da reserva retornados corretamente

CT007 - Esperado: Status Code 404
CT007 - Obtido: Status Code 404

CT008 - Esperado: Status Code 404 (confirmar comportamento para IDs não numéricos)
CT008 - Obtido: Status Code 404

CT009 - Esperado: Status Code 200 e estrutura JSON conforme documentação
CT009 - Obtido: Status Code 200 e estrutura JSON conforme documentação

CT010 - Esperado: Status Code 200 e tempo de resposta inferior a 1000 ms
CT010 - Obtido: Status Code 200 e tempo de resposta inferior a 1000 ms

> POST CreateBooking 


> PUT UpdateBooking


> PATCH PartialUpdateBooking


> DELETE DeleteBooking