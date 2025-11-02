# 🧩 02 — Instalación de Flowise en Easypanel

## Paso 1: Crear el servicio Flowise

1. Entra a **Easypanel** → selecciona o crea un proyecto (p. ej. “IA”).  
2. Pulsa **+ Add Service** → elige **Docker Container** o **Custom**.
3. Completa los campos:

| Campo | Valor |
|--------|--------|
| **Name** | flowise |
| **Docker Image** | flowiseai/flowise |
| **Internal Port** | 3000 |
| **Command** | *(vacío)* |

4. Añade **Variables de entorno:**

| Variable | Valor | Descripción |
|-----------|--------|-------------|
| PORT | 3000 | Puerto interno |
| FLOWISE_USERNAME | admin | Usuario de acceso |
| FLOWISE_PASSWORD | una_clave_segura | Contraseña |
| DATABASE_PATH | /root/.flowise | Base de datos persistente |
| APIKEY_PATH | /root/.flowise | Claves persistentes |

5. En **Volumes**, añade:
   - Host Path: `/home/easypanel/flowise_data`
   - Container Path: `/root/.flowise`

6. Guarda y **Deploy**.  
Flowise quedará ejecutándose en el puerto interno `3000`.
