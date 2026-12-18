# Prompt: Mejoras del sitio web Constructora Los Almendros

Uso este archivo como prompt/base para cualquier ciclo de mejoras del sitio. No editar estructura ni reglas de deploy sin autorización expresa.

## Contexto

- Sitio: `https://constructoralosalmendros.cl/`
- Hosting: Hostinger (producción)
- Dominio: `constructoralosalmendros.cl`
- Repositorio: `joago99/los-almendros-web` (GitHub Pages como backup)
- Carpeta local: `C:\Users\joaqu\los-almendros-web\`
- Stack: HTML + Tailwind CDN + CSS propio (`css/styles.css`, `css/tokens.css`) + JS (`js/main.js`)

## Regla de deploy (obligatoria)

Antes de subir cualquier cambio a producción, pedir aprobación explícita al usuario con:
1. Resumen breve de cambios.
2. Riesgo estimado (ninguno / visual / funcional).
3. Pregunta: "¿Procedo con el deploy? (responde 'sí')"

No hacer deploy automático sin este paso.

## Cambios ya realizados

- v2.0: paleta cálida/ámbar, formulario de cotización, sección proyectos corregida, portal subpágina, WhatsApp flotante.
- v2.1: limpieza carrusel hero.
- v2.2: migración formulario a Google Forms embebido.
- v2.3: carrusel JS con controles prev/next + autoplay.
- v2.4-v2.5: ajustes carrusel imágenes y estilos.
- v2.6: link LinkedIn corregido.

## Estado actual (verificar antes de actuar)

- [ ] Carrusel hero muestra 9 imágenes (`assets/images/`) con `<img>` + CSS `.hero-slide`.
- [ ] Formulario embebido de Google Functions funcionando.
- [ ] Botón "Portal" solo en barra superior (no en hero).
- [ ] Barra superior muestra "Constructora Los Almendros" en todas las páginas.
- [ ] Página `portal/index.html` con imagen de `Ampliacion.png` rotada y semitransparente, título "PRONTO" y WhatsApp.
- [ ] Sitemap y `llms.txt` instalados (pendiente deploy).
- [ ] Meta tags, Open Graph y JSON-LD instalados (pendiente deploy).
- [ ] Keywords por comuna integrados en texto visible.
- [ ] RRSS (Facebook, Instagram, TikTok) activas (pendiente).

## Próximas mejoras (sin orden obligatorio)

### SEO
- Agregar `llms.txt` en la raíz.
- Agregar `sitemap.xml` en la raíz.
- Meta title/description + canonical + OG + Twitter Cards en cada página.
- JSON-LD `LocalBusiness` + `Service` + `FAQPage`.
- Texto visible con menciones a:
  - Palabras clave: construcción, arquitectura, regularización, ampliación, remodelación, viviendas, obra nueva, permisos, licencias, presupuestos.
  - Comunas RM: Cerrillos, Cerro Navia, Conchalí, El Bosque, Estación Central, Huechuraba, Independencia, La Cisterna, La Florida, La Granja, La Pintana, La Reina, Las Condes, Lo Barnechea, Lo Espejo, Lo Prado, Macul, Maipú, Ñuñoa, Paine, Pedro Aguirre Cerda, Peñalolén, Pirque, Providencia, Pudahuel, Puente Alto, Quilicura, Quinta Normal, Recoleta, Renca, San Bernardo, San Joaquín, San José de Maipo, San Miguel, San Ramón, Santiago, Talagante, Tiltil, Vitacura.
  - Comunas V Región: Cabildo, Calera, Calle Larga, Cartagena, Casablanca, Catemu, El Quisco, El Tabo, Hijuelas, Isla de Pascua, Juan Fernández, La Cruz, La Ligua, Limache, Llaillay, Los Andes, Nogales, Olmué, Panquehue, Papudo, Petorca, Puchuncaví, Putaendo, Quillota, Quintero, Rinconada, San Antonio, San Felipe, Santa María, Santo Domingo, Valparaíso, Villa Alemana, Viña del Mar.
  - Comunas VI Región: Chimbarongo, Chépica, Coinco, Coltauco, Codegua, Doñihue, Graneros, La Estrella, Las Cabras, Litueche, Lolol, Machalí, Malloa, Mostazal, Nancagua, Navidad, Olivar, Palmilla, Paredones, Peralillo, Peumo, Pichilemu, Placilla, Pumanque, Quinta de Tilcoco, Rancagua, Rengo, Requínoa, San Fernando, San Vicente de Tagua Tagua, Santa Cruz.

### Formulario
- Evaluar si mantener Google Forms o migrar a Formspree / backend propio.
- Si se mantiene Google Forms, documentar IDs de campos para pre-llenado.

### Contenido
- Definir copy exacto de proyectos y servicios.
- Agregar variantes de keywords en secciones sin forzar stuffing.

### RRSS (solo cuando lo pida)
- Instagram + TikTok.
- Links activos en footer + botones de compartir.

## No tocar sin aprobación previa

- `Hermes config/config.yaml`
- Otros perfiles de Hermes
- Archivos fuera de `C:\Users\joaqu\los-almendros-web\`
- Credenciales (`deploy-ftp.php`, `.env`, etc.)

## Checklist pre-deploy rápido

1. Abrir `index.html` local y validar carrusel + formulario + botones.
2. Abrir `portal/index.html` local y validar barra, imagen rotada, título "PRONTO" y WhatsApp.
3. Correr `git status` y confirmar archivos que cambian.
4. Mostrar diff/resumen y pedir aprobación (skill `pre-deploy-review`).
5. Hacer commit + tag + push + deploy FTP.
