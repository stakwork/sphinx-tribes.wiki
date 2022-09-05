you can always run the full stack in `sphinx-stack`. But if you only want to run `sphinx-tribes` by itself, you can do so:

- download postgres
- download a postgres tool like PgAdmin
- create database called `sphinx` under the `postgres` user
- run the init sql script: https://raw.githubusercontent.com/stakwork/sphinx-stack/master/init.sql
- make a `.env` file in `sphinx-tribes` with

```sh
DATABASE_URL=postgres://postgres:postgres@localhost:5432/sphinx?sslmode=disable
SKIP_LOOPS=true
```

- `go build`
- `./sphinx-tribes`