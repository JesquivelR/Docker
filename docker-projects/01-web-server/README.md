# Servidor web con Nginx y Docker

Servidor web estático: una imagen de Nginx que sirve una página HTML propia. Sirve como ejemplo mínimo para empaquetar contenido estático en un contenedor y publicarlo con Docker Compose.

## Arquitectura

```
navegador --> localhost:8080 --> contenedor nginx-server (puerto 8080) --> /usr/share/nginx/html/index.html
```

## Estructura

```
01-web-server/
├── Dockerfile           # Imagen de Nginx sin privilegios (usuario no root) con la página copiada
├── index.html           # Página que sirve el contenedor
└── docker-compose.yml   # Servicio nginx-server, puerto 8080 del host al 8080 del contenedor
```

## Requisitos

- Docker Engine 24 o superior.
- Docker Compose v2.

## Cómo ejecutarlo

1. Entra a la carpeta del proyecto:
   ```bash
   cd docker-projects/01-web-server
   ```
2. Construye la imagen y levanta el servicio:
   ```bash
   docker compose up -d --build
   ```
3. Abre `http://localhost:8080` en el navegador o prueba desde la terminal:
   ```bash
   curl -I http://localhost:8080
   ```
4. Para detenerlo:
   ```bash
   docker compose down
   ```

## Cómo personalizarlo

Edita `index.html` y vuelve a construir la imagen:

```bash
docker compose up -d --build
```

## Costos

Corre en local, sin costos de nube.
