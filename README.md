# Proyectos con Docker

Colección de proyectos pequeños para practicar contenedores, Docker Compose y buenas prácticas de empaquetado. Cada proyecto vive en su propia carpeta con su README, su `Dockerfile` y su `docker-compose.yml`.

## Proyectos

| Proyecto | Descripción | Tecnologías |
|----------|-------------|-------------|
| [01-web-server](./docker-projects/01-web-server) | Servidor web estático con una página HTML personalizada | Docker, Docker Compose, Nginx, HTML |
| [02-crud-docker-flask](./docker-projects/02-crud-docker-flask) | API CRUD de propietarios y vehículos con base de datos relacional | Docker, Docker Compose, Flask, PostgreSQL |

## Requisitos

- Docker Engine 24 o superior.
- Docker Compose v2 (el comando `docker compose`).

## Cómo usar el repositorio

1. Clona el repositorio y entra a la carpeta del proyecto que quieras probar:
   ```bash
   git clone https://github.com/JesquivelR/Docker.git
   cd Docker/docker-projects/01-web-server
   ```
2. Sigue los pasos del README de cada proyecto.
3. Al terminar, baja los contenedores con `docker compose down` (agrega `-v` si también quieres borrar los volúmenes).

## Costos

Todo corre en la máquina local, así que no hay costos de nube.
