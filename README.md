# Fastapi-Curso

> **Proyecto de práctica.** Ejercicios que hice mientras aprendía **Python** y **FastAPI**. No es una aplicación de producción: el objetivo es mostrar que entiendo los fundamentos de una API REST.

## Qué practiqué

- Crear una aplicación con `FastAPI()` y definir rutas `GET` y `PUT`.
- **Parámetros de ruta** con tipo (`/items/{item_id}` con `item_id: int`).
- **Parámetros de consulta** opcionales (`q`) y obligatorios (`operado_1`, `operado_2`).
- **Modelo de datos con Pydantic** (`Item`) para validar el cuerpo JSON de una petición.
- Validación automática: si falta un campo o el tipo no coincide, FastAPI responde `422` con el detalle del error.
- Documentación interactiva generada automáticamente (Swagger UI en `/docs`).

## Stack

- Python 3
- FastAPI
- Pydantic
- Uvicorn (servidor ASGI)

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/` | Respuesta de prueba `{"Hello": "World"}` |
| `GET` | `/hola` | Respuesta de prueba `{"hola": "Mundo"}` |
| `GET` | `/items/{item_id}` | Devuelve el `item_id` (entero) y el parámetro opcional `q` |
| `GET` | `/calculadora` | Suma dos números recibidos como `operado_1` y `operado_2` |
| `PUT` | `/items/{item_id}` | Recibe un `Item` en JSON (`name`, `price`, `is_offer` opcional) y devuelve su nombre e id |

## Cómo instalarlo y ejecutarlo

Requisitos: Python 3 (verificado con Python 3.13, FastAPI 0.168 y Uvicorn 0.56).

```bash
git clone https://github.com/angeldavid23/Fastapi-Curso.git
cd Fastapi-Curso
```

Crear y activar un entorno virtual:

```bash
python -m venv .venv
```

```bash
# Linux / macOS
source .venv/bin/activate
```

```powershell
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Instalar dependencias y levantar el servidor:

```bash
pip install -r requirements.txt
```

```bash
uvicorn main:app --reload
```

La API queda en `http://127.0.0.1:8000` y la documentación interactiva en `http://127.0.0.1:8000/docs`.

## Ejemplos de petición y respuesta

Los siguientes ejemplos se verificaron ejecutando la API en local.

**Actualizar un item (`PUT` con cuerpo validado por Pydantic):**

```bash
curl -X PUT http://127.0.0.1:8000/items/5 \
  -H "Content-Type: application/json" \
  -d '{"name": "Camisa", "price": 150.0, "is_offer": true}'
```

Respuesta (`200 OK`):

```json
{"item_name": "Camisa", "item_id": 5}
```

**Validación automática** — si falta un campo obligatorio (`price`):

```bash
curl -X PUT http://127.0.0.1:8000/items/5 \
  -H "Content-Type: application/json" \
  -d '{"name": "Camisa"}'
```

Respuesta (`422 Unprocessable Entity`):

```json
{"detail": [{"type": "missing", "loc": ["body", "price"], "msg": "Field required", "input": {"name": "Camisa"}}]}
```

**Parámetros de consulta:**

```bash
curl "http://127.0.0.1:8000/calculadora?operado_1=2.5&operado_2=4"
```

Respuesta (`200 OK`):

```json
{"suma": 6.5}
```

## Estructura

```
Fastapi-Curso/
├── main.py           # Aplicación FastAPI con todas las rutas y el modelo Item
├── requirements.txt  # Dependencias
└── README.md
```

## Autor

Angel Alvarez — [@angeldavid23](https://github.com/angeldavid23)
