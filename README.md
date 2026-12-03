# Tienda Huilense de Carlos Gutierrez

Aplicación web fullstack contenerizada con Docker Compose para el proyecto final del curso **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA · CIES · Regional Huila · Ficha 3663942).

La solución integra cuatro servicios orquestados en una red interna automática:
- **frontend**: interfaz web en React + Vite compilada con build multi-etapa y servida con Nginx (`nginx:1.27-alpine`).
- **backend**: API REST en Node.js + Express (`node:20-alpine`) conectada a MySQL con reintentos de conexión.
- **db**: base de datos MySQL 8.4 con persistencia en volumen con nombre (`datos`) y `healthcheck`, sin exponer su puerto al host.
- **adminer**: cliente web para administrar y consultar la base de datos desde el puerto `8081`.

## Requisitos

- Docker y Docker Compose (Docker Desktop o Docker Engine + Compose v2+)

## Cómo desplegar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/TheCarlosS5/tienda-huilense-docker.git
   cd tienda-huilense-docker
   ```
2. Copiar `.env.example` a `.env` y completar los valores:
   ```bash
   cp .env.example .env
   ```
3. Ejecutar:
   ```bash
   docker compose up -d --build
   ```
4. Abrir en el navegador:
   - Aplicación web: `http://localhost:8080`
   - API (healthcheck): `http://localhost:3000/api/health`
   - Adminer (cliente de base de datos): `http://localhost:8081` (Servidor: `db`, Usuario: `root`, Base de datos: `tienda`)

## Servicios y puertos

| Servicio | Imagen / Build | Puerto en host | Puerto interno |
|---|---|---|---|
| `frontend` | `thecarlos55/web-tienda:3.0` (`./frontend`) | `8080` | `80` |
| `backend` | `thecarlos55/api-tienda:3.0` (`./backend`) | `3000` | `3000` |
| `db` | `mysql:8.4` | *(no publicado)* | `3306` |
| `adminer` | `adminer:latest` | `8081` | `8080` |

## Imágenes en Docker Hub

- https://hub.docker.com/r/thecarlos55/api-tienda
- https://hub.docker.com/r/thecarlos55/web-tienda

## Autor

Carlos Stiven Gutierrez Ramirez · Ficha de origen 3407799 · Curso Docker Ficha 3663942
