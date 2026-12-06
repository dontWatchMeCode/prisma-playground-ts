# Prisma Playground

A Prisma sandbox for MySQL, written in TypeScript. `source/` holds an empty schema
and a `run()` stub. Edit your working copies in `config/` and `prisma/`.

## Run

Use an existing MySQL database with at least one table. The example Prisma schema
has no models until you introspect the database.

```bash
npm install
cp .env.example .env
# set the MySQL host, port, user, password and database name
npm run pull
npm start
```

`npm start` creates `prisma/` and `config/` from `source/` if they’re missing, then runs
`index.ts` with ts-node. The entry point reads `config/data.txt` and calls `run()` from
`config/db.ts`.

`npm run pull` introspects an existing MySQL database into `prisma/schema.prisma` and
regenerates the client. `npm run studio` opens Prisma Studio, and `npm run watch`
restarts on changes to `index.ts`.

`npm run remove` deletes `config/` and `prisma/`. Run `npm run backup` first to copy
them to a timestamped folder under `backup/`.
