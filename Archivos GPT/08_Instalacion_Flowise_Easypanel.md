# 🚀 Guía completa: Añadir **Flowise** en Ubuntu + **Easypanel** (VPS Hostinger) con dominio y SSL

**Versión:** 1.0 — 30/10/2025  
**Autor:** Miguel Ángel (con asistencia de ChatGPT)  
**Ámbito:** VPS Hostinger (Ubuntu 24.04) con **Easypanel** ya instalado

---

## 🧭 Objetivo
Dejar **Flowise** funcionando como servicio dentro de **Easypanel**, con:
- Despliegue limpio vía contenedor Docker
- Dominio propio gestionado desde **Hostinger DNS**
- **SSL** automático (Let’s Encrypt) mediante Easypanel
- Persistencia de datos (volúmenes) y credenciales seguras
- Pasos de verificación, backup y resolución de problemas

Ruta final esperada (ejemplo):
```
https://flowise.midominio.com
```

---

## 📦 Qué es Flowise (contexto rápido)
**Flowise** es una app Node.js para construir y orquestar flujos de IA (UI web). Está preparada para ejecutarse en **Docker**, por lo que encaja perfectamente con **Easypanel**.

---

## ✅ Requisitos previos
- VPS en **Hostinger** (Ubuntu 22.04/24.04) con **IP pública fija**.
- **Easypanel** instalado y accesible (ej.: `https://<IP o dominio panel>:3000`).  
- Acceso al **Panel DNS de Hostinger** para crear registros.  
- Dominio (ej.: `midominio.com`).  
- (Opcional) Acceso SSH al VPS para comprobaciones avanzadas.

---

# PARTE A — Instalación de Flowise dentro de Easypanel (UI)

## 1) Crear el servicio en Easypanel
1. Entra en **Easypanel** → selecciona tu **Proyecto** (o crea uno, p.e. `IA`).  
2. **Add Service** → **Docker Container** (o **Custom**, según versión).  
3. Configura los campos básicos:

   - **Name:** `flowise`  
   - **Docker Image:** `flowiseai/flowise`  
   - **Internal Port:** `3000`  
   - **Command:** _(vacío; no necesario)_

4. **Variables de entorno** (Environment Variables):

   | Variable            | Valor sugerido            | Notas |
   |---------------------|---------------------------|-------|
   | `PORT`              | `3000`                    | Puerto interno de la app |
   | `FLOWISE_USERNAME`  | `admin`                   | Usuario de login |
   | `FLOWISE_PASSWORD`  | `pon_aqui_una_clave_segura` | **Cámbiala** por una fuerte |
   | `DATABASE_PATH`     | `/root/.flowise`          | Persistencia |
   | `APIKEY_PATH`       | `/root/.flowise`          | Persistencia |

5. **Volumes** → añade persistencia:
   - Tipo: **Host Path**  
   - **Host Path:** `/home/easypanel/flowise_data`  
   - **Container Path:** `/root/.flowise`

6. **Deploy** (Desplegar).  
   Al finalizar, Flowise queda escuchando internamente en el **puerto 3000** del contenedor.

> 💡 *Nota:* también podrías exponer un puerto host (p.e. 3001) temporalmente para probar, pero si vas a usar el proxy de dominio de Easypanel, no es necesario.

---

# PARTE B — DNS en Hostinger (subdominio hacia tu VPS)

## 2) Crear el subdominio en Hostinger
1. Panel de **Hostinger → Dominios → DNS**.  
2. Añade un **Registro A**:

   | Tipo | Nombre   | Valor                     | TTL  |
   |------|----------|---------------------------|------|
   | A    | `flowise`| **IP pública del VPS**    | 3600 |

   Resultado: `flowise.midominio.com → <IP del VPS>`

3. Espera la **propagación DNS** (suele ser 5–30 min).

---

# PARTE C — Dominio y SSL en Easypanel

## 3) Vincular el dominio al servicio
1. En **Easypanel**, entra en el servicio `flowise`.  
2. Pestaña **Domains** → **Add Domain**.  
3. Introduce: `flowise.midominio.com`.  
4. Verifica que aparece en **verde** (resolución correcta a tu VPS).

## 4) Activar HTTPS (Let’s Encrypt)
1. En el dominio dentro del servicio, activa **Enable SSL**.  
2. (Opcional pero recomendado) activa **Force HTTPS**.  
3. Easypanel solicitará y renovará el certificado de **Let’s Encrypt** automáticamente.

**Acceso final:**
```
https://flowise.midominio.com
```
Login con:
- **Usuario:** `admin`
- **Contraseña:** la que definiste en `FLOWISE_PASSWORD`

---

# PARTE D — Opción alternativa (Docker por consola)

> Útil si prefieres control total o quieres probar rápido por SSH.
> Después podrás **“importar”** el contenedor en Easypanel (si tu versión lo soporta) o simplemente gestionarlo externamente.

```bash
docker run -d \
  --name flowise \
  -p 3001:3000 \
  -v /home/easypanel/flowise_data:/root/.flowise \
  -e FLOWISE_USERNAME=admin \
  -e FLOWISE_PASSWORD='tu_clave_segura' \
  -e PORT=3000 \
  flowiseai/flowise
```

- Acceso temporal: `http://<IP-del-VPS>:3001`  
- Luego, en Easypanel → **Add Existing Container** (si disponible) → asigna **dominio y SSL** como en la Parte C.

---

# PARTE E — Buenas prácticas, seguridad y backups

## 5) Seguridad básica
- Usa una **contraseña robusta** en `FLOWISE_PASSWORD`.  
- Activa **Force HTTPS** para evitar tráfico en claro.  
- Mantén tu VPS actualizado: `sudo apt update && sudo apt upgrade -y`.  
- Haz copias del volumen de datos.

## 6) Backup rápido del volumen
Copia comprimida del volumen de Flowise (en el VPS):
```bash
sudo tar -czf /home/easypanel/backups/flowise_$(date +%F).tar.gz -C /home/easypanel flowise_data
```
> Programa este comando con `cron` si deseas backups automáticos.

## 7) Actualizar Flowise
En Easypanel (redeploy pull):
- Detén el servicio, forzar **pull** de imagen y vuelve a **deploy**.  
Por consola (si usaste `docker run`):
```bash
docker pull flowiseai/flowise
docker stop flowise && docker rm flowise
# Reejecuta el docker run original (misma ruta de volumen)
```

---

# PARTE F — Verificaciones y diagnóstico

## 8) Comprobaciones útiles
- DNS desde tu PC:
  ```powershell
  nslookup flowise.midominio.com
  ping flowise.midominio.com
  ```
- En el VPS:
  ```bash
  curl -I http://localhost:3000
  docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
  docker logs --tail=200 flowise
  ```

## 9) Problemas comunes y soluciones
| Síntoma | Causa probable | Solución |
|---|---|---|
| `404/502` al abrir dominio | Proxy aún no configurado o servicio caído | Verifica **Domains** en Easypanel y que el contenedor esté **running** |
| SSL falla al emitir | DNS no propagado o dominio no apunta al VPS | Revisa **Registro A** en Hostinger; espera propagación y reintenta |
| Olvidé la contraseña | `FLOWISE_PASSWORD` no coincide | Cambia variable en Easypanel → **Redeploy** |
| Datos perdidos tras reinicio | Sin volumen persistente | Asegura `Host Path` → `/home/easypanel/flowise_data` → redeploy |

---

# PARTE G — (Opcional) Plantilla docker-compose (referencia)

> Para despliegues “as code” o si tu flujo usa stacks YAML.  
> **Nota:** Easypanel gestiona internamente su propio stack; esto sirve como referencia o despliegue externo.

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
    # Si deseas probar sin proxy:
    # ports:
    #   - "3001:3000"
```

Archivo `.env` (ejemplo):
```
FLOWISE_PASSWORD=pon_aqui_una_clave_muy_segura
```

---

# PARTE H — Checklist final (pasos rápidos)
- [ ] Crear servicio `flowise` en Easypanel con imagen `flowiseai/flowise` y puerto interno `3000`.  
- [ ] Añadir variables de entorno (`PORT`, `FLOWISE_USERNAME`, `FLOWISE_PASSWORD`, `DATABASE_PATH`, `APIKEY_PATH`).  
- [ ] Añadir volumen persistente `/home/easypanel/flowise_data:/root/.flowise`.  
- [ ] **Deploy** correcto (logs sin errores).  
- [ ] En Hostinger DNS: Registro **A** `flowise` → IP del VPS.  
- [ ] En Easypanel → **Domains**: `flowise.midominio.com` añadido.  
- [ ] Activar **Enable SSL** y **Force HTTPS**.  
- [ ] Probar acceso `https://flowise.midominio.com` y login.  
- [ ] Programar **backup** del volumen.  
- [ ] Documentar credenciales y cambios en tu repositorio/MD interno.

---

## 🗂 Recomendación de nombre de archivo
Guárdalo en tu proyecto como:
```
08_Instalacion_Flowise_Easypanel.md
```
o dentro de tu índice maestro `00_Indice_General_VPS.md`.

---

## 📌 Notas adicionales que comentamos
- Integración **idéntica** a como tienes **n8n**: subdominio dedicado, proxy de Easypanel y SSL automático.  
- Puedes replicar el patrón de subdominios:  
  - `n8n.server.byte.systems`  
  - `flowise.server.byte.systems`  
  - `chat.server.byte.systems` (Chatwoot), etc.  
- Mantén la **higiene DNS** y documenta cada servicio en tu índice para escalabilidad.  

---

### © byte.systems — Infraestructura modular, limpia y escalable
