# 🔒 04 — Asociación de Dominio y Activación de SSL

## Paso 3: Vincular dominio en Easypanel

1. En **Easypanel**, abre el servicio `flowise`.  
2. Ve a la pestaña **Domains** → **Add Domain**.  
3. Introduce:  
   ```
   flowise.midominio.com
   ```
4. Espera a que aparezca el icono ✅ indicando resolución correcta.

## Paso 4: Activar HTTPS

1. En el dominio agregado, activa **Enable SSL**.  
2. (Opcional) Marca **Force HTTPS** para redirección automática.  
3. Easypanel generará el certificado Let’s Encrypt.

Accede a:
```
https://flowise.midominio.com
```
Inicia sesión con el usuario y contraseña definidos en las variables.
