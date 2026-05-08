# Railway Deploy — Laravel

**Source:** `Hogar-de-Ansianos-Backend/readmi.md`

Deploy Laravel + MySQL on Railway.

## Local Dev
```bash
docker-compose -f docker-compose.local.yml up -d
docker exec -it laravel-sorherminia-app bash
docker logs -f laravel-sorherminia-app
```

## Deploy Steps
1. Push repo to GitHub
2. Railway: `New Project` → `Deploy from GitHub repo`
3. Railway auto-detects root `Dockerfile`
4. Add MySQL: `New` → `Database` → `MySQL`
5. Configure web service variables:

```
APP_NAME=HogarDeAnsianos
APP_ENV=production
APP_DEBUG=false
APP_URL=https://TU_DOMINIO_PUBLICO
LOG_CHANNEL=stderr
DB_CONNECTION=mysql
DB_HOST=${{MySQL.MYSQL_HOST}}
DB_PORT=${{MySQL.MYSQL_PORT}}
DB_DATABASE=${{MySQL.MYSQL_DATABASE}}
DB_USERNAME=${{MySQL.MYSQL_USER}}
DB_PASSWORD=${{MySQL.MYSQL_PASSWORD}}
SESSION_DRIVER=database
CACHE_STORE=file
QUEUE_CONNECTION=database
RUN_MIGRATIONS=true
```

6. Generate APP_KEY locally and set it as a fixed variable
7. Verify: Healthcheck Path `/`, Restart Policy `On Failure`
8. Assign domain: `Settings` → `Networking` → `Generate Domain`

## Important
- Container uses Railway's dynamic `PORT`
- Migrations run on startup (`RUN_MIGRATIONS=true`)
- Local container storage is ephemeral → use S3/Cloudinary for permanent files

## Troubleshooting
- DB connection fail → verify `DB_*` variables and `${{MySQL.*}}` reference names
- 500 error → set fixed `APP_KEY`
- Migration fails on boot → fix migration and redeploy
