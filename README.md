# Baozi Store API

API REST desenvolvida para a atividade prática da disciplina **Desenvolvimento Web Back-End** (UNINTER).

- **Aluna:** Yasmin Ferreira Marçal
- **RU:** 5199375
- **Curso:** Engenharia de Software
- **Cliente de exemplo (Nome + RU):** `Yasmin5199375`
- **Tecnologias:** Java 17, Spring Boot 3.3.5, Spring Data JPA, H2 / MySQL, Postman

## Arquitetura do Projeto (MVC)

- `com.baozistore.api.model`: Entidades JPA (`Cliente`, `Produto`, `Pedido`)
- `com.baozistore.api.repository`: Interfaces `JpaRepository`
- `com.baozistore.api.controller`: Controllers REST (`/clientes`, `/produtos`, `/pedidos`)

## Endpoints REST

Para cada recurso (`/clientes`, `/produtos`, `/pedidos`):

- `POST` — Criar registro
- `GET` — Listar todos os registros
- `GET /{id}` — Consultar por ID
- `PUT /{id}` — Atualizar registro (opcional)
- `DELETE /{id}` — Apagar por ID

## Exemplo de Cadastro (JSON)

### Cliente (`POST /clientes`)
```json
{
  "nome": "Yasmin5199375",
  "clienteDesde": "2026-12-16"
}
```

### Produto (`POST /produtos`)
```json
{
  "nome": "Baozi Tradicional de Porco",
  "preco": 12.50,
  "estoque": true
}
```

### Pedido (`POST /pedidos`)
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 4
}
```

## Como Executar

1. Abra o projeto na sua IDE (IntelliJ IDEA, Eclipse ou VS Code) como projeto Maven.
2. Execute a classe `BaoziStoreApplication.java` (ou rode `mvn spring-boot:run`).
3. A API iniciará em `http://localhost:8080`.
4. Importe o arquivo `postman_collection.json` no Postman para testar todos os endpoints.
