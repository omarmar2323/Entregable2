# gestor_de_tareas_fastapi

Aplicación FastAPI para la **gestión de tareas de usuario**, donde cada tarea se almacena en un archivo JSON dentro de la carpeta `data/`.  
La API expone endpoints CRUD para crear, leer, actualizar y eliminar tareas, además de **endpoints de IA** para generar descripciones, categorizar tareas, estimar esfuerzo y realizar auditorías de riesgos usando Azure OpenAI.

## objetivo_del_proyecto

- Gestionar tareas con los campos:
  - `id`
  - `title`
  - `description`
  - `priority` (baja, media, alta, bloqueante)
  - `effort_hours`
  - `status` (pendiente, en_progreso, en_revision, completada)
  - `assigned_to`
  - `category` (Frontend, Backend, Testing, Infra, DevOps, Database, Security, API, UI_UX, Documentation, Architecture, Mobile, Cloud, Analytics)
  - `risk_analysis`
  - `risk_mitigation`
- Almacenar las tareas en `data/tasks_json.json` en un diccionario cuya clave principal es `Tasks`.
- Gestionar la lógica de `id` como un campo independiente dentro del JSON.
- Integrar con Azure OpenAI para funcionalidades de IA.

## estructura_del_proyecto

```text
project_root/
│── app/
│   ├── main.py
│   ├── api/
│   │   ├── tasks_router.py
│   │   └── ai_router.py
│   ├── services/
│   │   ├── task_manager.py
│   │   └── llm_service.py
│   ├── models/
│   │   └── task_model.py
│   └── core/
│       ├── config.py
│       └── llm_settings.json
│
│── data/
│   └── tasks_json.json
│
│── tests/
│   ├── test_tasks_api.py
│   └── test_ai_endpoints.py
│
│── requirements.txt
│── .gitignore
│── README.md
```

> Nota: el proyecto sigue estrictamente el estilo `snake_case` para clases, variables, métodos, archivos y carpetas.

## ubicacion_de_clases

- Clase Task: ubicada en `app/models/task_model.py`. Definida como `class task(BaseModel)`, representa el esquema de una tarea con validación estricta y provee:
  - `to_dict()`: convierte la instancia de `task` a diccionario serializable.
  - `from_dict(data)`: crea una instancia de `task` a partir de un diccionario.

- Clase TaskAIInput: ubicada en `app/models/task_model.py`. Definida como `class task_ai_input(BaseModel)`, es una versión con validación permisiva usada exclusivamente en endpoints de IA:
  - Acepta valores inválidos en `effort_hours` (0, negativos, vacíos, texto) y los convierte a `null`.
  - `to_task()`: convierte la instancia a un objeto `task` estricto, sanitizando valores inválidos.

- Clase TaskManager: ubicada en `app/services/task_manager.py`. Definida como `class task_manager`, gestiona el almacenamiento en `data/tasks_json.json` y expone métodos estáticos:
  - `load_tasks()`: carga tareas desde el JSON y las valida.
  - `save_tasks(tasks)`: guarda la lista de tareas en el JSON.
  - `create_task(new_task)`: crea una nueva tarea con ID autoincremental.
  - `get_all_tasks()`: devuelve todas las tareas.
  - `get_task_by_id(task_id)`: devuelve una tarea por ID.
  - `update_task(task_id, updated_task)`: actualiza una tarea existente.
  - `delete_task(task_id)`: elimina una tarea por ID.

- Clase LLMService: ubicada en `app/services/llm_service.py`. Definida como `class llm_service`, gestiona las interacciones con Azure OpenAI:
  - `generate_description(task_input)`: genera una descripción usando IA.
  - `categorize_task(task_input)`: categoriza la tarea usando IA.
  - `estimate_effort(task_input)`: estima el esfuerzo en horas.
  - `audit_task(task_input)`: genera análisis de riesgos y plan de mitigación.

## configuracion_llm

La configuración del LLM se encuentra en `app/core/llm_settings.json`. Debes configurar tus credenciales de Azure OpenAI:

```json
{
  "azure_openai": {
    "endpoint": "https://YOUR_AZURE_ENDPOINT.openai.azure.com/",
    "api_key": "YOUR_API_KEY"
  },
  "model_parameters": {
    "modelo": "YOUR_MODEL_DEPLOYMENT_NAME",
    "temperature": 0.7,
    "max_tokens": 1000,
    "top_p": 0.95,
    "frequency_penalty": 0.0,
    "presence_penalty": 0.0
  }
}
```

### campos_de_configuracion

| Campo | Descripción |
|-------|-------------|
| `endpoint` | URL de tu recurso Azure OpenAI (ej: `https://tu-recurso.openai.azure.com/`) |
| `api_key` | Clave de API de Azure OpenAI |
| `modelo` | Nombre del deployment de tu modelo en Azure (ej: `gpt-4o`, `gpt-35-turbo`) |
| `temperature` | Control de creatividad (0.0-1.0). Menor = más determinista |
| `max_tokens` | Máximo de tokens en la respuesta |
| `top_p` | Muestreo de núcleo (0.0-1.0) |
| `frequency_penalty` | Penalización por repetición de tokens (0.0-2.0) |
| `presence_penalty` | Penalización por presencia de tokens (0.0-2.0) |

## instalación_y_ejecución

### 1. crear_entorno_virtual

Desde la raíz del proyecto:

```bash
python -m venv venv
```

Activar el entorno (Windows PowerShell):

```bash
.\venv\Scripts\Activate.ps1
```

### 2. instalar_dependencias

```bash
pip install -r requirements.txt
```

### 3. configurar_azure_openai

Edita el archivo `app/core/llm_settings.json` con tus credenciales de Azure OpenAI.

### 4. ejecutar_la_api

```bash
uvicorn app.main:app --reload
```

La documentación Swagger estará disponible en:

- `http://127.0.0.1:8000/docs` (Swagger UI)
- `http://127.0.0.1:8000/redoc` (ReDoc)

## endpoints_disponibles

### endpoints_crud_tareas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/tasks` | Crear una nueva tarea |
| GET | `/tasks` | Obtener todas las tareas |
| GET | `/tasks/{task_id}` | Obtener una tarea por ID |
| PUT | `/tasks/{task_id}` | Actualizar una tarea |
| DELETE | `/tasks/{task_id}` | Eliminar una tarea |

### endpoints_ia

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/ai/tasks/describe` | Generar descripción con IA |
| POST | `/ai/tasks/categorize` | Categorizar tarea con IA |
| POST | `/ai/tasks/estimate` | Estimar esfuerzo con IA |
| POST | `/ai/tasks/audit` | Auditar riesgos con IA |

> **Nota sobre validación en endpoints de IA:** Los endpoints `/ai/tasks/*` tienen validación permisiva. Valores inválidos en campos como `effort_hours` (0, negativos, vacíos, texto) se convierten automáticamente a `null` para que la IA pueda procesarlos. Esto permite enviar tareas incompletas o con datos parciales para que la IA complete la información faltante.

## ejemplos_de_uso

### crear_tarea_completa

```bash
curl -X POST "http://127.0.0.1:8000/tasks" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "implementar_autenticacion_jwt",
    "description": "Implementar sistema de autenticación usando JWT",
    "priority": "alta",
    "effort_hours": 16.0,
    "status": "pendiente",
    "assigned_to": "desarrollador_backend",
    "category": "Backend",
    "risk_analysis": null,
    "risk_mitigation": null
  }'
```

### generar_descripcion_con_ia

```bash
curl -X POST "http://127.0.0.1:8000/ai/tasks/describe" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "optimizar_consultas_base_datos",
    "description": "",
    "priority": "media",
    "status": "pendiente",
    "assigned_to": "dba"
  }'
```

**Respuesta:**
```json
{
  "id": null,
  "title": "optimizar_consultas_base_datos",
  "description": "Esta tarea consiste en revisar y optimizar las consultas SQL existentes en la base de datos para mejorar el rendimiento general del sistema...",
  "priority": "media",
  "effort_hours": null,
  "status": "pendiente",
  "assigned_to": "dba",
  "category": null,
  "risk_analysis": null,
  "risk_mitigation": null
}
```

### categorizar_tarea_con_ia

```bash
curl -X POST "http://127.0.0.1:8000/ai/tasks/categorize" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "crear_tests_unitarios_api",
    "description": "Crear tests unitarios para validar todos los endpoints de la API",
    "priority": "media",
    "status": "pendiente",
    "assigned_to": "qa_engineer"
  }'
```

**Respuesta:**
```json
{
  "id": null,
  "title": "crear_tests_unitarios_api",
  "description": "Crear tests unitarios para validar todos los endpoints de la API",
  "priority": "media",
  "effort_hours": null,
  "status": "pendiente",
  "assigned_to": "qa_engineer",
  "category": "Testing",
  "risk_analysis": null,
  "risk_mitigation": null
}
```

### estimar_esfuerzo_con_ia

```bash
curl -X POST "http://127.0.0.1:8000/ai/tasks/estimate" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "migrar_base_datos_mongodb",
    "description": "Migrar todos los datos de PostgreSQL a MongoDB incluyendo scripts de transformación",
    "priority": "alta",
    "status": "pendiente",
    "assigned_to": "dba",
    "category": "Database"
  }'
```

**Respuesta:**
```json
{
  "id": null,
  "title": "migrar_base_datos_mongodb",
  "description": "Migrar todos los datos de PostgreSQL a MongoDB incluyendo scripts de transformación",
  "priority": "alta",
  "effort_hours": 32.0,
  "status": "pendiente",
  "assigned_to": "dba",
  "category": "Database",
  "risk_analysis": null,
  "risk_mitigation": null
}
```

### auditar_riesgos_con_ia

```bash
curl -X POST "http://127.0.0.1:8000/ai/tasks/audit" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "desplegar_produccion_microservicios",
    "description": "Desplegar la nueva versión de microservicios en el cluster de producción",
    "priority": "bloqueante",
    "effort_hours": 8.0,
    "status": "pendiente",
    "assigned_to": "devops_engineer",
    "category": "DevOps"
  }'
```

**Respuesta:**
```json
{
  "id": null,
  "title": "desplegar_produccion_microservicios",
  "description": "Desplegar la nueva versión de microservicios en el cluster de producción",
  "priority": "bloqueante",
  "effort_hours": 8.0,
  "status": "pendiente",
  "assigned_to": "devops_engineer",
  "category": "DevOps",
  "risk_analysis": "Riesgos identificados: 1. Tiempo de inactividad durante el despliegue que puede afectar a usuarios finales. 2. Incompatibilidad con versiones anteriores de la API...",
  "risk_mitigation": "Plan de mitigación: 1. Implementar estrategia blue-green deployment para minimizar tiempo de inactividad. 2. Realizar pruebas exhaustivas en ambiente de staging..."
}
```

## categorias_disponibles

Las categorías disponibles para las tareas son:

- `Frontend` - Desarrollo de interfaces de usuario
- `Backend` - Desarrollo de lógica de servidor
- `Testing` - Pruebas y QA
- `Infra` - Infraestructura
- `DevOps` - Operaciones y despliegue
- `Database` - Bases de datos
- `Security` - Seguridad
- `API` - Desarrollo de APIs
- `UI_UX` - Diseño de experiencia de usuario
- `Documentation` - Documentación
- `Architecture` - Arquitectura de software
- `Mobile` - Desarrollo móvil
- `Cloud` - Servicios en la nube
- `Analytics` - Análisis y métricas

## ejecutar_tests

```bash
pytest -v
```

Para ejecutar solo los tests de endpoints de IA:

```bash
pytest tests/test_ai_endpoints.py -v
```

## ejemplo_de_uso

## errores_comunes (índice_rápido)

- [errores_de_validación_422](#errores_de_validación_422)
- [valores_permitidos_y_validación](#valores_permitidos_y_validación)
- [errores_específicos_effort_hours](#errores_específicos_effort_hours)
- [errores_formato_campos_string](#errores_formato_campos_string)
- [errores_campos_vacíos](#errores_campos_vacíos)

### crear_una_tarea (POST `/tasks`)

```json
{
  "title": "tarea_de_ejemplo",
  "description": "descripcion_de_la_tarea",
  "priority": "alta",
  "effort_hours": 4.5,
  "status": "pendiente",
  "assigned_to": "juan_perez"
}
```

#### errores_de_validación_422

Errores de validación (422 Unprocessable Content):

- Si faltan campos requeridos en el cuerpo, la API devuelve un objeto con `msg` indicando cuáles faltan.
- Ejemplo de respuesta cuando faltan campos:

```json
{
  "msg": "Faltan los siguientes campos requeridos: description, priority, effort_hours, status, assigned_to"
}
```

Notas:
- El campo `id` no debe enviarse; se asigna automáticamente.
- Los valores de `priority` y `status` deben corresponder a los permitidos por el esquema.

#### valores_permitidos_y_validación

Valores permitidos y validación:

- `priority`: baja, media, alta, bloqueante
- `status`: pendiente, en_progreso, en_revision, completada

Si se envía un valor inválido, la API responde 422 (Unprocessable Content) con errores de validación estándar en `detail`.

Ejemplo de solicitud inválida (priority no permitido):

```json
{
  "title": "tarea_invalida",
  "description": "desc",
  "priority": "urgente",
  "effort_hours": 1.0,
  "status": "pendiente",
  "assigned_to": "alguien"
}
```

Ejemplo de respuesta (resumen):

```json
{
  "detail": [
    {
      "loc": ["body", "priority"],
      "msg": "Input should be 'baja' or 'media' or 'alta' or 'bloqueante'",
      "type": "literal_error"
    }
  ]
}
```

#### errores_específicos_effort_hours

Errores específicos para `effort_hours`:

- No numérico:

  Solicitud (ejemplo):

  ```json
  {
    "title": "tarea",
    "description": "desc",
    "priority": "alta",
    "effort_hours": "hola",
    "status": "pendiente",
    "assigned_to": "usuario"
  }
  ```

  Respuesta:

  ```json
  {
    "msg": "effort_hours debe ser numérico",
    "detail": [
      {
        "type": "float_type",
        "loc": ["body", "effort_hours"],
        "msg": "Input should be a valid number",
        "input": "hola"
      }
    ]
  }
  ```

- Menor o igual a cero:

  Solicitud (ejemplo):

  ```json
  {
    "title": "tarea",
    "description": "desc",
    "priority": "alta",
    "effort_hours": 0,
    "status": "pendiente",
    "assigned_to": "usuario"
  }
  ```

  Respuesta:

  ```json
  {
    "msg": "effort_hours debe ser mayor a 0",
    "detail": [
      {
        "type": "greater_than",
        "loc": ["body", "effort_hours"],
        "msg": "Input should be greater than 0",
        "input": 0
      }
    ]
  }
  ```

- JSON inválido (token sin comillas):

  Solicitud (ejemplo):

  ```json
  {"title":"x","description":"y","priority":"alta","effort_hours": ew, "status":"pendiente","assigned_to":"z"}
  ```

  Respuesta:

  ```json
  {
    "msg": "effort_hours debe ser numérico",
    "detail": [
      {
        "type": "json_invalid",
        "loc": ["body", 95],
        "msg": "JSON decode error",
        "ctx": {"error": "Expecting value"}
      }
    ]
  }
  ```

  #### errores_formato_campos_string

  Errores de formato en campos string (JSON inválido, valores sin comillas):

  - Si un campo de texto del esquema (`title`, `description`, `priority`, `status`, `assigned_to`) se envía sin comillas dobles en un JSON inválido, la API devuelve un 422 con un mensaje claro indicando el formato incorrecto.

  Ejemplos:

  - Priority sin comillas:

    Solicitud:

    ```json
    {"title":"x","description":"y","priority": urgente, "effort_hours": 1.0, "status":"pendiente","assigned_to":"z"}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "priority tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```

  - Title sin comillas:

    Solicitud:

    ```json
    {"title": x, "description":"y","priority":"alta", "effort_hours": 1.0, "status":"pendiente","assigned_to":"z"}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "title tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```

  - Status sin comillas:

    Solicitud:

    ```json
    {"title":"x","description":"y","priority":"alta", "effort_hours": 1.0, "status": pendiente, "assigned_to":"z"}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "status tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```

  Caso combinado (sin confusión con effort_hours):

  - Priority sin comillas y effort_hours válido:

    Solicitud:

    ```json
    {"title":"x","description":"y","priority": alta, "effort_hours": 4.5, "status":"pendiente","assigned_to":"z"}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "priority tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```
    Nota: No agrega "effort_hours debe ser numérico" porque `effort_hours` es un número válido (4.5).

  - Description sin comillas:

    Solicitud:

    ```json
    {"title":"x","description": descripcion_larga, "priority":"alta", "effort_hours": 1.0, "status":"pendiente","assigned_to":"z"}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "description tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```

  - Assigned_to sin comillas:

    Solicitud:

    ```json
    {"title":"x","description":"y","priority":"alta", "effort_hours": 1.0, "status":"pendiente","assigned_to": usuario_sin_comillas}
    ```

    Respuesta (resumen):

    ```json
    {
      "msg": "assigned_to tiene formato inválido: debe ser texto entre comillas dobles",
      "detail": [
        { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
      ]
    }
    ```

Nota de datos legados:
- Si existen tareas inválidas en `data/tasks_json.json` (por ejemplo, `effort_hours`=0), el sistema las omite al cargar para evitar errores.

#### errores_campos_vacíos

Errores de campos con valor vacío (JSON inválido con sintaxis `"campo": ,`):

- Si un campo se envía con valor vacío en formato JSON inválido, la API identifica específicamente el campo problemático.

Ejemplo - Category vacío:

Solicitud:

```json
{"title":"tarea","description":"desc","priority":"alta","effort_hours":4.5,"status":"pendiente","assigned_to":"usuario","category": ,"risk_analysis":null,"risk_mitigation":null}
```

Respuesta:

```json
{
  "msg": "category tiene valor vacío o formato inválido",
  "detail": [
    { "type": "json_invalid", "loc": ["body", ...], "msg": "JSON decode error" }
  ]
}
```

Nota: Este tipo de error aplica a cualquier campo que tenga la sintaxis `"campo": ,` o `"campo": }` en el JSON.

### leer_todas_las_tareas (GET `/tasks`)

Devuelve una lista con todas las tareas almacenadas.

### leer_una_tarea (GET `/tasks/{id}`)

Devuelve la tarea con el `id` indicado si existe.

### actualizar_una_tarea (PUT `/tasks/{id}`)

Recibe un cuerpo JSON con el mismo esquema que la creación y reemplaza los datos de la tarea indicada.

### eliminar_una_tarea (DELETE `/tasks/{id}`)

Elimina la tarea con el `id` indicado y devuelve una confirmación.

## pruebas_con_pytest

Para ejecutar las pruebas automatizadas:

```bash
pytest
```

Los tests incluyen la validación del mensaje de error en la creación de tareas cuando faltan campos requeridos.


