# Flujos típicos con el MCP de Anonymetrics

En todos: `list_sites` primero y el `id` del sitio como `site`. Lee antes
[metricas.md](metricas.md).

## Informe semanal de un sitio

1. `get_stats` con `days: 7` y con `days: 14` → visitantes, pageviews y eventos de esta semana y,
   por resta en pageviews y eventos, de la anterior (visitantes: solo orientativo).
2. `get_timeseries` con `days: 7` → qué día destacó (días UTC).
3. `get_breakdown` `dimension: page`, `limit: 10` → páginas más vistas.
4. `get_channels` `days: 7` y `get_breakdown` `dimension: referrer` → de dónde vienen.
5. `list_goals` `days: 7` → conversiones y tasa (%).
6. Si tiene Search Console: `get_seo_summary` `days: 7` (o 28 si hay poco volumen).
7. Opcional: `get_web_vitals` y `get_monitoring` para avisar si algo va mal.

Formato propuesto (breve, para una persona no técnica):

```
Semana del [fecha] al [fecha] · [sitio]
- Visitantes estimados: X (±Y % frente a la semana anterior)
- Páginas vistas: X · Conversiones: X (tasa X %)
- Lo mejor: [página o canal que más creció]
- A vigilar: [caída, aviso abierto o Web Vital en rojo]
- Siguiente paso: [una acción concreta]
```

## Comparar dos periodos

- Misma longitud siempre. Con la API, el periodo es «los últimos N días hasta ahora».
- Periodo anterior: pide `2N` y resta el actual (pageviews, eventos, conversiones). En visitantes
  la resta no es exacta: preséntala como aproximada.
- Para tops (páginas, fuentes), pide ambas ventanas con `get_breakdown` y compara filas por
  etiqueta; recuerda que el top no es completo.
- Para fechas concretas del calendario (p. ej. «noviembre entero»), la API v1 no filtra por fechas:
  dilo y sugiere el panel (informes por días naturales y exportación CSV).

## Fuentes y páginas que más aportan

1. `get_channels` → reparto por canal (no sumes canales: una visita puede estar en dos).
2. `get_breakdown` `referrer` → webs concretas; `utm_source`, `utm_medium`, `utm_campaign` →
   campañas etiquetadas.
3. `get_breakdown` `page` → páginas; cruza con `get_engagement` (atención y scroll) para ver cuáles
   enganchan y cuáles solo reciben visitas.
4. `get_outbound_downloads` → a qué webs salen y qué descargan.

## Objetivos y eventos

Ver qué hay: `list_goals` (conversiones, tasa en %, y `can_write`).

Crear un objetivo sin tocar código (`create_goal`):

| Tipo | Valor | Ejemplo |
|---|---|---|
| `path` | ruta que empieza por `/` | `/gracias` |
| `event` | nombre de un evento que la web ya envía | `alta_newsletter` |
| `click` | selector CSS del botón o enlace | `a[href^="tel:"]`, `#reservar` |
| `form` | selector CSS del formulario | `#contacto form` |
| `outbound` | dominio de destino o `*` | `wa.me` |
| `download` | extensión, nombre de fichero o `*` | `pdf` |

Pasos:

1. `list_goals` para no duplicar.
2. Propón el objetivo exacto (tipo, valor, nombre) y espera confirmación.
3. `create_goal` con `confirmed: true`.
4. Recuerda: clic y formulario cuentan **desde ahora** (sin histórico). Los demás se calculan
   también hacia atrás.
5. Para clic y formulario, mejor un id o clase estables. Si el elemento no tiene ninguno, explica qué
   añadir en la plantilla (p. ej. `id="form-contacto"` en el `<form>`).

Ver eventos personalizados: `get_breakdown` `dimension: event`. Para enviarlos desde la web, ver
[instalar.md](instalar.md#eventos-personalizados).

Si la conexión es de solo lectura, explica el permiso de escritura ([conectar.md](conectar.md#5-permiso-de-escritura)).

## Interpretar Core Web Vitals

1. `get_web_vitals` (por defecto todo el sitio y las páginas con más muestras); filtra
   `device: mobile` primero: Google juzga sobre todo el móvil.
2. Mira la fila `path: null` (todo el sitio) y luego las páginas en rojo con más muestras.
3. Explica en llano qué falla (tabla en [metricas.md](metricas.md#core-web-vitals-umbrales-de-google-p75))
   y una causa probable:
   - LCP alto: imagen principal pesada, servidor lento (mira TTFB), fuentes o scripts que bloquean.
   - INP alto: demasiado JavaScript al interactuar (chats, gestores de etiquetas, sliders).
   - CLS alto: imágenes o anuncios sin tamaño reservado, banners que empujan el contenido.
4. `get_audits` para ver la nota de laboratorio y lo que empeoró; `get_js_errors` si hay errores.

## Auditorías, uptime y avisos

1. `get_monitoring` → monitores caídos (`last_status`), certificados que caducan y avisos abiertos
   por gravedad (critical, high, medium, low). Empieza por los críticos.
2. `get_audits` del sitio → notas de seguridad, accesibilidad, rendimiento e indexación, y
   empeoramientos con su arreglo propuesto (`fix`).
3. Resume: qué está mal, desde cuándo (`opened_at`), qué hacer. Confirmar o cerrar avisos y lanzar
   auditorías se hace en el panel.

## Ideas de contenido

1. `get_seo_opportunities` → consultas cerca de la primera página, CTR bajo, en subida o sin página
   propia, con clics estimados.
2. `get_seo_movers` → páginas que ganan o pierden clics.
3. `get_seo_cannibalization` → varias páginas compitiendo por la misma búsqueda.
4. `get_insights` → hallazgos del análisis semanal.
5. Propón 3-5 acciones concretas (título, página a mejorar o crear, por qué), marcando las cifras
   estimadas como estimaciones.

## Comprobar que el píxel funciona

1. `get_site_setup` → fragmento exacto y estado del dominio propio.
2. Pide a la persona que abra su web en otra pestaña (sin bloqueador ni «No rastrear»).
3. `get_realtime` → debería aparecer al menos 1 visitante activo en un minuto.
4. Si no aparece: revisa que el fragmento esté en todas las páginas, que la `data-key` coincida, que
   no esté duplicado con otra clave y que ninguna política de seguridad (CSP) bloquee el dominio del
   píxel ([instalar.md](instalar.md)).
