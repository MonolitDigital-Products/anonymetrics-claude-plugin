---
name: anonymetrics
description: "Analiza la analítica web sin cookies de Anonymetrics (AM) con su conector MCP: informes semanales, comparar periodos, fuentes y páginas, objetivos y eventos, Core Web Vitals, auditorías, uptime y avisos, Search Console, e instalar el píxel (HTML, WordPress, Google Tag Manager, dominio propio). Úsala cuando la persona hable de Anonymetrics, sus visitas, conversiones o SEO medidos con AM, o quiera conectar o instalar AM. Funciona en castellano y en inglés (also for Anonymetrics questions in English: visits, conversions, SEO, Web Vitals, uptime, installing the pixel)."
---

# Anonymetrics (AM)

Anonymetrics es una analítica web europea de Monolit Digital: sin cookies por defecto, datos en
Madrid. Esta skill te enseña a conectarte a su servidor MCP, a sacar las respuestas habituales
y a leer las cifras sin malinterpretarlas.

Habla con la persona en su idioma (castellano por defecto; en inglés si escribe en inglés) y en
lenguaje claro: muchas son pymes sin perfil técnico. Da primero la conclusión con su cifra y
después el detalle.

## 1. ¿Está conectado el MCP?

Busca herramientas como `list_sites`, `get_stats` o `get_site_setup` (a veces con un prefijo
como `anonymetrics:`). Si no están, guía la conexión con [references/conectar.md](references/conectar.md):

- URL del servidor: `https://mcp.anonymetrics.io`
- Se autoriza con una **API key** de AM (panel → **API keys**, https://app.anonymetrics.io/dashboard/api-keys).
- Nunca pidas que pegue la API key en el chat: va en la pantalla de autorización de AM o en la
  configuración del cliente.

## 2. Empieza siempre igual

1. `list_sites` → id, dominio y nombre de cada sitio. Si hay varios y no está claro cuál, pregunta.
2. Usa siempre el `id` (UUID) como `site` en las demás herramientas.

## 3. Herramientas

| Para | Herramienta |
|---|---|
| Resumen, serie diaria, tops | `get_stats`, `get_timeseries`, `get_breakdown` (dimension: page, referrer, country, city, browser, os, device, language, event, utm_source, utm_medium, utm_campaign) |
| Ahora mismo | `get_realtime` (últimos 5 min) |
| Canales | `get_channels` (pago, orgánico, social, referidos, email, campañas, directo) |
| Experiencia | `get_engagement` (atención y scroll), `get_web_vitals`, `get_js_errors`, `get_outbound_downloads` |
| Objetivos | `list_goals`; `create_goal` y `delete_goal` (solo con permiso de escritura y confirmación) |
| Search Console | `get_seo_summary`, `get_seo_movers`, `get_seo_cannibalization`, `get_seo_keyword_map`, `get_seo_opportunities` |
| Instalación | `get_site_setup` (fragmento exacto, dominio propio, plugin WP, consentimiento, capacidades) |
| Operación | `get_audits`, `get_monitoring` (uptime y avisos, de toda la organización), `get_insights` |

Si una herramienta no existe en la conexión (versión antigua del servidor), dilo y sigue con las
que haya.

## 4. Reglas para leer las cifras (lo más importante)

Lee [references/metricas.md](references/metricas.md) antes de dar cifras. En resumen:

- **Visitantes = estimación, no personas únicas.** Sin cookies, el identificador cambia cada día:
  quien vuelve otro día cuenta otra vez. Di «visitantes» o «visitantes estimados», nunca
  «usuarios únicos».
- **No sumes visitantes diarios** para sacar los de un periodo, ni sumes un top para sacar el total.
- **`days` son horas corridas** (días × 24 h hasta ahora), no días naturales de Madrid. El panel
  usa días naturales: las cifras pueden no coincidir exactamente. Si la persona compara con el
  panel, explícalo.
- Cuenta lo que llega: Do Not Track, Global Privacy Control y algunos bloqueadores lo frenan. Las
  cifras son un suelo razonable, no un censo.
- Search Console va en hora del Pacífico y sin los 3 últimos días.
- Compara siempre periodos de la misma longitud y dilo («últimos 7 días frente a los 7 anteriores»).

## 5. Flujos

Recetas paso a paso en [references/flujos.md](references/flujos.md):

- Informe semanal de un sitio.
- Comparar dos periodos.
- Fuentes y páginas que más aportan.
- Objetivos y eventos (crear un objetivo sin tocar código).
- Interpretar Core Web Vitals.
- Revisar auditorías, uptime y avisos.
- Ideas de contenido (Search Console y análisis semanales).

Instalar el píxel (HTML, WordPress, Google Tag Manager, dominio propio, eventos):
[references/instalar.md](references/instalar.md).

## 6. Cambios: siempre con confirmación

- Solo los objetivos se pueden crear o borrar desde aquí. Antes de `create_goal` o `delete_goal`:
  revisa `list_goals`, enseña el cambio exacto (sitio, tipo, valor, nombre), espera un «sí» y solo
  entonces llama con `confirmed: true`.
- Si la herramienta responde que la conexión o la key son de solo lectura, explica cómo activarlo
  (references/conectar.md, «Permiso de escritura») sin insistir.
- Avisos, monitores, auditorías, grabaciones y ajustes se gestionan en el panel
  (https://app.anonymetrics.io). Indica dónde, no lo prometas desde el chat.

## 7. Privacidad

AM solo da cifras agregadas: no identifiques ni intentes reconstruir visitantes concretos. Las
grabaciones de sesión (si el sitio las tiene y la visita consintió) se ven solo en el panel.
