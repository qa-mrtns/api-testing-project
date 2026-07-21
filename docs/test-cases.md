# Test Cases

## 📌 Objetivo

Este documento reúne os cenários de teste planejados para a API Restful Booker.


### GET - GetBookingIds

> `/booking`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT001 | Buscar IDs das reservas cadastradas com parâmetros válidos | Positivo | Alta | **Status Code 200** e lista de reservas correspondente aos filtros informados |
| CT002 | Buscar IDs das reservas cadastradas sem parâmetros | Positivo | Alta | **Status Code 200** e lista de reservas cadastradas |
| CT003 | Buscar IDs utilizando parâmetros sem correspondência | Negativo | Média | **Status Code 200** e lista vazia *(confirmar comportamento da API)* |
| CT004 | Validar estrutura da resposta | Validação | Alta | **Status Code 200** e estrutura JSON conforme documentação |
| CT005 | Validar tempo de resposta | Performance | Média | **Status Code 200** e tempo de resposta inferior a 1000 ms |


### GET - GetBooking

> `/booking/{id}`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT006 | Buscar reserva existente | Positivo | Alta | **Status Code 200** e dados da reserva retornados corretamente |
| CT007 | Buscar reserva inexistente | Negativo | Alta | **Status Code 404** |
| CT008 | Buscar reserva com ID inválido | Negativo | Média | **Status Code 404** *(confirmar comportamento para IDs não numéricos)* |
| CT009 | Validar estrutura da resposta | Validação | Alta | **Status Code 200** e estrutura JSON conforme documentação |
| CT010 | Validar tempo de resposta | Performance | Média | **Status Code 200** e tempo de resposta inferior a 1000 ms |


### POST - CreateBooking

> `/booking`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT011 | Criar reserva válida | Positivo | Alta | **Status Code 200** e reserva criada com sucesso |
| CT012 | Criar reserva sem firstname | Negativo | Média | Validar comportamento da API |
| CT013 | Criar reserva sem lastname | Negativo | Média | Validar comportamento da API |
| CT014 | Criar reserva com preço negativo | Negativo | Média | Validar comportamento da API |
| CT015 | Criar reserva com body vazio | Negativo | Alta | Validar comportamento da API |


### PUT - UpdateBooking

> `/booking/{id}`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT016 | Atualizar reserva existente | Positivo | Alta | **Status Code 200** e reserva atualizada com sucesso |
| CT017 | Atualizar reserva inexistente | Negativo | Alta | Validar comportamento da API |
| CT018 | Atualizar reserva com token inválido | Segurança | Alta | **Status Code 403 Forbidden** |


### PATCH - PartialUpdateBooking

> `/booking/{id}`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT019 | Atualizar parcialmente uma reserva | Positivo | Alta | **Status Code 200** e campo atualizado com sucesso |
| CT020 | Atualizar utilizando campo inválido | Negativo | Média | Validar comportamento da API |


### DELETE - DeleteBooking

> `/booking/{id}`

| ID | Cenário | Tipo | Prioridade | Resultado Esperado |
|----|---------|------|------------|--------------------|
| CT021 | Excluir reserva existente | Positivo | Alta | **Status Code 201** |
| CT022 | Excluir reserva inexistente | Negativo | Média | Validar comportamento da API |
| CT023 | Excluir reserva com token inválido | Segurança | Alta | **Status Code 403 Forbidden** |

---

## Observações

- Os cenários marcados como **"Validar comportamento da API"** devem ser confirmados durante a fase exploratória utilizando o Postman.
- Após a validação do comportamento real da API, este documento deverá ser atualizado com os status codes e mensagens esperadas.
- Todos os cenários classificados como **Alta** serão priorizados para automação com Playwright.