# Web de pedidos y gestión de stock de temporada

Aplicación web liviana de ventas conectada directamente a **Google Sheets** mediante **Google Apps Script**, pensada para administrar pedidos de temporada, costos, insumos y stock sin costo fijo de servidor ni base de datos dedicada.

## Problema y solución
En campañas estacionales de venta directa, levantar pedidos por chat dificulta saber qué falta producir, cuánto se invirtió y qué insumos comprar. Este proyecto conecta el catálogo web con una planilla estructurada que centraliza los pedidos y la operación diaria en tiempo real.

## Funcionalidades principales
- **Catálogo web editable** con fichas de producto e información de texto desacoplada por carpeta para facilitar cambios rápidos.
- **Registro automatizado de pedidos** desde la web hacia Google Sheets mediante Google Apps Script.
- **Seguimiento operativo en planilla:** pedidos pendientes y confirmados, registro de inversión diaria, recetas y listas de compra de insumos.
- **Costo de infraestructura nulo** combinando hosting estático con el ecosistema de Google Workspace.

## Arquitectura y stack
- **Frontend:** HTML, CSS y JavaScript desplegados en **Netlify**.
- **Integración y persistencia:** **Google Apps Script** como puente entre el formulario web y **Google Sheets**.
- **Control de versiones:** Git y GitHub.

## Configuración y privacidad
1. Crear una copia propia de la hoja de cálculo de estructura (pedidos, inversión, pendientes, compras y recetas) con datos de prueba.
2. Publicar el script de Google Apps Script como aplicación web y configurar la URL resultante en el frontend sin exponer planillas con datos personales reales.
3. Desplegar el directorio estático en Netlify.

> En la versión pública del repositorio no deben incluirse pedidos reales, datos de clientes ni endpoints de escritura apuntando a planillas en producción.

## Contacto
Desarrollado por **Santiago Lacourrege** — [github.com/SantiLacu](https://github.com/SantiLacu)
