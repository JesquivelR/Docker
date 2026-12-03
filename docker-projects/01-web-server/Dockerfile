# Imagen de Nginx sin privilegios, con la versión fijada (rama principal, que ya incluye las correcciones de nginx)
FROM nginxinc/nginx-unprivileged:1.31.7-alpine3.24

# Actualiza los paquetes de Alpine para incluir las correcciones de seguridad
# publicadas después de construir la imagen base
USER root
RUN apk upgrade --no-cache
USER nginx

# El contenido se copia con el usuario nginx como propietario
COPY --chown=nginx:nginx index.html /usr/share/nginx/html/index.html

# Esta imagen escucha en el puerto 8080 y corre como usuario no root
EXPOSE 8080
USER nginx

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
