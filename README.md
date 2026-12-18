# Videojocs API

API RESTful sencilla hecha con Laravel para gestionar un catálogo de videojuegos. Ofrece endpoints JSON de tipo CRUD para listar, buscar, crear y borrar videojuegos.

## Demo en vivo

- **URL base de la API:** https://api-videojocs.wasmer.app
- **Ejemplo de petición:** https://api-videojocs.wasmer.app/api/videojocs

> Es una demo pública con datos de ejemplo. Cualquiera puede crear o borrar videojuegos.

## Tecnologías

- [Laravel 12](https://laravel.com/) (PHP 8.3)
- [Laravel Sanctum](https://laravel.com/docs/sanctum) (instalado, listo para autenticación por token)
- SQLite en desarrollo local / MySQL en producción
- [Vite](https://vitejs.dev/) + Tailwind CSS para el front-end por defecto (no es necesario para usar la API)

## Referencia de la API

Todos los endpoints llevan el prefijo `/api` y devuelven JSON.

| Método | Endpoint                          | Descripción                     |
| ------ | --------------------------------- | ------------------------------- |
| GET    | `/api/videojocs`                  | Lista todos los videojuegos     |
| GET    | `/api/videojocs/cerca?genere=RPG` | Busca videojuegos por género    |
| GET    | `/api/videojocs/{id}`             | Obtiene un videojuego por su ID |
| POST   | `/api/videojocs`                  | Crea un videojuego nuevo        |
| DELETE | `/api/videojocs/{id}`             | Borra un videojuego por su ID   |

### Campos de un videojuego

| Campo            | Tipo    | Descripción                               |
| ---------------- | ------- | ----------------------------------------- |
| `titol`          | string  | Título del juego                          |
| `genere`         | string  | Género (p. ej. RPG, FPS, Aventura)        |
| `plataforma`     | string  | Plataforma (p. ej. PC, PS5, Xbox, Switch) |
| `any_llancament` | integer | Año de lanzamiento                        |
| `preu`           | decimal | Precio                                    |

### Ejemplo: crear un videojuego

```bash
curl -X POST https://api-videojocs.wasmer.app/api/videojocs \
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

Requisitos: PHP 8.3, Composer, Node.js (opcional, solo para los assets por defecto).

```bash
git clone https://github.com/AKAMois/api-videojocs.git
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

Desplegada en [Wasmer Edge](https://wasmer.io) con despliegue automático desde GitHub (cada push a `master` publica una versión nueva) y una base de datos MySQL gestionada.

Variables de entorno de producción:

| Variable         | Valor                                          |
| ---------------- | ---------------------------------------------- |
| `APP_ENV`        | `staging`                                      |
| `APP_DEBUG`      | `false`                                        |
| `APP_KEY`        | generada con `php artisan key:generate --show` |
| `DB_CONNECTION`  | `mysql`                                        |
| `SESSION_DRIVER` | `array`                                        |
| `CACHE_STORE`    | `array`                                        |

Wasmer rellena `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME` y `DB_PASSWORD` al activar la base de datos, y `config/database.php` lee `DB_NAME` como nombre de la base de datos. Las migraciones se ejecutan al arrancar cada despliegue.

## Licencia

Este proyecto es software de código abierto. El [framework Laravel](https://laravel.com) en el que se basa tiene licencia [MIT](https://opensource.org/licenses/MIT).
