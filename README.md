# API de Tareas

API REST para gestionar tareas con Laravel. La idea de este proyecto es ofrecer un backend simple, claro y listo para consumir desde una app web o móvil.

## ¿Qué incluye?

- CRUD completo de tareas
- Validación de datos en entradas
- Respuestas JSON consistentes
- Paginación automática en el listado
- Soporte para fechas y estado de finalización

## Requisitos

- PHP 8.2 o superior
- Composer
- PostgreSQL
- Extensión `pgsql` habilitada

## Configuración rápida

1. Clona el repositorio:
   ```bash
   git clone <url-del-repo>
   cd api
   ```

2. Instala las dependencias:
   ```bash
   composer install
   ```

3. Copia el archivo de entorno:
   ```bash
   cp .env.example .env
   ```

4. Ajusta la base de datos en `.env`:
   ```env
   DB_CONNECTION=pgsql
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_DATABASE=api_tareas
   DB_USERNAME=postgres
   DB_PASSWORD=tu_password
   ```

5. Genera la clave de la app y ejecuta las migraciones:
   ```bash
   php artisan key:generate
   php artisan migrate
   ```

6. Inicia el servidor:
   ```bash
   php artisan serve
   ```

La API estará disponible en:

```text
http://127.0.0.1:8000
```

## Endpoints

> Para todas las peticiones, es recomendable enviar la cabecera `Accept: application/json`.

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/tareas` | Lista todas las tareas (paginadas) |
| POST | `/api/tareas` | Crea una nueva tarea |
| GET | `/api/tareas/{id}` | Muestra una tarea específica |
| PUT | `/api/tareas/{id}` | Actualiza una tarea |
| DELETE | `/api/tareas/{id}` | Elimina una tarea |

## Ejemplos con cURL

### Crear una tarea
```bash
curl -X POST http://127.0.0.1:8000/api/tareas \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Preparar laboratorio",
    "descripcion": "Revisar la guía de la API",
    "completada": false,
    "vence_el": "2026-07-01"
  }'
```

### Listar tareas
```bash
curl http://127.0.0.1:8000/api/tareas \
  -H "Accept: application/json"
```

### Ver una tarea
```bash
curl http://127.0.0.1:8000/api/tareas/1 \
  -H "Accept: application/json"
```

### Actualizar una tarea
```bash
curl -X PUT http://127.0.0.1:8000/api/tareas/1 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Tarea actualizada",
    "completada": true
  }'
```

### Eliminar una tarea
```bash
curl -X DELETE http://127.0.0.1:8000/api/tareas/1 \
  -H "Accept: application/json"
```

## Ejemplo de respuesta

### Creación o consulta individual
```json
{
  "id": 1,
  "titulo": "Preparar laboratorio",
  "descripcion": "Revisar la guía de la API",
  "completada": false,
  "vence_el": "2026-07-01",
  "creada_el": "2026-06-20T01:33:00+00:00"
}
```

### Error de validación
```json
{
  "message": "The titulo field is required.",
  "errors": {
    "titulo": [
      "The titulo field is required."
    ]
  }
}
```

## Notas importantes

- `titulo` es obligatorio.
- `descripcion` puede ser nula.
- `completada` acepta valores `true` o `false`.
- `vence_el` debe tener formato de fecha (`YYYY-MM-DD`).
