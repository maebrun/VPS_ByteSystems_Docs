# ⚙️ 01 — Requisitos y Objetivo del Despliegue de Flowise

## 🎯 Objetivo
Integrar **Flowise** como servicio dentro de **Easypanel**, desplegado en un **VPS Hostinger (Ubuntu)**, con dominio y certificado SSL automático.

Resultado esperado:
```
https://flowise.midominio.com
```

## 📋 Requisitos previos
- VPS **Hostinger Ubuntu 24.04** con IP pública fija.
- **Easypanel** instalado y accesible (p. ej. `https://<IP>:3000`).
- Acceso a **panel DNS de Hostinger**.
- Dominio gestionado por Hostinger (`midominio.com`).
- Usuario con permisos `sudo` o acceso root vía SSH.
