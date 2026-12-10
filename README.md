# Informe ZOG 2026 · 2R Asesorías Integrales

Informe financiero interactivo (enero a noviembre de 2026) de ZOG SAS: dos sedes de restaurante, administración, horas extra, ventas, comparativo 2022-2026 y el proyecto de obra. Incluye un visor del libro de Excel original con las observaciones de 2R.

## Estructura

- `index.html`: la página completa (HTML, CSS y JavaScript, sin dependencias de compilación).
- `data.json`: cifras extraídas del libro `INFORME_ZOG_2026.xlsx` y el contenido de sus 9 hojas.
- `vercel.json`: sitio estático, sin indexación en buscadores.

## Ver en local

```bash
python3 -m http.server 8000
```

Luego abrir http://localhost:8000. Abrir `index.html` con doble clic no funciona porque la página carga `data.json` con `fetch`.

## Deploy

Proyecto estático en Vercel: framework "Other", sin comando de build, directorio de salida la raíz.

## Confidencialidad

Contiene información financiera del cliente y nombres de trabajadores con sus pagos de horas extra. El repositorio debe ser privado y el deploy debe tener protección de acceso.
