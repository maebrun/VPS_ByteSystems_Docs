# 🌐 03 — Configuración DNS en Hostinger

## Paso 2: Crear subdominio para Flowise

1. Entra a **Hostinger → Dominios → DNS**.  
2. Añade un **registro A**:

| Tipo | Nombre | Valor | TTL |
|------|---------|--------|-----|
| A | flowise | IP pública del VPS | 3600 |

📌 Ejemplo:  
`flowise.midominio.com → 123.45.67.89`

3. Espera entre **5 y 30 minutos** hasta que el DNS propague.  
Puedes comprobar con:
```bash
nslookup flowise.midominio.com
ping flowise.midominio.com
```

Una vez resuelva correctamente, sigue con la asociación del dominio en Easypanel.
