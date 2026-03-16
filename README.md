# Flaskr - Docker Practice

App de blog en Flask containerizada con Docker como práctica de DevOps.

Este proyecto toma la app de ejemplo oficial de Flask (Flaskr) disponible en
el repositorio de Pallets y la containeriza con Docker como ejercicio práctico
de containerización.

Repositorio original: https://github.com/pallets/flask/tree/main/examples/tutorial

## Stack
- Python
- Flask
- SQLite
- Docker

## Cómo correrlo

1. Clonar el repositorio
2. Construir la imagen:
docker build -t flaskr-app .

3. Correr el contenedor:
docker run -p 5000:5000 flaskr-app

4. Acceder a:
http://localhost:5000