# Proyecto Docker Integración Continua

## Descripción
Proyecto académico basado en integración continua utilizando Docker y GitHub.

## Herramientas utilizadas
- Docker
- GitHub
- Nginx
- MySQL

## Contenedores implementados
1. servidorweb (Nginx)
2. basedatos (MySQL)

## Red Docker
redproyecto

## Comandos utilizados

### Crear contenedor web
docker run -d --name servidorweb -p 80:80 nginx

### Crear contenedor base de datos
docker run -d --name basedatos -e MYSQL_ROOT_PASSWORD=12345 mysql

### Crear red Docker
docker network create redproyecto

### Conectar contenedores
docker network connect redproyecto servidorweb
docker network connect redproyecto basedatos
