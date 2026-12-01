# Task SaaS Platform

Multi-tenant task management backend (Trello-style boards) built with **NestJS**, **TypeScript**, **Prisma** and **PostgreSQL**.

> **Status: in progress.**

## Data model

Tenant → Workspace → Board → List → Task, plus Users per tenant with roles `OWNER`, `ADMIN` and `MEMBER`. Tasks have an order, an optional due date and an optional assignee. See `prisma/schema.prisma`.

## Tech

NestJS, TypeScript, Prisma, PostgreSQL, JWT (Passport), bcrypt, class-validator.

## Run locally

```bash
npm install
# set DATABASE_URL and the JWT secret in a .env file
npx prisma migrate dev
npm run start:dev
```

## Author

Ahmed Morad, [GitHub](https://github.com/ahmedmorad275), [LinkedIn](https://www.linkedin.com/in/ahmedmorad275)
