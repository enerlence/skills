# Arquitectura: la calculadora vive en la web, la clave en su servidor

```
Navegador (formulario de la web)
   │  fetch('/api/solar-calculator/...')   ← mismo origen, sin clave
   ▼
Endpoint propio de la web (servidor)       ← aquí vive SUNTROPY_API_KEY
   │  Authorization: Bearer sun_…
   ▼
https://api.suntropy.ai/v2/...
```

**Regla que no se negocia:** la clave `sun_` nunca llega al navegador. No va en el JavaScript
del cliente, ni en una variable `NEXT_PUBLIC_*` / `VITE_*` / `PUBLIC_*`, ni en el HTML, ni en un
`data-` atributo, ni en el repositorio. Cualquiera que la vea puede gastar el saldo del
instalador y crear leads falsos en su cuenta.

## Qué endpoint propio crear

Un único endpoint de servidor (o dos) que **solo** reenvía tres operaciones, con su cuerpo
validado, y nada más. No construyas un proxy genérico que reenvíe cualquier ruta: sería una
puerta abierta a la API.

| Ruta propia (sugerida) | Llama a | Cuándo |
| --- | --- | --- |
| `GET /api/solar-calculator/config` | `GET /v2/settings/solar-form/public-view` | Al cargar el formulario. **Cachear** (ver `costes-y-abuso.md`) |
| `POST /api/solar-calculator/estimate` | `POST /v2/solar-form/estimates` (o `/estimates/simple`) **sin** `save` | Al pulsar «Calcular» |
| `POST /api/solar-calculator/lead` | La misma estimación con `?save=true&email=…` | Solo cuando la persona envía sus datos y acepta la privacidad |

Si la web ya tiene una capa de API (carpeta `api/`, controladores, `functions/`), añade ahí estas
rutas siguiendo sus convenciones. Si no tiene servidor, elige la opción serverless de su hosting.

Variables de entorno del servidor:

```bash
SUNTROPY_API_KEY=sun_...                 # secreta; solo servidor
SUNTROPY_API_URL=https://api.suntropy.ai # opcional, por si cambia el entorno
```

Añade `SUNTROPY_API_KEY=` vacía al `.env.example` si existe y asegúrate de que `.env*` está en
`.gitignore`.

## Cliente de servidor mínimo (TypeScript / JavaScript)

```ts
const BASE = process.env.SUNTROPY_API_URL ?? 'https://api.suntropy.ai';

export async function suntropy(path: string, init: RequestInit = {}) {
  const res = await fetch(`${BASE}${path}`, {
    ...init,
    headers: {
      Authorization: `Bearer ${process.env.SUNTROPY_API_KEY}`,
      'Content-Type': 'application/json',
      ...init.headers,
    },
    signal: AbortSignal.timeout(30_000), // una estimación tarda unos segundos
  });
  const body = await res.json().catch(() => null);
  // Respuesta: { data, requestId } o { error: { code, message, details }, requestId }
  return { status: res.status, body };
}
```

Devuelve al navegador solo lo que el formulario necesita (`data` o un error traducido), nunca
cabeceras de la API ni el `requestId` en claro si no hace falta (sí en los logs del servidor: es
la referencia para soporte).

## Recetas por tecnología

Detecta la tecnología mirando el repositorio (`package.json`, `composer.json`, `wp-content/`,
`astro.config.*`, `nuxt.config.*`, `svelte.config.*`, `netlify.toml`, `vercel.json`,
`wrangler.toml`…) y usa **la que ya tenga la web**. Estas son las formas habituales:

### Next.js (App Router)
`app/api/solar-calculator/estimate/route.ts`
```ts
import { suntropy } from '@/lib/suntropy'; // el cliente de arriba
export async function POST(req: Request) {
  const input = await req.json();
  const body = buildEstimateBody(input);      // valida y construye (ver api.md)
  const { status, body: out } = await suntropy('/v2/solar-form/estimates', { method: 'POST', body: JSON.stringify(body) });
  return Response.json(out, { status });
}
```
Pages Router: `pages/api/solar-calculator/estimate.ts` con `export default async function handler(req, res)`.

### Astro
Endpoint en `src/pages/api/solar-calculator/estimate.ts` (`export const POST: APIRoute`). Requiere
un adaptador con servidor (`output: 'server'` o `'hybrid'` con `export const prerender = false`).
Clave en `import.meta.env.SUNTROPY_API_KEY` (sin prefijo `PUBLIC_`).

### Nuxt
`server/api/solar-calculator/estimate.post.ts` con `defineEventHandler` y `readBody(event)`.
Clave en `runtimeConfig.suntropyApiKey` (no en `runtimeConfig.public`).

### SvelteKit
`src/routes/api/solar-calculator/estimate/+server.ts` con `export const POST`. Clave en
`$env/static/private` o `$env/dynamic/private`.

### Remix / React Router
Una `action` en la ruta del formulario; la clave se lee solo en el servidor.

### Express / Fastify / Node propio
Una ruta `POST /api/solar-calculator/estimate` en el servidor existente.

### WordPress
Ruta REST propia en un plugin pequeño (mejor que en `functions.php` del tema, que se pierde al
cambiar de tema):
```php
add_action('rest_api_init', function () {
  register_rest_route('solar-calculator/v1', '/estimate', [
    'methods' => 'POST',
    'permission_callback' => '__return_true', // público, pero con nonce + captcha + límite (ver costes-y-abuso.md)
    'callback' => function (WP_REST_Request $req) {
      $res = wp_remote_post('https://api.suntropy.ai/v2/solar-form/estimates', [
        'headers' => ['Authorization' => 'Bearer ' . SUNTROPY_API_KEY, 'Content-Type' => 'application/json'],
        'body'    => wp_json_encode(solar_calculator_build_body($req->get_json_params())),
        'timeout' => 30,
      ]);
      return new WP_REST_Response(json_decode(wp_remote_retrieve_body($res), true), wp_remote_retrieve_response_code($res));
    },
  ]);
});
```
La clave en `wp-config.php`: `define('SUNTROPY_API_KEY', 'sun_...');`. Nunca en una opción del
panel que se imprima en el HTML. El formulario se monta como shortcode o bloque y usa
`wp_create_nonce('wp_rest')` en la cabecera `X-WP-Nonce`.

### PHP sin WordPress / Laravel / Symfony / Django / Rails…
Una ruta o controlador del propio framework, con la clave en su sistema de configuración/secretos.

### Web estática (HTML, Hugo, Jekyll, Eleventy…)
Necesita una función serverless del hosting:
- **Netlify:** `netlify/functions/solar-calculator.mts` (o `.js`), llamada como `/.netlify/functions/solar-calculator`.
- **Vercel:** `api/solar-calculator.ts` en la raíz.
- **Cloudflare Pages:** `functions/api/solar-calculator.ts` (`onRequestPost`), clave como secreto (`wrangler pages secret put SUNTROPY_API_KEY`).

### Constructores cerrados (Webflow, Wix, Squarespace, Shopify, Framer)
No permiten código de servidor propio (salvo Wix Velo con *web modules*, que sí sirve; y Shopify
con una *app proxy*). La salida general es un **Cloudflare Worker** (o una función de Vercel/Netlify)
en un subdominio del instalador (`calculadora.suweb.com/api/...`) con CORS limitado a su dominio,
y el formulario como bloque de código embebido en la página. Explícaselo al usuario antes de
empezar: es un paso más de despliegue.

## Formulario en el navegador

- Usa los componentes, estilos y el idioma de la web (su sistema de diseño, su CSS, sus fuentes).
  La calculadora tiene que parecer parte de la web, no un widget ajeno. No uses iframe.
- Todo el texto visible en el idioma de la web, con los formatos del país (separador decimal,
  moneda).
- El formulario llama solo a las rutas propias (`/api/solar-calculator/...`).
- Para `public-view`, la web puede pedirlo en el servidor al renderizar (SSR) o desde el navegador
  a la ruta propia; en ambos casos pasa por la caché.
