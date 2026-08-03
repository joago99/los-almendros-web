# AGENTS.md — Constructora Los Almendros (Sitio Web)

Contexto para agentes de IA que trabajen en este repositorio. Léelo antes de tocar código.

## Qué es

Landing page estática de **Constructora Los Almendros** (Buin, Chile). Calidad y confianza. Tagline: "Construimos Confianza".

- URL producción: https://constructoralosalmendros.cl
- Repo espejo/backup: este repo (GitHub Pages NO es el hosting activo)
- Hosting real: Hostinger compartido (LiteSpeed, PHP 8.3) + DNS Cloudflare
- Estado producción: v2.0 "editorial-light"

## Stack (NO cambiar sin aprobación)

- HTML + CSS vanilla con **Tailwind CDN** (sin build, sin npm)
- Google Fonts: Playfair Display (títulos) + Inter (cuerpo)
- JS vanilla en `js/main.js`
- Página completa en un solo `index.html` (hero, stats, proyectos, servicios, nosotros, cotización, footer)
- Estilos: `css/tokens.css` (variables) + `css/styles.css` (animaciones)

## Reglas de diseño

- Paleta: blanco / piedra / negro / bordes sutiles. Botones negro/blanco (nunca ámbar/naranja en acciones principales)
- NO mostrar nombres del equipo en "Sobre Nosotros" — usar foto residencial
- Links y textos deben coincidir con `llms.txt` y `sitemap.xml`
- Responsive mobile-first, menú hamburguesa, prefers-reduced-motion

## Formulario de cotización

- Campos: nombre, correo, WhatsApp, servicio (arquitectura/construccion/regularizacion), avance (solo idea/diseno/licencia/en ejecucion/regularizar), comuna, superficie m², detalle
- POST JSON a `https://portal.constructoralosalmendros.cl/api/cotizacion.php` (endpoint público, sin auth)

## Deploy (LEER — crítico)

1. **PROHIBIDO usar FTP**: el FTP de Hostinger escribe en un storage que no sincroniza con el que sirve PHP. Resultado: cambios invisibles.
2. Flujo correcto: editar local → commit + push a `main` → copiar archivos a `_deploy/` → actualizar `_deploy/DEPLOY_NOTES.md` (qué subir, qué borrar) → **el usuario sube manualmente por File Manager de Hostinger** a `/public_html/` (verificar ruta real; puede ser `/public/`) → purgar LiteSpeed Cache → verificar con curl.
3. Nunca subir borradores (index-v1-editorial.html, index-v2-dark.html, index-v3-draft.html, *.b64, hostinger-deploy-*.php) a producción.

## Pendientes conocidos

- v3 "Blueprint & Materials" en desarrollo local sin commitear (index-v3-draft.html, css/blueprint.css, css/tokens-v3.css, js/blueprint-carousel.js) — NO desplegar sin aprobación
- RRSS: LinkedIn activa; Instagram/TikTok pendientes
- Fotos finales de proyectos pendientes

## Separación estricta

Este proyecto es independiente de Benzinga, CápsulaData, portal-almendros (aunque comparte dominio): no mezclar archivos ni contexto entre proyectos.
