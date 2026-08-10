# Módulo 02 - TypeScript (RentX)

Exercício de estudo do módulo de TypeScript do Ignite (Rocketseat), turma 2021. Implementa parte da API da "RentX" (locadora de carros): cadastro e autenticação de usuário (JWT + bcrypt), upload de avatar, cadastro e listagem de categorias e especificações de carros, e importação de categorias via arquivo CSV. Usa TypeORM com PostgreSQL, injeção de dependência com tsyringe e documentação via Swagger.

## Tecnologias

- Node.js
- TypeScript
- Express + express-async-errors
- TypeORM + PostgreSQL
- tsyringe (injeção de dependência)
- JWT (jsonwebtoken) + bcrypt
- Multer (upload de arquivos) + csv-parse
- swagger-ui-express (documentação da API)
- Docker / docker-compose
- ESLint + Prettier

## Como rodar

```bash
yarn install

# subir o banco PostgreSQL via Docker
docker-compose up -d

# rodar as migrations
yarn typeorm migration:run

# ambiente de desenvolvimento
yarn dev
```
