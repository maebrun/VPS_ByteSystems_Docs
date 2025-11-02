# 🧱 08 — Plantilla docker-compose (Referencia)

```yaml
version: "3.8"

services:
  flowise:
    image: flowiseai/flowise:latest
    container_name: flowise
    environment:
      - PORT=3000
      - FLOWISE_USERNAME=admin
      - FLOWISE_PASSWORD=${FLOWISE_PASSWORD:?definir_en_.env}
      - DATABASE_PATH=/root/.flowise
      - APIKEY_PATH=/root/.flowise
    volumes:
      - /home/easypanel/flowise_data:/root/.flowise
    restart: unless-stopped
    expose:
      - "3000"
```

Archivo `.env` ejemplo:
```
FLOWISE_PASSWORD=clave_segura
```
