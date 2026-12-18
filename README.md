# Videojocs API

API RESTful sencilla hecha con Laravel para gestionar un catálogo de videojuegos. Ofrece endpoints JSON de tipo CRUD para listar, buscar, crear y borrar videojuegos.

## Demo en vivo

- **URL base de la API:** _se añadirá tras el despliegue_
- **Ejemplo de petición:** `GET /api/videojocs`

## Tecnologías

- [Laravel 12](https://laravel.com/) (PHP 8.2+)
- [Laravel Sanctum](https://laravel.com/docs/sanctum) (instalado, listo para autenticación por token)
- SQLite en desarrollo local / PostgreSQL en producción
- [Vite](https://vitejs.dev/) + Tailwind CSS para el front-end por defecto (no es necesario para usar la API)

## Referencia de la API

Todos los endpoints llevan el prefijo `/api` y devuelven JSON.

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/videojocs` | Lista todos los videojuegos |
| GET | `/api/videojocs/cerca?genere=RPG` | Busca videojuegos por género |
| GET | `/api/videojocs/{id}` | Obtiene un videojuego por su ID |
| POST | `/api/videojocs` | Crea un videojuego nuevo |
| DELETE | `/api/videojocs/{id}` | Borra un videojuego por su ID |

### Campos de un videojuego

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `titol` | string | Título del juego |
| `genere` | string | Género (p. ej. RPG, FPS, Aventura) |
| `plataforma` | string | Plataforma (p. ej. PC, PS5, Xbox, Switch) |
| `any_llancament` | integer | Año de lanzamiento |
| `preu` | decimal | Precio |

### Ejemplo: crear un videojuego

```bash
curl -X POST https://<tu-url-de-demo>/api/videojocs \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "titol": "Shadow Dark Quest",
    "genere": "RPG",
    "plataforma": "PC",
    "any_llancament": 2023,
    "preu": 39.99
  }'
```

Respuesta:

```json
{
  "success": true,
  "message": "Videojoc creat correctament",
  "data": {
    "id": 21,
    "titol": "Shadow Dark Quest",
    "genere": "RPG",
    "plataforma": "PC",
    "any_llancament": 2023,
    "preu": "39.99",
    "created_at": "...",
    "updated_at": "..."
  }
}
```

## Instalación en local

Requisitos: PHP 8.2+, Composer, Node.js (opcional, solo para los assets por defecto).

```bash
git clone <url-de-este-repo>
cd api-videojocs

composer install
cp .env.example .env
php artisan key:generate

# crea database/database.sqlite y ejecuta las migraciones
touch database/database.sqlite
php artisan migrate

# opcional: carga 20 videojuegos de ejemplo
php artisan db:seed --class=VideojocSeeder

php artisan serve
```

La API estará disponible en `http://localhost:8000/api/videojocs`.

## Despliegue

Este proyecto está desplegado en [Railway](https://railway.com) con su compilación automática de PHP/Laravel (Nixpacks + php-fpm + Caddy), y una base de datos PostgreSQL gestionada para el almacenamiento persistente.

Variables de entorno principales en producción:

| Variable | Valor |
|----------|-------|
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_KEY` | generada con `php artisan key:generate --show` |
| `DB_CONNECTION` | `pgsql` |
| `DB_URL` | `${{Postgres.DATABASE_URL}}` |
| `LOG_CHANNEL` | `stderr` |

Las migraciones se ejecutan automáticamente en cada despliegue mediante el hook previo al despliegue de [`railway/init-app.sh`](railway/init-app.sh).

## Licencia

Este proyecto es software de código abierto. El [framework Laravel](https://laravel.com) en el que se basa tiene licencia [MIT](https://opensource.org/licenses/MIT).
