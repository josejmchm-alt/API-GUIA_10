API de Gestión de Tareas (api-tareas)

========================================================================
PROYECTO ACADÉMICO: GUÍA DE LABORATORIO N° 10
Materia: INF560 Desarrollo Web Backend
Carrera: Ingeniería Informática - Facultad de Ciencias Puras
Universidad: Universidad Autónoma Tomás Frías (UATF) - Potosí
Docente: M. Sc. Huáscar Fedor Gonzales Guzmán
Estudiante: Limbeth Cordova Mamani
Stack Técnico: Laravel 13 · PHP 8.3+ · PostgreSQL
========================================================================

API REST pública y estructurada para la administración de tareas pendientes. Este desarrollo responde a los criterios e hitos evaluativos de la Guía de Laboratorio N° 10. El backend actúa como una arquitectura completamente desacoplada y sin estado (stateless), exponiendo sus recursos únicamente mediante payloads JSON normados, quedando lista para ser securizada mediante el protocolo de autenticación por tokens de Laravel Sanctum en la siguiente guía práctica (GL11).


------------------------------------------------------------------------
🚀 REQUISITOS E INSTALACIÓN
------------------------------------------------------------------------

Requisitos mínimos del sistema:
* Entorno de ejecución: PHP 8.3 o superior.
* Gestor de dependencias: Composer v2.x.
* Motor de datos: Servidor PostgreSQL activo.
* Módulos requeridos: Extensión php-pgsql activa en php.ini.

Pasos de Despliegue Local:

1. Clonación del repositorio y posicionamiento:
   git clone https://github.com/LIMBERTH55/api-tareas.git
   cd api-tareas

2. Instalación de las dependencias core mediante Composer:
   composer install

3. Duplicación del manifiesto y variables de entorno:
   cp .env.example .env

   Abra el archivo .env configurado e introduzca las credenciales explícitas de su instancia de PostgreSQL:
   DB_CONNECTION=pgsql
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_DATABASE=api_tareas
   DB_USERNAME=postgres
   DB_PASSWORD=tu_password

4. Habilitación de la capa de API (Comando mandatorio de Laravel 13):
   php artisan install:api

   *Nota: Este comando creará el archivo de rutas 'routes/api.php' e inicializará el middleware encargado del mapeo del prefijo '/api'.*

5. Aprovisionamiento criptográfico y ejecución de migraciones:
   php artisan key:generate
   php artisan migrate

6. Lanzamiento del servidor HTTP embebido:
   php artisan serve

   La API REST estará lista para escuchar llamadas de red sobre la dirección local: http://127.0.0.1:8000


------------------------------------------------------------------------
📌 ENDPOINTS DE LA API
------------------------------------------------------------------------

⚠️ IMPORTANTE: Toda solicitud entrante hacia los endpoints descritos abajo debe incluir de manera obligatoria la cabecera HTTP "Accept: application/json", asegurando que los fallos de validación o excepciones internas sean serializados bajo el mismo formato estándar de salida.

Método HTTP | Ruta Completa      | Acción RESTful Realizada                   | Código HTTP
------------|--------------------|--------------------------------------------|------------
GET         | /api/tareas        | Listar colección de tareas (Pag. de 10)    | 200 OK
POST        | /api/tareas        | Crear y persistir un nuevo recurso         | 201 Created
GET         | /api/tareas/{id}   | Recuperar detalles específicos por ID     | 200 / 404
PUT         | /api/tareas/{id}   | Actualizar de manera completa la tarea     | 200 / 422
DELETE      | /api/tareas/{id}   | Remover el registro físicamente del motor | 204 No Content


------------------------------------------------------------------------
🧪 EJEMPLOS DE PRUEBAS CONCEPTUALES (cURL)
------------------------------------------------------------------------

1. Crear Tarea con Parámetros Válidos (201):
curl -X POST http://127.0.0.1:8000/api/tareas \
  -H "Accept: application/json" \
  -d "titulo=Preparar laboratorio" \
  -d "descripcion=Guia 10 API REST" \
  -d "vence_el=2026-07-01"

2. Listar la Colección Total con Paginación (200):
curl -H "Accept: application/json" http://127.0.0.1:8000/api/tareas

3. Consultar Identificador Inexistente (404):
curl -H "Accept: application/json" http://127.0.0.1:8000/api/tareas/999

4. Forzar Error de Validación por Ausencia de Título (422):
curl -X POST http://127.0.0.1:8000/api/tareas   -H "Accept: application/json" \
  -d "descripcion=Sin titulo asignado"

5. Actualizar Datos e Intercambiar Estado de Tarea (200):
curl -X PUT http://127.0.0.1:8000/api/tareas/1 \
  -H "Accept: application/json" \
  -d "titulo=Tarea actualizada" \
  -d "completada=true"

6. Eliminar Registro por Identificador Único (204):
curl -X DELETE http://127.0.0.1:8000/api/tareas/1 \
  -H "Accept: application/json"


------------------------------------------------------------------------
📄 ESTRUCTURAS DE RESPUESTAS ESPERADAS (JSON)
------------------------------------------------------------------------

### Creación / Visualización Unitaria (201 Created / 200 OK)
{
  "id": 1,
  "titulo": "Preparar laboratorio",
  "descripcion": "Guia 10 API REST",
  "completada": false,
  "vence_el": "2026-07-01",
  "creada_el": "2026-06-20T01:33:00+00:00"
}

### Listado General Paginado (200 OK)
{
  "data": [
    {
      "id": 1,
      "titulo": "Preparar laboratorio",
      "descripcion": "Guia 10 API REST",
      "completada": false,
      "vence_el": "2026-07-01",
      "creada_el": "2026-06-20T01:33:00+00:00"
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/tareas?page=1",
    "last": "http://127.0.0.1:8000/api/tareas?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "http://127.0.0.1:8000/api/tareas",
    "per_page": 10,
    "to": 1,
    "total": 1
  }
}

### Rechazo de Procesamiento por Validación Fallida (422 Unprocessable Entity)
{
  "message": "The titulo field is required.",
  "errors": {
    "titulo": [
      "The titulo field is required."
    ]
  }
}

### Excepción por Recurso Inexistente (404 Not Found)
{
  "message": "No query results for model [App\\Models\\Tarea] 999"
}