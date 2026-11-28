# Resultado de Aprendizaje 4 – Proyecto orquestado con Docker

Tienda Online full stack (la de la Unidad 3) empaquetada en **tres contenedores** que se comunican por una
red privada de Docker.

| Servicio | Tecnología | Dirección |
|---|---|---|
| `frontend` | React 18 + Vite | http://localhost:5173 |
| `backend` | Django REST Framework + JWT + Swagger | http://localhost:8000 |
| `db` | MySQL 8.4 con volumen persistente | solo dentro de la red de Docker |

```
backend/             Código Django + Dockerfile + .dockerignore
frontend/            Código React + Dockerfile + .dockerignore
docker-compose.yml   Orquesta los tres servicios
.env.example         Plantilla de variables de entorno
```

## Requisitos
Solo [Docker Desktop](https://www.docker.com/products/docker-desktop/) (o Docker Engine + Compose) y Git.
No hace falta instalar Python, Node ni MySQL.

## Instalación

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Terreneitor370/Desarrollo-Integral-RA4.git
   cd Desarrollo-Integral-RA4
   ```
2. Crear el archivo `.env` y cambiar las contraseñas y la clave secreta:
   ```bash
   cp .env.example .env        # Windows: copy .env.example .env
   ```
3. Levantar todo el sistema:
   ```bash
   docker compose up -d --build
   ```

La primera vez tarda unos minutos. El orden de arranque es automático: `db` (hasta estar saludable) →
`backend` (aplica las migraciones y arranca) → `frontend`.

## Comandos útiles

```bash
docker ps                          # contenedores en ejecución
docker compose logs -f backend     # ver los logs
docker compose exec backend python manage.py createsuperuser
docker compose down                # apagar (los datos se conservan)
docker compose down -v             # apagar y BORRAR la base de datos
```

## Prueba de persistencia
1. Registrar un usuario en http://localhost:5173/register
2. `docker compose down`
3. `docker compose up -d`
4. Iniciar sesión con el mismo usuario, o consultarlo en MySQL:
   ```bash
   docker compose exec db sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -u"$MYSQL_USER" "$MYSQL_DATABASE" -e "SELECT id, username, email FROM users_user;"'
   ```

Los datos se guardan en el volumen `tienda-online_mysql_data`.

> Las credenciales de MySQL solo se aplican la primera vez que se crea el volumen. Si se cambian después,
> hay que ejecutar `docker compose down -v` (borra los datos).

## Endpoints principales
- `GET  /` y `/swagger/` – documentación Swagger
- `POST /api/v1/auth/register/` – registro público
- `POST /api/v1/auth/token/` – login (devuelve `access` y `refresh`)
- `GET  /api/v1/auth/me/` – datos del usuario autenticado
- `GET  /api/v1/soap/country/?code=MX` – consumo de un servicio SOAP con `zeep` (requiere token)

## Solución de problemas
- **El puerto 8000 o 5173 está ocupado:** cerrar el programa que lo usa y ejecutar `docker compose up -d`.
- **Cambios en el código:** reconstruir con `docker compose up -d --build`.

> Configuración pensada para desarrollo (`DEBUG`, `ALLOWED_HOSTS = ['*']`, `runserver` y servidor de Vite);
> no debe usarse tal cual en producción.
