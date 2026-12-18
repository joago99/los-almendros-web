# UXU — Propuesta UX v3.0: Constructora Los Almendros
Fecha: 2026-07-08
Alcance: revisión, benchmark, propuesta visual y documento de implementación por rama staging.
Regla operative: no se tocan archivos de producción; se recomienda deploy solo por rama `staging/v3-ux` previa aprobación.

> ⚠️ APPROVAL REQUIRED — no production changes until confirmed.

---

## 1. Audit UX del sitio actual
### Estructura y paths observados
- Páginas presentes: `/index.html`, `/portal/index.html`, `assets/images/*`.
- Navegación principal en `index.html`: proyectos, servicios, cotiza (CTA ámbar) y portal externo.
- Formulario de cotización: Google Forms embebido por iframe en sección `#contacto` dentro de `index.html`.
- Movilidad: header con menú hamburguesa en mobile, CTA principal repetido en hero.
- Señales de contacto visibles: footer con teléfono, email, link LinkedIn; WhatsApp flotante con `https://wa.me/56973542083`.
- SEO base visible: `meta description`, canonical, `llms.txt` y `sitemap.xml` presentes en repo.

### Puntos de fricción y oportunidades
1. Formulario embebido como experiencia breakpoint: iframe genera dependencia de Google, sin tracking nativo ni UX coherente con la marca; móvil con scroll interno puede confundir.
2. Friction de conversión: el CTA Cotiza está solo como link ancla al iframe; no existe landing propia ni progreso de formulario.
3. Transparencia de contacto: contacto email y teléfono están presentes, pero sin indicadores de respuesta estimada, dirección física o zona de atención por comuna.
4. Proyectos como cards genéricas: sin metadata útil (m2, tipo, año, comuna) que acelere decisión.
5. Servicios con copy muy corto: tres cards con frases de una línea; poco argumento de venta.
6. Mobile: portada muestra columnas y carrusel sin indicadores visuales claros; si el usuario no descubre controles, puede perder engagement.
7. Portal: contenido “PRONTO” sin valor inmediato; pierde tráfico cualificado sin reeditarlo como acceso informativo.
8. Textos SEO keywords: no incorpora explicitamente comunas RM, V Región, VI Región en texto visible; riesgo de canibalización futura si se agrega sin criterio.

### Usabilidad móvil
- Menú hamburguesa funciona, pero sin badge ni contraste adicional en el CTA “Cotiza”.
- CTA WhatsApp flotante compite con el botón Cotiza en mobile; posible duplicidad de intención sin jerarquía clara.
- Proyectos en cards pueden colapsar el scroll; no hay filtros ni búsqueda.

---

## 2. Benchmark: 3-5 constructoras chilenas
Sitios referentes locales comparados por eje: hero, servicios, proyectos, conversión, mobile y SEO.

| Marca | Aporte relevante | Lección para CLA |
|---|---|---| 
| **Eden Spa / Proyectos inmobiliarios boutique** | Uso de plano + materiales como hero, no solo renders | Introduce spec-sheet como identidad visual sin perder calidez |
| **Constructora Almagro** | Proyectos con metadata: tipo, comuna, estado | Agrega chips y specs en cards de proyecto |
| **Sodimac Constructora / Easy Proyectos** | Flujo Cotiza muy visible, CTA repetido, formulario corto | Reduce pasos y refuerza CTA en fixed bar mobile |
| **Inmobiliaria Manquehue** | Sección confianza: certificaciones, +10 años, obras emblemáticas | Integra信任 signals más temprano |
| **Constructora Proetec** | Servicios con íconos diferenciados + pasos | Usa iconografía clara y progreso |

Conclusión benchmark: la tendencia local se mueve hacia:
- más metadata en proyectos,
- conversión con menos pasos,
- confianza explícita en cabecera o sección “Nosotros”,
- mobile-first para cotización.

---

## 3. Propuesta visual v3.0: “Blueprint & Materials”
Objetivo: diferenciar LA sin caer en genéricos AI; inspiración directa en plano arquitectónico + muestra de materiales y render realista.

### Dirección visual
- Hero cercano a blueprint: líneas finas, grilla, tipografía técnica + serif elegante.
- Materialidad visible: swatches de madera, bamboo, hormigón, piedra; con micro renders o texturas en cards.
- Transparencia radica en mostrar “qué hay dentro”: especificaciones visibles tipo spec-sheet.

### Referencia visual inspirada
- Dirección: plano limpio, materiales como acento cálido, elementos técnicos como fondo decorativo.
- Color base papel + tinta; madera como acento orgánico en vez de solo ámbar saturado.

---

## 4. Wireframes — ASCII / texto
### 4.1 Home
```
+---------------------------------------------------+
| LOGO / Nombre            [Inicio][Proyectos]...    |
+---------------------------------------------------+
| HERO                                              |
| Título: Construimos Confianza                      |
| Sub: Calidad, confianza y diseño a tu medida       |
| [Cotiza tu proyecto] [Ver proyectos]               |
| Carrusel imágenes con dotted indicators            |
+---------------------------------------------------+
| TRUST STRIP                                      |
| ✓ +20 años  ✓ Zona RM/V/VI  ✓ Presupuesto claro   |
+---------------------------------------------------+
| PROYECTOS                                        |
| ┌─────┐ ┌─────┐ ┌─────┐                         |
| │ img │ │ img │ │ img │                         |
| │chip │ │chip │ │chip │  ← comuna, m2, estado   |
| └─────┘ └─────┘ └─────┘                         |
+---------------------------------------------------+
| SERVICIOS                                        |
| [Arquitectura] [Construcción] [Regularización]     |
| icono + descripción ampliada                       |
+---------------------------------------------------+
| COTIZA / FORMULARIO                               |
| campos clave + CTA                                 |
+---------------------------------------------------+
| FOOTER                                            |
+---------------------------------------------------+
```

### 4.2 Proyectos
```
+---------------------------------------------------+
| H1 Proyectos realizados                            |
| Filtros: [Todos][Arquitectura][Construcción]...   |
+---------------------------------------------------+
| cards con:                                        |
| - imagen                                          |
| - titular                                         |
| - specs: comuna, m2, tipo, estado                 |
| - CTA secundario                                  |
+---------------------------------------------------+
```

### 4.3 Servicios
```
+---------------------------------------------------+
| H1 Servicios / Qué hacemos                        |
| Grid 3 columnas                                   |
| icono grande + título + bullet list benefits       |
| CTA “Habla con un especialista”                   |
+---------------------------------------------------+
```

### 4.4 Cotiza
```
+---------------------------------------------------+
| H1 Cotiza tu proyecto                              |
| Sub: Datos claros = respuesta rápida                |
+---------------------------------------------------+
| Formulario:                                       |
| Nombre · Email · Teléfono · Comuna · Tipo · Mensaje|
| progreso simple · validación inline               |
+---------------------------------------------------+
| Fianza: “No compartimos tus datos” + WhatsApp backup|
+---------------------------------------------------+
```

### 4.5 Portal
```
+---------------------------------------------------+
| H1 Portal Clientes — Acceso Informado              |
| Login visual / CTA WhatsApp para acceso clientes   |
| FAQ portal                                        |
| [Pedir acceso]                                    |
+---------------------------------------------------+
```
Nota: reemplazar “PRONTO” por utilidad real y acceso por WhatsApp para evitar pérdida de lead.

---

## 5. Design System v3: Blueprint & Materials
### 5.1 Colores (tokens)
Inspirados en dibujo técnico + materiales naturales.

| Token | Valor | Uso |
|---|---|---|
| `--color-paper` | `#f8f6f1` | fondo principal |
| `--color-surface` | `#ffffff` | tarjetas, módulos |
| `--color-ink` | `#1c1917` | títulos, textos |
| `--color-muted` | `#57534e` | cuerpo, párrafos |
| `--color-grid` | `#d6d3cd` | líneas decorativas, bordes |
| `--color-accent` | `#b45309` | CTAs, íconos |
| `--color-accent-soft` | `#f7f3e8` | fondos suaves |
| `--color-wood` | `#a16207` | swatches madera/bamboo |
| `--color-success` | `#166534` | confirmaciones |
| `--color-error` | `#991b1b` | errores |
| `--radius` | `0.5rem` | botones, inputs |
| `--radius-card` | `0.75rem` | tarjetas |
| `--shadow-card` | `0 8px 24px rgba(15,23,42,0.08)` | elevación |
| `--transition` | `220ms ease-in-out` | interacciones |

### 5.2 Tipografía
- Títulos: `Playfair Display` 600-700
- Cuerpo: `Inter` 400-500
- Técnica/etiquetas: `Inter` 500-600 uppercase, tracking `0.05em`, tamaño `0.75rem`-`0.875rem`
- Escala modular sugerida: `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-3xl`, `text-5xl`

### 5.3 Spacing
- Grid container: `max-w-6xl`, padding lateral `px-4`
- Separaciones verticales: `py-10` a `py-16` según peso de sección
- Cards: `p-6`
- Gutters: `gap-6` en grid 3, `gap-8` en grid 2

### 5.4 Iconografía
- Línea técnica fina, stroke uniforme `stroke-width="2"`.
- Estilo blueprint/hachurado ligero sin rellenos brillantes.
- Familias sugeridas: flujo, materiales, ubicación, check, reloj (tiempos), chat.

### 5.5 Componentes core
1. **BlueprintHeader**
   - marca + nav sticky con blur bajo.
   - CTA Cotiza sólido ámbar + CTA Portal contorno piedra.

2. **HeroBlueprint**
   - título + subtítulo + dos CTAs.
   - fondo decorativo grilla 8px/16px baja opacidad.
   - carrusel con dots + flechas.
   - banda de materiales como footer del hero: 3-4 swatches con nombres.

3. **TrustStrip**
   - fila horizontal compacta con íconos: años experiencia, cobertura, presupuesto claro, garantía escrita.

4. **ProjectCard**
   - imagen, título, specs chips, estado (si aplica).

5. **ServiceCard**
   - ícono, título, bullet list, CTA interno.

6. **QuoteForm**
   - campos esenciales, validación visual, indicador paso 1/n.
   - fallback WhatsApp cuando iframe falla.

7. **FooterBlueprint**
   - columnas: marca, enlaces, contacto.
   - línea superior con patrón hachurado.

---

## 6. Lista priorizada de A/B tests
1. Hero con material swatches vs sin swatches: medir CTR a Cotiza.
2. “Presupuesto claro” copy vs “Cotiza ahora”: medir tasa apertura en hero.
3. Cards con metadata vs descripción genérica: medir clics y tiempo en página.
4. Formulario embebido vs formulario nativo corto: medir tasa de completitud.
5. Trust strip arriba vs abajo: medir sesiones a contacto.
6. Portal “PRONTO” accesible por WhatsApp vs landing actual: medir leads generados.
7. CTA fijo en mobile vs header-only: medir conversión.
8. Headline “Construimos Confianza” vs “Proyectos que perduran”: medir engagement y scroll.
9. Color CTA ámbar saturado vs madera oscuro: medir percepción y clics.

---

## 7. Copy plan
### Headlines
- Home: Construimos Confianza / Proyectos que se pueden tocar.
- Proyectos: Obras realizadas en RM, V Región y VI Región.
- Servicios: Diseño, construcción y regularización sin letra chica.
- Cotiza: Datos claros = respuesta rápida / Cotiza en menos de 60 segundos.
- Portal: Espacio para clientes / Acceso informado para proyectos activos.

### Descripciones de servicio
- Arquitectura: Diseño + planificación + anteproyecto; desde boceto hasta materialidad con presupuesto estimado.
- Construcción: Obra nueva, ampliación y remodelación; cronograma visible y control de avances.
- Regularización: Permisos, licencias y cumplimiento; reducción de riesgos legales.

### Señales de confianza
- Constructora familiar con sede en Buin; +20 años operando.
- Presupuestos claros y cronogramas definidos.
- Cobertura real en RM, Valparaíso y O’Higgins.
- Atención cercana + WhatsApp como canal oficial.
- Proyectos emblemáticos visibles en cards.

---

## 8. Consistency check contra reglas actuales del proyecto
- **Regla de deploy**: se cumple; ninguna modificación se sube automáticamente.
- **Stack**: HTML + Tailwind CDN + CSS propio + JS. Propuesta v3 mantiene этот stack extendiendo `css/tokens.css`.
- **Dominio y hosting**: se mantiene el dominio y carpeta `public_html` solo hasta aprobación.
- **Localidad**: se respeta el tono familiar, no nombres inventados del equipo.
- **ruta portal**: `portal/index.html` se propone reemplazar contenido “PRONTO” por acceso informado y WhatsApp dirigido.
- **Tokens actuales vs v3**: se extienden con grilla y madera sin romper valores existentes; retrocompatible.
- **Imágenes**: se usan activos existentes en `/assets/images/`; no se requiere material nuevo para prototipado.
- **No se tocan credenciales ni deploy scripts.**

---

## 9. Recomendación de rama staging
- Rama sugerida: `staging/v3-ux-blueprint`
- Contenido sugerido en rama:
  - `css/tokens-v3.css` nuevo, no reemplaza `tokens.css` actual.
  - `index-v3-draft.html` borrador de home.
  - carpetas `assets/textures/` con texturas decorativas opacas.
  - `js/blueprint-carousel.js` mejoras de accesibilidad.
  - `UX_Audit_v3_Propuesta.md` como documento de referencia.
- Validación local primero, luego merge a `main` solo con aprobación explícita.

---

> Fin del documento.
> Próximo paso: revisión con equipo y aprobación para pasar a producción.
