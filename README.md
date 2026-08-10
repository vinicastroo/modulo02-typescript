# [estudos] Module 02 - TypeScript (RentX)

> This project used to live together with several other study projects in a single monorepo. It has since been split out into its own dedicated repository. See the original [estudos-ignite](https://github.com/vinicastroo/estudos-ignite) repo for more context.

Study exercise from the TypeScript module of Ignite (Rocketseat), 2021 class. Implements part of the "RentX" API (car rental company): user registration and authentication (JWT + bcrypt), avatar upload, registration and listing of car categories and specifications, and category import via CSV file. Uses TypeORM with PostgreSQL, dependency injection with tsyringe, and documentation via Swagger.

## Technologies

- Node.js
- TypeScript
- Express + express-async-errors
- TypeORM + PostgreSQL
- tsyringe (dependency injection)
- JWT (jsonwebtoken) + bcrypt
- Multer (file upload) + csv-parse
- swagger-ui-express (API documentation)
- Docker / docker-compose
- ESLint + Prettier

## How to run

```bash
yarn install

# start the PostgreSQL database via Docker
docker-compose up -d

# run the migrations
yarn typeorm migration:run

# development environment
yarn dev
```

## Related repositories

Part of the Node.js module of Ignite (Rocketseat), 2021 class:

- [desafio01-comp01-nodejs](https://github.com/vinicastroo/desafio01-comp01-nodejs)
- [desafio01-comp02-nodejs](https://github.com/vinicastroo/desafio01-comp02-nodejs)
- [desafio01-nodejs](https://github.com/vinicastroo/desafio01-nodejs)
- [desafio02-nodejs](https://github.com/vinicastroo/desafio02-nodejs)
- [desafio03-nodejs](https://github.com/vinicastroo/desafio03-nodejs)
- [modulo01-fundamentos-nodejs](https://github.com/vinicastroo/modulo01-fundamentos-nodejs)
- [modulo02-typescript](https://github.com/vinicastroo/modulo02-typescript) (this repo)
