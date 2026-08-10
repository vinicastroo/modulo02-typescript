# Module 02 - TypeScript (RentX)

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
