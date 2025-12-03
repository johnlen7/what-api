# Deploy Evolution API on Railway

This repo already includes a Dockerfile, which Railway can build automatically. Follow these steps to deploy:

## 1) Fork and connect the repo
- Fork `EvolutionAPI/evolution-api` to your GitHub account (or push this local clone to a new GitHub repo).
- In Railway, create a new project and choose "Deploy from GitHub". Select your fork/repo.
- Railway will detect the Dockerfile and build the service.

## 2) Set environment variables
Use the repo's `.env.example` as a reference. In Railway, go to your service → Variables and add keys as needed. Common variables:
- `SERVER_PORT`: Port the API listens on (Railway injects `PORT`; set `SERVER_PORT=${PORT}` or leave default if supported).
- `DATABASE_URL`: PostgreSQL URL (add a Railway PostgreSQL plugin or provide an external DB).
- `JWT_SECRET`: Secret for auth tokens.
- `APP_ENV`: `production`.
- `LOGGER_LEVEL`: e.g. `info`.
- Any integration-specific keys you need (RabbitMQ/Kafka/SQS/Typebot/Chatwoot/OpenAI). Check `.env.example`.

Tip: If the app expects `.env`, you can rely on Railway env vars; the Docker image will read env from the environment.

## 3) Database
- Add a Railway PostgreSQL service and copy its connection URL into `DATABASE_URL`.
- If Prisma is used, migrations may run on start; if not, add a Start Command to run `npx prisma migrate deploy` before the server (see below).

## 4) Start command (if needed)
Railway will run the default Docker CMD. If you need custom steps:
- In Railway → Service → Deployments → Start Command:
  - Example: `bash -lc "npx prisma migrate deploy; node dist/main.js"`
Adjust to the project’s actual build/start process if different.

## 5) Ports
- Railway sets `PORT`. Ensure the app listens on it. If the app uses `SERVER_PORT`, set `SERVER_PORT` to `${PORT}` in Railway.

## 6) Verify
- After deploy, open the Railway service URL and check health endpoints from the documentation.
- Use the Postman collection linked in the upstream README.

## Notes
- You can also deploy using the official Docker image `evoapicloud/evolution-api` by adding a Railway service from a Docker image and setting the same env vars.
- Consult `README.md` and `.env.example` for full configuration options.
