# 🧠 PROYECTO: INSTALACIÓN DE FLOWISE EN VPS HOSTINGER (EASYPANEL)
**Versión:** 1.0 — Octubre 2025  
**Autor:** Miguel Ángel  
**Colaboración técnica:** ChatGPT  

---

## 📘 00. ÍNDICE GENERAL

| Nº | Archivo `.md` | Descripción | Estado |
|----|----------------|-------------|--------|
| 00 | [00_Indice_Instalacion_Flowise.md](./Flowise_Easypanel_MD/00_Indice_Instalacion_Flowise.md) | Índice general del proyecto Flowise | ✅ |
| 01 | [01_Requisitos_y_Objetivo_Flowise.md](./Flowise_Easypanel_MD/01_Requisitos_y_Objetivo_Flowise.md) | Requisitos previos y objetivo del despliegue | ✅ |
| 02 | [02_Instalacion_Flowise_Easypanel.md](./Flowise_Easypanel_MD/02_Instalacion_Flowise_Easypanel.md) | Creación del servicio Flowise en Easypanel | ✅ |
| 03 | [03_Config_DNS_Hostinger_Flowise.md](./Flowise_Easypanel_MD/03_Config_DNS_Hostinger_Flowise.md) | Configuración DNS en Hostinger | ✅ |
| 04 | [04_Dominio_y_SSL_Easypanel_Flowise.md](./Flowise_Easypanel_MD/04_Dominio_y_SSL_Easypanel_Flowise.md) | Asociación de dominio y activación SSL | ✅ |
| 05 | [05_Docker_Consola_Flowise.md](./Flowise_Easypanel_MD/05_Docker_Consola_Flowise.md) | Instalación alternativa mediante Docker (CLI) | ✅ |
| 06 | [06_Seguridad_Backup_Actualizacion_Flowise.md](./Flowise_Easypanel_MD/06_Seguridad_Backup_Actualizacion_Flowise.md) | Seguridad, backup y actualizaciones | ✅ |
| 07 | [07_Verificacion_y_Diagnostico_Flowise.md](./Flowise_Easypanel_MD/07_Verificacion_y_Diagnostico_Flowise.md) | Verificación, logs y diagnóstico | ✅ |
| 08 | [08_DockerCompose_Referencia_Flowise.md](./Flowise_Easypanel_MD/08_DockerCompose_Referencia_Flowise.md) | Plantilla docker-compose de referencia | ✅ |
| 09 | [09_Checklist_Resumen_Flowise.md](./Flowise_Easypanel_MD/09_Checklist_Resumen_Flowise.md) | Checklist final y resumen | ✅ |

---

## 📂 Estructura recomendada de carpetas

```
/Documentacion_VPS/
 ├── 00_Indice_General_VPS.md
 ├── 01_Infraestructura_VPS_Hostinger.md
 ├── 02_Configuracion_DNS_Hostinger.md
 ├── 03_Verificacion_Propagacion_DNS.md
 ├── 04_Config_Easypanel_Servicios.md
 ├── 05_Gestion_Subdominios_Servicios.md
 ├── 06_SSH_y_Claves_Seguridad.md
 ├── 07_Seguridad_y_Backups.md
 ├── Flowise_Easypanel_MD/
 │    ├── 00_Indice_Instalacion_Flowise.md
 │    ├── 01_Requisitos_y_Objetivo_Flowise.md
 │    ├── 02_Instalacion_Flowise_Easypanel.md
 │    ├── 03_Config_DNS_Hostinger_Flowise.md
 │    ├── 04_Dominio_y_SSL_Easypanel_Flowise.md
 │    ├── 05_Docker_Consola_Flowise.md
 │    ├── 06_Seguridad_Backup_Actualizacion_Flowise.md
 │    ├── 07_Verificacion_y_Diagnostico_Flowise.md
 │    ├── 08_DockerCompose_Referencia_Flowise.md
 │    └── 09_Checklist_Resumen_Flowise.md
 └── Infraestructura_VPS_ByteSystems_v2.md
```

---

## 📎 Observaciones finales

- Este módulo “Flowise” se integra dentro del bloque de **servicios IA** del VPS.  
- Sigue el mismo patrón que otros servicios (n8n, Chatwoot, etc.):  
  - Subdominio propio gestionado desde Hostinger  
  - Proxy interno + SSL automático en Easypanel  
  - Documentación separada por pasos  

---

### 🔗 Archivo sugerido
Guárdalo como:

```
00_Indice_Instalacion_Flowise.md
```
