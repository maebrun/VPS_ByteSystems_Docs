# 💻 05 — Instalación Alternativa mediante Docker (CLI)

Si prefieres hacerlo desde la consola SSH:

```bash
docker run -d   --name flowise   -p 3001:3000   -v /home/easypanel/flowise_data:/root/.flowise   -e FLOWISE_USERNAME=admin   -e FLOWISE_PASSWORD=tu_clave_segura   -e PORT=3000   flowiseai/flowise
```

🔹 Acceso temporal:  
`http://<IP-del-VPS>:3001`

Después, en Easypanel → **Add Existing Container**, puedes asignarle el dominio y SSL igual que en la interfaz.
