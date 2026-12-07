# Frontend Drop Zone CR

Aplicacion React + Vite del storefront y del panel administrativo.

## Alcance

Este repositorio contiene únicamente el frontend React/Vite de Drop Zone CR.
El backend Express/MySQL se mantiene en el repositorio `Drop-con-backend-actualizado`.

## Desarrollo

```powershell
npm ci
npm run dev
```

El proxy local espera el backend Express en `http://127.0.0.1:4000`. Configurá `VITE_ADMIN_API_URL` en `.env` únicamente cuando uses un backend remoto o un despliegue de producción. No guardes credenciales en este repositorio.

Para ejecutar el catálogo de demostración local:

```powershell
npm run api:catalog
```

Para las funciones administrativas, levantá el backend desde su repositorio independiente o configurá una URL HTTPS en `VITE_ADMIN_API_URL`.

## Verificacion

```powershell
npm run build
npm test
```
