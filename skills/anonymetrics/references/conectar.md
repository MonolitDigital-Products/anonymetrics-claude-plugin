# Conectar el MCP de Anonymetrics

- **URL del servidor MCP:** `https://mcp.anonymetrics.io`
- **Autorización:** OAuth (el cliente abre una pantalla de AM donde se pega la API key) o, en
  clientes que lo permiten, la API key directa en la cabecera `Authorization: Bearer anx_live_…`.

## 1. Crear la API key

1. Entra en https://app.anonymetrics.io y abre **API keys** (enlace directo:
   https://app.anonymetrics.io/dashboard/api-keys). En esa pantalla está también la sección
   **Conectar con IA (MCP)** con estos pasos.
2. Crea una key con un nombre que diga dónde se usa («Claude», «Cursor»…). Una key por
   herramienta: así se puede cortar cada una por separado.
3. Por defecto es **de solo lectura**. Marca «Permitir crear y borrar objetivos» solo si quieres
   que la IA pueda crear objetivos (siempre te pedirá confirmación antes).
4. Copia la key (empieza por `anx_live_`). Guárdala como una contraseña: no la pegues en el chat.

La key solo ve los sitios de su organización. Para revocar el acceso, bórrala en la misma pantalla:
la conexión deja de funcionar al momento.

## 2. Claude.ai y Claude Desktop

Los conectores se añaden en la cuenta de Claude y aparecen en la web y en la app de escritorio.

1. **Personalizar → Conectores**, pulsa **+ Añadir** → **Añadir conector personalizado**.
2. Nombre: `Anonymetrics`. URL: `https://mcp.anonymetrics.io`.
3. Autenticación: iniciar sesión (OAuth) y cliente «Registrar automáticamente».
4. Se abre Anonymetrics: pega la API key y pulsa **Autorizar acceso**. Marca «Permitir también
   crear y borrar objetivos» solo si la key tiene escritura.
5. En un chat: **+ → Conectores** y activa Anonymetrics.

En planes Team y Enterprise lo añade un propietario en los ajustes de la organización
(Conectores); después cada persona pulsa **Conectar**. Los nombres de los menús pueden cambiar:
si no los encuentras, busca «conectores personalizados» en la ayuda de Claude.

## 3. Claude Code

Con OAuth (recomendado):

```bash
claude mcp add --transport http anonymetrics https://mcp.anonymetrics.io
```

Luego, dentro de Claude Code, ejecuta `/mcp`, elige `anonymetrics` y autoriza con la API key.

Con la API key directa (guárdala en una variable de entorno, no en el repositorio):

```bash
claude mcp add --transport http anonymetrics https://mcp.anonymetrics.io \
  --header "Authorization: Bearer $ANONYMETRICS_API_KEY"
```

## 4. Otros clientes

- **Cursor** (`~/.cursor/mcp.json`):

  ```json
  { "mcpServers": { "anonymetrics": { "url": "https://mcp.anonymetrics.io",
    "headers": { "Authorization": "Bearer ${env:ANONYMETRICS_API_KEY}" } } } }
  ```

  Sin `headers`, Cursor inicia sesión por OAuth.
- **ChatGPT:** Ajustes → Apps → modo desarrollador → crear conector con la URL y OAuth.
- **API de Claude:** pasa el servidor en `mcp_servers` (conector MCP) con `url` =
  `https://mcp.anonymetrics.io` y `authorization_token` = la API key.

## 5. Permiso de escritura

Crear o borrar objetivos necesita dos cosas a la vez:

1. Una API key creada con «Permitir crear y borrar objetivos».
2. Que la conexión se autorizara marcando «Permitir también crear y borrar objetivos».

Si falta algo, la herramienta lo dice. Solución: crear una key con escritura, quitar el conector y
volver a añadirlo con esa key (con la key directa, sustituirla en la configuración). Después se
puede borrar la key antigua.

## 6. Problemas frecuentes

| Síntoma | Qué hacer |
|---|---|
| «Esa API key no es válida» | Revisa que empiece por `anx_live_`, que no esté borrada y que se copió entera. |
| `list_sites` vacío | La key es de otra organización o aún no hay sitios dados de alta. |
| `site_not_found_or_forbidden` | Ese id no es de la organización de la key: vuelve a `list_sites`. |
| Search Console da 409 | El sitio no tiene Search Console conectado: se conecta en el panel. |
| `rate_limited` | Demasiadas llamadas en un minuto: espera un poco. |
