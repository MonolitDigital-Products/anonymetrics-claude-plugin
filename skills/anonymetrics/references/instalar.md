# Instalar el píxel de Anonymetrics

Primero `get_site_setup` con el id del sitio: devuelve el **fragmento exacto** (con su `data-key`),
el estado del dominio propio y el enlace al plugin de WordPress. Usa ese fragmento tal cual; no lo
reconstruyas a mano.

El fragmento estándar es:

```html
<script defer src="https://px.anonymetrics.io/anx2.js" data-key="TU_PIXEL_KEY"></script>
```

- La `data-key` es pública (va en el HTML de la web); no es la API key.
- Las instalaciones antiguas con `v2.anonymetrics.io` siguen funcionando, pero las nuevas usan
  `px.anonymetrics.io`. Si ves `v2.` en una web, no hace falta cambiarlo con prisa; si se toca la
  plantilla, actualízalo al fragmento de `get_site_setup`.
- Instálalo **una sola vez** por página. Si se carga dos veces con la misma clave, el píxel lo
  detecta y no cuenta doble, pero mejor no duplicar (plugin + HTML + GTM).
- No necesita cookies. Si el sitio está en modo con consentimiento, ver «Consentimiento» abajo.
- Mide solo las navegaciones internas de webs de una sola página (React, Next, Vue…): no hace falta
  nada más.

## HTML (cualquier web)

1. Pega el fragmento dentro de `<head>` en la plantilla común a todas las páginas (cabecera,
   layout, `header.php`…).
2. Publica y comprueba con `get_realtime` abriendo la web en otra pestaña.

Si la web tiene una política de seguridad de contenidos (CSP), añade el dominio del píxel a
`script-src` y `connect-src` (`https://px.anonymetrics.io`, o tu dominio propio si lo usas).

## WordPress (plugin Auto-Pixel)

1. Descarga el plugin: https://app.anonymetrics.io/autopixel (`anonymetrics-autopixel.php`).
2. Súbelo a `wp-content/mu-plugins/` (crea la carpeta si no existe) por FTP, SFTP o el gestor de
   archivos del hosting. Al ser un «must-use plugin» se activa solo y no aparece para desactivarlo
   por error.
3. No hay nada que configurar: busca la clave por el dominio del sitio (el sitio tiene que estar
   dado de alta en AM con ese dominio).
4. Opcional, en `wp-config.php`:
   - `define('ANONYMETRICS_KEY', 'TU_PIXEL_KEY');` para forzar una clave (pruebas, multisitio).
   - `define('ANONYMETRICS_BASE', 'https://datos.tudominio.com');` si usas dominio propio activo.
5. Si usas un plugin de caché, vacía la caché después.

Si la persona no tiene acceso a los archivos, que se lo pase a quien le lleva la web, o que pegue el
fragmento HTML con un plugin de «insertar código en la cabecera».

## Google Tag Manager

1. En el contenedor: **Etiquetas → Nueva → HTML personalizado**.
2. Pega el fragmento de `get_site_setup`.
3. Activador: **Initialization - All Pages** (o **All Pages**).
4. Guarda, **Vista previa** para comprobarlo y **Publicar**.

No hace falta un activador por cambio de página en webs de una sola página: el píxel ya las detecta.
Si el sitio está en modo con consentimiento, no bloquees la etiqueta entera hasta el consentimiento:
el modo sin cookies sigue midiendo; envía el consentimiento como se explica abajo.

## Dominio propio del píxel

Sirve el píxel desde un subdominio de la propia web (p. ej. `datos.tudominio.com`). Para el
navegador es «de la casa», así que los bloqueadores por dominio lo frenan menos.

1. En el panel: **Sitios → ajustes del sitio (engranaje)**, escribe el subdominio. Tiene que ser de
   tu dominio y no puede ser la propia web ni su `www`.
2. Crea en tu DNS el registro que indica el panel: `datos.tudominio.com  CNAME  px.anonymetrics.io`.
   Si tu DNS está en Cloudflare, déjalo en gris («solo DNS»), sin proxy.
3. Pulsa **Comprobar** en el panel hasta que el estado sea *activo* (el certificado se emite solo;
   puede tardar unos minutos).
4. Con el estado activo, el fragmento de `get_site_setup` pasa a usar tu subdominio. Cambia la
   etiqueta en la web (o `ANONYMETRICS_BASE` en WordPress). Las etiquetas antiguas siguen midiendo.

`get_site_setup.installation.custom_domain` dice el estado: `pending` (falta el CNAME o el
certificado), `active` o `error`.

## Eventos personalizados

Desde la web, cuando pase algo que importe:

```html
<script>
  // Tras un envío correcto, una reserva, un clic importante…
  window.anx2 && anx2('event', 'reserva_enviada', { plan: 'basico' });
</script>
```

- Nombres cortos y estables (`reserva_enviada`, no frases). Nada de datos personales (emails,
  teléfonos, nombres) en el nombre ni en las propiedades.
- Aparecen en `get_breakdown` `dimension: event` y se pueden convertir en objetivo (`create_goal`
  tipo `event`).
- Muchas veces no hace falta código: un objetivo de tipo `click`, `form`, `outbound` o `download`
  mide lo mismo sin tocar la web ([flujos.md](flujos.md#objetivos-y-eventos)).
- Las descargas y los enlaces salientes se miden solos.

Para eventos desde un servidor o una app (altas, compras) existe la API de eventos con una clave de
proyecto distinta (`pk_live_…`); está en la documentación de AM.

## Consentimiento

Por defecto AM mide sin cookies y no necesita esperar a un banner. Si el sitio usa banner y quieres
que, cuando la persona acepte, AM reconozca visitantes recurrentes (y las grabaciones, si el sitio
las tiene activadas):

```js
anx2('consent', true);   // aceptó
anx2('consent', false);  // rechazó o revocó: se para y se borra la cookie
```

También vale asignar `window.anonymetrics_consent = true` antes o después de cargar el píxel. Do Not
Track y Global Privacy Control desactivan la medición en ese navegador.
