# Meal Plan - Jhon & Ana (Static Site)

**Qué es**: Sitio estático mobile-first con `index.html` + carpeta `img/` de imágenes.

## Despliegue rápido en Vercel (sin build)
1. Crea un repositorio vacío y sube estos archivos tal cual:
   - `index.html`
   - `img/` (carpeta con PNGs)
   - `vercel.json` (configuración de sitio estático)
2. En Vercel: **New Project** → selecciona el repo.
3. Framework preset: **Other**.
4. Build Command: **(dejar en blanco)**.
5. Output Directory: **/** (raíz).  
6. Deploy. Listo.

> Alternativa: en https://vercel.com/new arrastra la carpeta completa; Vercel tomará `vercel.json` y publicará el sitio sin compilar.

### Nota
- El sitio reescribe cualquier ruta a `/index.html` (útil si usas subrutas).
