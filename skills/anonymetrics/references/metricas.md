# Cómo leer las métricas de Anonymetrics sin errores

Fuente: la semántica documentada de la API v1 (`https://app.anonymetrics.io/api/v1/openapi.json`)
y el campo `measurement` que devuelven `get_stats`, `get_timeseries` y `get_breakdown`. Si una
respuesta trae `measurement`, manda sobre esta guía.

## Visitantes: estimados, no personas

- AM no usa cookies por defecto. Cada visita se agrupa con un identificador que **cambia cada día**
  (calculado a partir del sitio y de datos técnicos de la conexión; la IP no se guarda).
- Consecuencia: la misma persona que entra el lunes y el jueves cuenta como **dos visitantes** en
  una ventana de 7 días. En ventanas largas los visitantes tienden a ser más que las personas reales.
- `measurement.period_unique_visitors = "not_guaranteed"`: no presentes la cifra como «usuarios
  únicos». Usa «visitantes» o «visitantes estimados».
- `daily_visitors_additive = false`: **no sumes** los visitantes diarios de `get_timeseries` para
  obtener los del periodo. Para el periodo, usa `get_stats`.
- Si el sitio está en modo con consentimiento (`consent_default: "consent_gated"` en
  `get_site_setup`) y la visita acepta, AM puede usar una cookie propia para reconocer visitantes
  recurrentes. Aun así, trátalo como estimación.

## Ventanas de tiempo

- `days = N` son **N × 24 horas corridas hasta ahora**, con el final excluido. No son días
  naturales ni hora de Madrid (`civil_time_zone: null`).
- `get_timeseries` agrupa por **día UTC**; el primer y el último día pueden estar incompletos.
- El panel web y la app usan días naturales de Europa/Madrid
  (`equivalent_to_madrid_calendar_report: false`): diferencias pequeñas con el panel son normales.
  Dilo si la persona compara.
- Para comparar periodos, usa la misma longitud. Con `days` solo se pide «hasta ahora»: el periodo
  anterior se obtiene pidiendo el doble (`days = 2N`) y restando el actual en pageviews y eventos
  (que sí son sumables). Para visitantes, la resta es solo orientativa: dilo.

## Cobertura y datos históricos

- `coverage = "not_attested"`: AM no puede garantizar que llegó todo. Do Not Track, Global
  Privacy Control, bloqueadores y fallos de red restan. Las cifras son un suelo razonable.
- El resumen y la serie pueden incluir **estimaciones** del histórico importado (método heredado);
  los desgloses no. Por eso la suma de un top puede quedarse por debajo del total incluso con todas
  las filas.

## Tops (`get_breakdown`)

- Devuelve como mucho `limit` filas (`top.completeness = "not_attested"`): no es la lista completa.
  No sumes el top para sacar el total ni digas «solo hay estas páginas».
- `dimension = event` lista eventos: los personalizados (`anx2('event', 'nombre')`) y los
  automáticos (descargas, enlaces salientes…).
- Una visita puede aparecer en varias filas (varias páginas, varios eventos).

## Métricas concretas

| Métrica | Cómo leerla |
|---|---|
| `pageviews` | Páginas vistas. Sumable entre días. |
| `events` | Eventos (personalizados y automáticos). Sumable. Cuentan para el plan. |
| `views_per_visitor` | Pageviews / visitantes. Si `views_per_visitor_defined` es `false`, no hay visitantes: no lo interpretes como 0. |
| `active_visitors` | Visitantes en los últimos 5 minutos (`get_realtime`). |
| Conversiones (`list_goals`) | `rate` es un **porcentaje**: conversiones / visitantes × 100 (1.8 = 1,8 %). Los objetivos de clic y formulario solo cuentan desde que se crearon (sin histórico); los de página, evento, saliente y descarga se calculan con lo guardado. |
| Canales (`get_channels`) | Solo cuentan entradas (navegar dentro del sitio no es un canal). Quien llega por dos canales cuenta en ambos: no sumes canales para el total. Google Ads y Microsoft Ads etiquetados cuentan como búsqueda de pago. Solo datos del sistema actual (sin histórico importado). |
| Atención (`get_engagement`) | Tiempo medio con la pestaña visible y la persona activa (últimos 30 s), y scroll medio en %. |
| Web Vitals (`get_web_vitals`) | Percentil 75 de visitas reales. Ver tabla abajo. |
| Errores JS (`get_js_errors`) | Agrupados por mensaje, fichero y línea. Sin trazas ni datos personales; máximo 5 por página vista. |

## Core Web Vitals (umbrales de Google, p75)

| Métrica | Bueno | Mejorable | Malo | Qué significa |
|---|---|---|---|---|
| LCP | ≤ 2,5 s | ≤ 4 s | > 4 s | Cuánto tarda en verse lo principal |
| INP | ≤ 200 ms | ≤ 500 ms | > 500 ms | Cuánto tarda en reaccionar al tocar o hacer clic |
| CLS | ≤ 0,1 | ≤ 0,25 | > 0,25 | Cuánto «salta» la página al cargar |
| FCP | ≤ 1,8 s | ≤ 3 s | > 3 s | Primer contenido visible |
| TTFB | ≤ 0,8 s | ≤ 1,8 s | > 1,8 s | Respuesta del servidor |

- `path: null` = todo el sitio. Las tabletas cuentan como móvil.
- La nota de la página es «buena» solo si LCP, INP y CLS lo son (con las métricas disponibles).
- Solo se miden cargas completas: en webs de una sola página (SPA) no hay LCP de las navegaciones
  internas.
- Con pocas muestras (`samples` bajo, menos de ~50) dilo: el p75 puede moverse mucho.
- No es lo mismo que la nota de rendimiento de `get_audits` (laboratorio, móvil simulado). Si no
  coinciden, manda la experiencia real (Web Vitals) y la auditoría ayuda a encontrar la causa.

## Search Console (`get_seo_*`)

- Días en hora del Pacífico; los 3 últimos días se excluyen porque Google aún no los da por buenos.
- Ventana entre 7 y 90 días (28 por defecto), comparada con el periodo anterior de igual longitud.
- La posición es la media ponderada por impresiones: bajar de número es mejorar.
- CTR = clics / impresiones.
- Las oportunidades traen clics mensuales **estimados**: son una estimación, no una promesa.
- Si responde 409, el sitio no tiene Search Console conectado.

## Auditorías, avisos y análisis

- `get_audits.findings` son **empeoramientos** respecto a auditorías anteriores, no la lista de
  todo lo mejorable. `material: true` = el cambio merece actuar.
- `get_monitoring` es de toda la organización, no de un sitio. `last_status` de un latido
  (heartbeat) indica si llegó su señal a tiempo.
- `get_insights` son hallazgos automáticos: contrástalos con `get_stats` o `get_breakdown` antes de
  darlos como hechos.

## Cómo redactar

- Primero la conclusión con su cifra, luego el porqué.
- Variaciones en % y en absoluto («+120 visitas, +18 %»). Evita % sobre bases muy pequeñas (menos de
  ~30): di la cifra absoluta.
- Redondea con sentido (miles con punto en castellano: 12.840).
- Si un dato no está disponible o la herramienta falla, dilo; no lo rellenes ni lo supongas.
