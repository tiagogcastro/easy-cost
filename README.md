# easy-cost

![Node.js](https://img.shields.io/badge/Node.js-14+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Nunjucks](https://img.shields.io/badge/Nunjucks-3-1C4954?logo=mozilla&logoColor=white)

Easy Cost is a server-rendered product cost management web app (2020): user
accounts with session auth, and product CRUD backed by PostgreSQL.

## Features

- User registration, login and session management (`express-session` + `connect-pg-simple`)
- Product CRUD with validation
- Server-rendered views with Nunjucks layouts and partials
- Method override for REST-style forms

## Tech stack

| Layer | Tools |
|---|---|
| Runtime | Node.js, Express 4 |
| Templates | Nunjucks |
| Database | PostgreSQL (`pg`), schema in `database.sql` |
| Auth | bcryptjs password hashing, cookie sessions stored in Postgres |

## How to run

```bash
# requirements: Node.js 14-16 era runtime (see legacy note) and a PostgreSQL database
npm install

# create the schema from database.sql in your database, then configure:
cp .env.example .env      # fill USER, PASSWORD, HOST, PORT, DATABASE

npm start                 # http://localhost:5000 (browser-sync proxy included)
```

## Legacy note

Study project from 2020 with era-pinned dependencies (Express 4, Nunjucks 3,
pg 8). Expect friction on current Node versions without upgrades. Estimated
modernization effort if picked up later: small (half-day), bumping
dependencies and moving config to environment-based setup. No fixes are
planned as part of this cleanup phase.

## License

[MIT](LICENSE)

## Author

Built by [Tiago Gonçalves de Castro](https://github.com/tiagogcastro)
· [LinkedIn](https://www.linkedin.com/in/tiagogcastro)
