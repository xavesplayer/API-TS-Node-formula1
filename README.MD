# Formula 1 API

## Descricao

Formula 1 API e uma aplicacao em Node.js, TypeScript e Fastify para consulta de equipes e pilotos de Formula 1. O projeto trabalha com dados em memoria e expoe rotas simples para praticar criacao de API, organizacao de respostas e parametros de rota.

Este e um repositorio temporario para estudos, mantido por Jefferson Pereira Salvador como parte da pratica de backend com Node.js.

## Funcionalidades

- Listar equipes de Formula 1.
- Listar pilotos cadastrados.
- Buscar piloto pelo ID.
- Retornar mensagens de erro quando o piloto nao for encontrado.
- Habilitar CORS para consumo da API em outros clientes.

## Rotas

### Listar equipes

- **Metodo:** `GET`
- **Rota:** `/teams`
- **Descricao:** retorna todas as equipes cadastradas.

### Listar pilotos

- **Metodo:** `GET`
- **Rota:** `/drivers`
- **Descricao:** retorna todos os pilotos cadastrados.

### Buscar piloto por ID

- **Metodo:** `GET`
- **Rota:** `/drivers/:id`
- **Descricao:** retorna o piloto correspondente ao ID informado.

Exemplo:

```http
GET /drivers/1
```

Resposta de erro:

```json
{
  "message": "Driver Not Found"
}
```

## Arquivos Principais

- `src/server.ts`: configuracao do Fastify, dados em memoria e rotas da API.
- `.env`: variaveis locais do projeto.
- `tsconfig.json`: configuracoes do TypeScript.
- `package.json`: scripts e dependencias.

## Tecnologias

- Node.js
- TypeScript
- Fastify
- @fastify/cors
- Tsx
- Tsup

## Scripts

- `npm run start:dev`: inicia o servidor em modo de desenvolvimento.
- `npm run start:watch`: inicia o servidor com recarregamento automatico.
- `npm run dist`: gera a versao compilada.
- `npm run start:dist`: executa a versao compilada.

## Como executar

1. Instale as dependencias:

```bash
npm install
```

2. Inicie o servidor:

```bash
npm run start:dev
```

3. Acesse as rotas da API na porta configurada no projeto.

## Autor

Jefferson Pereira Salvador

## Observacao

Repositorio temporario para estudos, testes e pratica de APIs com Node.js e Fastify.
