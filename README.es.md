[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# privacy-policy-disclaimer-without-wordpress-plugin

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777bb4.svg)
![WordPress 5.9+](https://img.shields.io/badge/WordPress-5.9%2B-21759b.svg)

Consentimiento de cookies para WordPress en un solo archivo PHP que se
incluye desde el `functions.php` del tema. No necesitas un plugin, y no
tiene ningún servicio ni biblioteca externa. Cubre el consentimiento previo
(opt-in: LGPD, GDPR), los avisos de exclusión (opt-out: CCPA/CPRA), Google
Consent Mode v2, Global Privacy Control, el bloqueo de scripts y embeds
hasta el consentimiento y un registro de consentimiento conectado a las
herramientas de privacidad de WordPress.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

![Banner de cookies en la parte inferior de una página de WordPress, con los botones Reject all, Customize y Accept all, y un embed de YouTube reemplazado por un marcador](docs/banner-bar-en.png)

## De un vistazo

| | |
|---|---|
| Qué es | Consentimiento de cookies para WordPress sin plugin, en un solo archivo PHP incluido desde el `functions.php` del tema |
| Para quién es | Propietarios de sitios WordPress y desarrolladores de temas que necesitan consentimiento según LGPD, GDPR o CCPA/CPRA |
| Problema que resuelve | Consentimiento de cookies y bloqueo de scripts sin instalar un plugin ni depender de un servicio o biblioteca externa |
| Qué incluye | Modelos de consentimiento opt-in, opt-out y automático, Google Consent Mode v2, Global Privacy Control, bloqueo de scripts y embeds, registro de consentimiento con exportación CSV, shortcodes y API para desarrolladores |
| Requisitos | PHP 7.4+ y WordPress 5.9+ |
| Dónde se ejecuta | Dentro del tema de WordPress, sin servicio externo, la única solicitud extra es la consulta del país en el modo automático, la IP completa nunca se guarda |
| Superficies relacionadas | Google Consent Mode v2, Google Tag Manager, GA4 |
| Limitaciones | Es una herramienta técnica, no asesoramiento legal, y el cumplimiento depende de la configuración, de la política de privacidad y de lo que el sitio hace con los datos |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Funciones](#funciones)
- [Instalación](#instalación)
- [Modelos de consentimiento](#modelos-de-consentimiento)
- [Bloqueo de scripts](#bloqueo-de-scripts)
- [Embeds](#embeds)
- [Google Consent Mode v2](#google-consent-mode-v2)
- [Registro de consentimiento y herramientas de privacidad](#registro-de-consentimiento-y-herramientas-de-privacidad)
- [Shortcodes y API para desarrolladores](#shortcodes-y-api-para-desarrolladores)
- [Caché de página](#caché-de-página)
- [Pruebas](#pruebas)
- [Limitaciones](#limitaciones)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Actualizar desde 1.x](#actualizar-desde-1x)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Funciones

- Tres modelos de consentimiento: opt-in (nada opcional se ejecuta antes del consentimiento), opt-out (aviso con una opción "Do Not Sell or Share") y automático, según el país del visitante.
- Categorías: necesarias (siempre activas), preferencias, estadísticas y marketing. Cada una puede desactivarse, renombrarse y describirse.
- "Reject all" está en la primera capa, junto a "Accept all" y con el mismo estilo, para que ninguna opción se imponga sobre la otra.
- Un diálogo de preferencias con un interruptor por categoría, accesible en cualquier momento desde un botón flotante, un shortcode o cualquier elemento con `data-ppd-open`.
- Google Consent Mode v2 (avanzado o básico), con cargadores opcionales de GTM y GA4.
- Global Privacy Control: la señal del navegador se trata como una exclusión de la venta y del intercambio de datos.
- Bloquea scripts hasta el consentimiento: código pegado en los ajustes, handles encolados o cualquier `<script type="text/plain" data-ppd-category="...">` en el tema.
- Reemplaza los embeds de YouTube, Vimeo, Google Maps, Spotify, SoundCloud, X, Instagram, Facebook, TikTok, Dailymotion, LinkedIn y Calendly por un marcador que puede cargar solo ese embed o permitir siempre la categoría.
- Retirar el consentimiento borra las cookies relacionadas (prefijos configurables) y recarga la página, porque los scripts que ya se ejecutaron no pueden detenerse.
- Registro de consentimiento en una tabla propia: ID aleatorio, fecha, elección, versión de la política, indicador de GPC y una IP anonimizada y con hash. Incluye exportación a CSV, limpieza por retención y se integra con Tools > Export / Erase Personal Data.
- Cambiar la versión de la política vuelve a preguntar a todos los visitantes.
- Textos en inglés y en portugués de Brasil, elegidos según el idioma del sitio. Todos los textos se pueden editar.
- Accesible: `<dialog>` nativo, compatibilidad con teclado y lector de pantalla, áreas táctiles de 44px, foco visible y ningún heading añadido a la estructura de la página. axe-core no informa ninguna infracción de WCAG 2.1 AA.
- Funciona con caché de página completa (ver [Caché de página](#caché-de-página)).

## Instalación

1. Copia `privacy-policy-disclaimer.php` en la carpeta de tu tema. Usa un tema hijo, para que una actualización del tema no lo borre.
2. Añade esta línea al `functions.php` del tema:

   ```php
   require_once get_stylesheet_directory() . '/privacy-policy-disclaimer.php';
   ```

3. Abre **Settings > Cookies**, elige el modelo de consentimiento, revisa la página de la política de privacidad (por defecto es la página definida en **Settings > Privacy**) y mueve tus códigos de seguimiento a los cuadros de categoría (ver [Bloqueo de scripts](#bloqueo-de-scripts)).
4. Abre el sitio en una ventana privada y revisa el banner, las preferencias y tus etiquetas (Google Tag Assistant muestra el estado del consentimiento).

Si usas una caché de página o una CDN, púrgala después de instalar.

## Modelos de consentimiento

| Modelo | Para | Antes de una elección | Botones del banner |
|---|---|---|---|
| Opt-in | LGPD, GDPR, UK GDPR | Solo cookies necesarias. Los scripts y embeds opcionales quedan retenidos. Consent Mode empieza denegado. | Reject all, Customize, Accept all |
| Opt-out | CCPA/CPRA y otras leyes estatales de EE. UU. | Los scripts se ejecutan. Consent Mode empieza concedido, o con anuncios denegados cuando el navegador envía GPC. | Do Not Sell or Share, Got it |
| Automático | Sitios con visitantes de varios países | Opt-in para la UE, el EEE, el Reino Unido, Suiza y Brasil (lista editable). Opt-out para EE. UU. Los demás países siguen un ajuste, opt-in por defecto. | Depende del país |

El modelo automático lee el país de los encabezados `CF-IPCountry` (Cloudflare), `CloudFront-Viewer-Country`, `X-Country-Code` o GeoIP. Sin ninguno de ellos, el visitante recibe el ajuste para países desconocidos (opt-in por defecto). El filtro `ppd_visitor_country` permite conectar otra fuente.

## Bloqueo de scripts

Hay tres formas de retener un script hasta que el visitante permita su categoría.

1. **Settings > Cookies > Categories and scripts.** Pega el código (Meta Pixel, Clarity, Hotjar, LinkedIn Insight) en el cuadro de la categoría. Se imprime dentro de un `<template>` y solo se ejecuta después del consentimiento. Solo los usuarios con la capacidad `unfiltered_html` pueden guardarlo.
2. **Scripts encolados.** En **Embeds**, lista líneas `handle:category`, por ejemplo `facebook-pixel:marketing`. La etiqueta recibe `type="text/plain"`, así que el navegador no la descarga ni la ejecuta.
3. **En el tema.** Marca cualquier etiqueta a mano:

   ```html
   <script type="text/plain" data-ppd-category="analytics" src="https://example.com/tag.js"></script>
   <iframe data-ppd-category="marketing" data-ppd-src="https://example.com/widget"></iframe>
   ```

El contenido añadido después (AJAX, scroll infinito) sigue la elección actual.

## Embeds

Los iframes y oEmbeds de proveedores conocidos se reemplazan por un
marcador que nombra el servicio. "Load content" carga solo ese embed sin
guardar nada; "Always allow" concede la categoría (marketing por defecto) y
carga todos los embeds de la página. La lista de proveedores se puede
cambiar con el filtro `ppd_embed_providers`.

## Google Consent Mode v2

Los valores predeterminados de consentimiento se imprimen primero en el
`<head>`, antes de cualquier etiqueta de Google. Una elección guardada se
aplica en el mismo script, así que los visitantes que vuelven nunca envían
un hit denegado por error.

| Categoría | Señales de Consent Mode |
|---|---|
| Estadísticas | `analytics_storage` |
| Marketing | `ad_storage`, `ad_user_data`, `ad_personalization` |
| Preferencias | `functionality_storage`, `personalization_storage` |
| Siempre concedida | `security_storage` |

- **Avanzado** (por defecto): las etiquetas se cargan y esperan el consentimiento, enviando pings sin cookies mientras está denegado.
- **Básico**: el cargador de GTM o GA4 queda retenido hasta que el visitante permite las estadísticas.

Completa el ID de GTM o de GA4 solo si el tema u otra herramienta no los
añaden ya. `ads_data_redaction` está activado por defecto y
`url_passthrough` es opcional. Cada elección también envía un evento
`ppd_consent` al dataLayer.

## Registro de consentimiento y herramientas de privacidad

Cada elección se guarda en `wp_ppd_consent_log` con un ID aleatorio, la
fecha en UTC, el modelo, la acción (`accept_all`, `reject_all`, `custom`,
`acknowledge`, `optout`, `gpc`, `embed`), las categorías permitidas, la
versión de la política, el indicador de GPC, el ID de usuario para usuarios
con sesión iniciada, la ruta de la página sin query string y un HMAC de la
IP anonimizada. La IP sin procesar nunca se guarda.

- **Settings > Cookies > Consent log** muestra los totales y los registros más recientes, y exporta todo en CSV.
- Los registros más antiguos que el periodo de retención (730 días por defecto) se borran con un cron diario.
- **Tools > Export / Erase Personal Data** incluyen los registros de los usuarios registrados. Los visitantes anónimos no tienen ningún vínculo entre un correo y un registro.
- La guía de política de privacidad de WordPress (en **Settings > Privacy**) recibe un párrafo sugerido para tu política.
- El endpoint tiene un límite de 30 registros por IP cada 10 minutos.

## Shortcodes y API para desarrolladores

| Shortcode | Resultado |
|---|---|
| `[ppd_cookie_settings]` | Botón que vuelve a abrir las preferencias (atributo `text` para cambiar la etiqueta) |
| `[ppd_do_not_sell]` | Botón "Do Not Sell or Share My Personal Information", para el pie de página |
| `[ppd_cookie_table]` | Tabla de categorías y finalidades, para la política de privacidad |

```php
// In theme code (pages that are not served from full-page cache).
if ( ppd_has_consent( 'analytics' ) ) { /* ... */ }
$choice = ppd_get_consent(); // null or [ 'v', 'c' => [ category => 0|1 ], 'r', 't', 'id', 'g' ]
```

```js
document.addEventListener('ppd:consent', function (e) {
  console.log(e.detail); // { preferences: 1, analytics: 0, marketing: 0 }
});
```

Filtros: `ppd_settings`, `ppd_is_active`, `ppd_is_portuguese`, `ppd_visitor_country`, `ppd_optin_countries`, `ppd_regime_for_country`, `ppd_script_handles`, `ppd_embed_providers`.

## Caché de página

El HTML es el mismo para todos los visitantes, y todas las decisiones se
toman en el navegador. Eso incluye la elección guardada, la consulta del
país (una llamada REST sin caché, guardada durante la sesión) y la
activación de los scripts. Las cachés de página completa como LiteSpeed, WP
Rocket y Cloudflare pueden seguir guardando las páginas. El nonce de REST
solo se imprime para usuarios con sesión iniciada, que normalmente evitan la
caché.

## Pruebas

`tests/` tiene la suite de extremo a extremo usada para validar esta versión
contra un WordPress real, con 83 comprobaciones en Chromium a través de
Playwright más una pasada de accesibilidad con axe-core. La última ejecución
las superó todas. Cubre:

- la primera visita y cada acción del banner;
- la elección guardada, la retirada con limpieza de cookies y recarga;
- el cambio de versión de la política;
- opt-out, GPC y el modelo automático por país;
- los diseños de modal y de celular;
- la validación REST y el límite de solicitudes;
- cada pestaña de ajustes, la exportación a CSV y el exportador y el borrador de datos de privacidad.

El código también pasa PHP_CodeSniffer con el estándar de WordPress.
Ver [tests/README.md](tests/README.md) para ejecutarla.

## Limitaciones

- Es una herramienta técnica, no asesoramiento jurídico. Que un sitio cumpla depende de su configuración, de su política de privacidad y de lo que hace con los datos.
- El modelo automático depende de un encabezado de país de la CDN o del servidor. En EE. UU. aplica opt-out a todo el país y no distingue entre estados.
- Los scripts insertados directamente por otros plugins, que no están encolados ni marcados, no se bloquean. Muévelos a un cuadro de categoría o añádelos a la lista de handles.
- No hay un escáner automático de cookies. Las categorías y los prefijos de cookies vienen de tus ajustes.
- No es compatible con IAB TCF.

## Preguntas frecuentes

**¿Es un plugin?**
No. Es un archivo que carga el tema. Obtienes la página de ajustes y las
funciones de un plugin de consentimiento sin instalar ninguno.

**¿Hace que mi sitio cumpla la LGPD o el GDPR?**
Te da las piezas técnicas: consentimiento previo, elección granular,
rechazar tan fácil como aceptar, retirada y registro del consentimiento. El
cumplimiento también depende de tu política de privacidad y de lo que el
sitio hace con los datos personales.

**¿Hace más lento el sitio?**
No añade ninguna solicitud propia en la primera vista. El CSS y el JS van
en línea, unos pocos KB, sin biblioteca. La única solicitud extra es la
consulta del país, y solo en el modo automático.

**¿Cómo vuelvo a preguntar a todos después de cambiar la política?**
En **General**, marca "Ask again" y guarda. La versión sube y ninguna
elección guardada sigue contando.

## Actualizar desde 1.x

La versión 1.x era un aviso breve ("al usar este sitio, aceptas...") pegado
en `footer.php`. Quita ese fragmento del tema antes de añadir el archivo
nuevo. El código antiguo está en el historial de Git.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Banner de cookies, cache do Cloudflare e GA4](https://lucasferraz.com/blog/consentimento-cache-e-trafego-de-ia/) (artículo en lucasferraz.com): cómo se rompe la medición cuando el servidor decide por la cookie si imprime GTM y la CDN guarda el HTML en caché, y la corrección en el navegador.
- [Plugin de SEO no WordPress basta para aparecer?](https://lucasferrazseo.com/blog/sites-para-empresas/seo-wordpress/) (artículo del blog de Lucas Ferraz SEO): qué completa un plugin de SEO en WordPress y qué no decide.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [wordpress-functions](https://github.com/LucasFerrazSEO/wordpress-functions): Funciones y recursos para añadir al functions.php del tema de WordPress.
- [wordpress-security-tips](https://github.com/LucasFerrazSEO/wordpress-security-tips): Fragmentos de código para proteger un sitio WordPress: reglas de .htaccess, functions.php y reglas de WAF de Cloudflare, sin plugin.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Informe de GA4 con sesiones y conversiones que llegan desde asistentes de IA, por la fuente real.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificables (307 ítems) para crear y mantener sitios web, cada ítem enlazado a la documentación primaria.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/privacy-policy-disclaimer-without-wordpress-plugin/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Ver [LICENSE](LICENSE).
