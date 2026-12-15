# Deploy a Spring Boot backend to Render (Docker)

Render has no built-in Java runtime, so a Spring Boot app is deployed as a **Docker** service.
This folder has one common `Dockerfile` that works for any Spring Boot **Maven** project.

## 1. Add the two files to your project

Copy `Dockerfile` and `.dockerignore` into the folder that contains your `pom.xml`:

```
my-backend/
├── pom.xml
├── src/
├── Dockerfile        <- copy
└── .dockerignore     <- copy
```

No edits needed for `<java.version>` 17 or 21. Only if your `pom.xml` uses a newer Java (e.g. 25), change **both** `21`s in the Dockerfile to that number.

## 2. Make the app read its settings from environment variables

Render passes settings as environment variables. In `application.yml`:

```yaml
spring:
  mongodb:            # Spring Boot 3.x: spring.data.mongodb.uri
    uri: ${MONGODB_URI:mongodb://localhost:27017/approval_workflow}
server:
  port: ${PORT:8080}
```

Never commit passwords or the JWT secret. Keep them in `.env` locally (git-ignored) and in Render's **Environment** tab online.

## 3. Test on your machine (optional, needs Docker Desktop)

```bash
docker build -t my-backend .
docker run -p 8080:8080 \
  -e MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>.mongodb.net/approval_workflow" \
  -e JWT_SECRET="$(openssl rand -base64 48)" \
  my-backend
# open http://localhost:8080/swagger-ui.html
```

## 4. Create the service on Render

1. Push the project to GitHub.
2. Render → **New** → **Web Service** → connect the repository.
3. **Language: Docker**. If the backend is in a sub-folder (e.g. `backend/`), set **Root Directory** to that folder.
4. Instance type: **Free** is enough for a demo.
5. **Environment** → add the variables below → **Deploy**.

| Variable | Value |
|---|---|
| `MONGODB_URI` | your **MongoDB Atlas** connection string (Render has no MongoDB; `localhost` will not work) |
| `JWT_SECRET` | a new value from `openssl rand -base64 48` (at least 32 characters) |
| `COOKIE_SECURE` | `true` (Render uses HTTPS) |
| `COOKIE_SAME_SITE` | `None` if the React app is on a different domain, otherwise `Lax` |
| `CORS_ALLOWED_ORIGINS` | the frontend URL, e.g. `https://my-app.onrender.com` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | the first admin account (if your project supports it) |
| `SEED_MODE` | `IF_EMPTY` for a demo, `OFF` for real data |

Do **not** set `PORT`; Render sets it, and the Dockerfile passes it to Spring Boot.

## 5. MongoDB Atlas network access

Atlas → **Network Access** → **Add IP Address** → `0.0.0.0/0` (allow from anywhere).
Render's free plan has no fixed outgoing IP, so it cannot be restricted to one address.

## Common problems

| Symptom in the Render log | Fix |
|---|---|
| `Timed out after 5000 ms while waiting to connect` / `localhost:27017` | `MONGODB_URI` is missing or wrong, or Atlas Network Access does not allow `0.0.0.0/0` |
| `No open ports detected` | the app ignores `$PORT` — use this Dockerfile unchanged (it passes `-Dserver.port`) |
| App starts, then `Killed` / out of memory | keep `JAVA_OPTS` from the Dockerfile; free plan has 512 MB |
| Build fails at `mvn package` | run `mvn -DskipTests package` on your machine first and fix the compile error |
| `release version 25 not supported` (or another number above 21) | your pom uses a newer Java: change the two `21`s in the Dockerfile to that number |
| Login works in Swagger but not from React | set `COOKIE_SECURE=true`, `COOKIE_SAME_SITE=None`, and `CORS_ALLOWED_ORIGINS` to the exact frontend URL |
| First request after a while takes ~1 minute | normal on the free plan: the service sleeps after 15 minutes without traffic |
