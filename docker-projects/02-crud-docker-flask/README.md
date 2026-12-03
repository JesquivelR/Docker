# API CRUD con Flask, PostgreSQL y Docker

API REST hecha con Flask que administra propietarios y vehículos sobre PostgreSQL. La aplicación y la base de datos corren en contenedores levantados con Docker Compose.

## Arquitectura

```
cliente (curl) --> flask_app (puerto 4000) --> flask_db (PostgreSQL, puerto 5432)
                                                  |
                                           volumen pgdata
```

- `flask_app`: aplicación Flask construida desde el `Dockerfile` local.
- `flask_db`: PostgreSQL con los datos guardados en el volumen `pgdata`.
- La aplicación recibe la cadena de conexión por la variable de entorno `DB_URL`, que Compose arma con las variables de `.env` (ese archivo no se versiona; `.env.example` es la plantilla).

## Estructura

```
02-crud-docker-flask/
├── app.py               # Aplicación Flask: modelos y rutas
├── diagrams/            # Diagrama entidad-relación
├── .env.example         # Plantilla de variables (copiar a .env)
├── docker-compose.yml   # Servicios flask_app y flask_db
├── Dockerfile           # Imagen multi-stage, usuario no root y gunicorn
└── requirements.txt     # Dependencias de Python
```

## Requisitos

- Docker Engine 24 o superior.
- Docker Compose v2.
- `curl` para probar los endpoints.

## Cómo ejecutarlo

1. Entra a la carpeta del proyecto:
   ```bash
   cd docker-projects/02-crud-docker-flask
   ```
2. Crea el archivo de variables a partir del ejemplo y cambia la contraseña:
   ```bash
   cp .env.example .env
   ```
3. Construye y levanta los servicios (la API espera a que PostgreSQL esté saludable):
   ```bash
   docker compose up -d --build
   ```
4. Comprueba que responde y que los healthchecks están en `healthy`:
   ```bash
   curl http://localhost:4000/test
   docker compose ps
   ```
5. Para detenerlo (con `-v` también se borran los datos):
   ```bash
   docker compose down
   ```

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/owners` | Crea un propietario |
| GET | `/owners/<id>` | Consulta un propietario |
| POST | `/vehicles` | Crea un vehículo asociado a un propietario |
| GET | `/vehicles` | Lista los vehículos |
| PUT | `/vehicles/<id>` | Actualiza un vehículo |
| DELETE | `/vehicles/<id>` | Elimina un vehículo |
| GET | `/test` | Verifica que la aplicación responde |

## Ejemplos con curl

Crear un propietario:

```bash
curl -X POST http://localhost:4000/owners \
  -H "Content-Type: application/json" \
  -d '{"name": "Ana Demo", "email": "ana@example.com"}'
```

Crear un vehículo:

```bash
curl -X POST http://localhost:4000/vehicles \
  -H "Content-Type: application/json" \
  -d '{"brand": "Toyota", "model": "Corolla", "year": 2020,
       "specifications": {"color": "rojo", "engine": "hibrido"}, "owner_id": 1}'
```

Listar vehículos:

```bash
curl http://localhost:4000/vehicles
```

Actualizar un vehículo:

```bash
curl -X PUT http://localhost:4000/vehicles/1 \
  -H "Content-Type: application/json" \
  -d '{"brand": "Honda", "model": "Civic", "year": 2022,
       "specifications": {"color": "azul", "engine": "gasolina"}}'
```

Eliminar un vehículo:

```bash
curl -X DELETE http://localhost:4000/vehicles/1
```

## Modelo de datos

![Diagrama entidad-relación](./diagrams/Entity%20Relationship%20Diagram.jpg)

- `Owner`: `id`, `name`, `email`. Un propietario puede tener varios vehículos.
- `Vehicle`: `id`, `brand`, `model`, `year`, `specifications`, `owner_id`. Cada vehículo pertenece a un propietario.

## Costos

Corre en local, sin costos de nube.
