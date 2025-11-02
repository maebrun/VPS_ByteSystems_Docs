# 🔐 06 — Seguridad, Backup y Actualización

## Seguridad básica
- Usa contraseñas fuertes en `FLOWISE_PASSWORD`.
- Habilita **Force HTTPS**.
- Mantén actualizado el VPS:
  ```bash
  sudo apt update && sudo apt upgrade -y
  ```

## Backup del volumen
```bash
sudo tar -czf /home/easypanel/backups/flowise_$(date +%F).tar.gz -C /home/easypanel flowise_data
```
💡 Programa con `cron` para copias automáticas.

## Actualizar Flowise
En Easypanel:
- Detén el servicio → **Force pull** → **Deploy**.

Por consola:
```bash
docker pull flowiseai/flowise
docker stop flowise && docker rm flowise
docker run ... (mismo comando original)
```
