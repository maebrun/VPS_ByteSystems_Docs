# 🔍 07 — Verificación y Diagnóstico

## Comprobaciones rápidas
```bash
nslookup flowise.midominio.com
ping flowise.midominio.com
curl -I http://localhost:3000
docker ps
docker logs --tail=200 flowise
```

## Problemas comunes

| Síntoma | Causa | Solución |
|---------|--------|-----------|
| 404/502 en dominio | Proxy sin configurar | Revisa Domains en Easypanel |
| SSL falla | DNS sin propagar | Espera y reintenta emisión |
| Olvido de contraseña | Variable incorrecta | Cambiar `FLOWISE_PASSWORD` y redeploy |
| Datos perdidos | Falta de volumen persistente | Añadir `/home/easypanel/flowise_data` |
