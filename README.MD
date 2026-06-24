# Formula 1 API

## Descricao

Formula 1 API e uma aplicacao Node.js com Fastify para consultar equipes e pilotos de Formula 1. O projeto expoe rotas simples para listar equipes, listar pilotos e buscar um piloto por identificador.

## Funcionalidades

- Listar equipes de Formula 1.
- Listar pilotos cadastrados.
- Buscar piloto por ID.

## Endpoints

### Listar equipes

- **Metodo:** `GET`
- **Rota:** `/teams`
- **Descricao:** retorna a lista de equipes cadastradas.

### Listar pilotos

- **Metodo:** `GET`
- **Rota:** `/drivers`
- **Descricao:** retorna a lista de pilotos cadastrados.

### Buscar piloto por ID

- **Metodo:** `GET`
- **Rota:** `/drivers/{id}`
- **Descricao:** retorna um piloto especifico de acordo com o ID informado.

Exemplo de requisicao:

```http
GET /drivers/1
```

## Tecnologias

- Node.js
- TypeScript
- Fastify
- @fastify/cors
- Tsx
- Tsup

## Como executar

1. Instale as dependencias:

```bash
npm install
```

2. Inicie o servidor em modo de desenvolvimento:

```bash
npm run start:dev
```

3. Acesse os endpoints usando a porta configurada no projeto.

## Licenca

Uso livre para estudos e evolucao do projeto.
