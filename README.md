<div align="center">

<img src="public/images/brand/shaddai-logo-400.png" alt="Logo de Shaddai Colombia" width="128" />

# Shaddai Colombia

**Insumos para bebidas de café, pensados para el centro de negocios.**

La nueva web de Shaddai Colombia, distribuidor de Medellín: presenta sus líneas de producto y canales, y lleva al dueño de un negocio a cotizar por WhatsApp o formulario.

<br />

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)

![Strapi](https://img.shields.io/badge/Strapi-4945FF?style=flat-square&logo=strapi&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)

</div>

---

## Qué es

Un sitio **100 % estático** que reemplaza de forma progresiva al WordPress actual de Shaddai. Está escrito para que un dueño de negocio entienda en segundos qué vende Shaddai, si atiende su tipo de negocio y cómo cotizar. El catálogo se genera en el build desde Strapi o desde un CMS experimental.

## Módulos

| | Módulo | Qué hace |
|:-:|---|---|
| 🏠 | **Landing** (`/`) | Empresa, líneas Lattes, Café y Capuccinos, canales, propuesta de valor, historia y llamada a cotizar. |
| ✉️ | **Contáctenos** (`/contactenos/`) | Formulario, datos de contacto, horarios, ubicación y acceso a WhatsApp. |
| 📦 | **Catálogo** (`/productos/`) | Productos y categorías leídos del CMS en el build. Solo existe si `CATALOG_SOURCE` no es `static`. |
| 🗂️ | **CMS** (`cms/`) | Proyecto Strapi 5 aparte, con la carga inicial de 78 productos. |

Además: botón flotante de WhatsApp, página 404, `sitemap` y `robots`, y animación que respeta `prefers-reduced-motion`.

## Stack

| Capa | Herramientas |
|---|---|
| Aplicación | Next.js 16 (App Router, Turbopack) · React 19 · TypeScript |
| Interfaz | Tailwind CSS v4 (`@tailwindcss/turbopack`) · CSS + `IntersectionObserver` para el movimiento |
| Contenido | `src/content/` · Strapi 5 (SQLite en local, PostgreSQL en Render) |
| Calidad | ESLint · `tsc --noEmit` |
| Despliegue | Vercel · Cloudflare Pages · Render (solo Strapi) |

El sitio se exporta como `out/` (`output: "export"`) para publicar el mismo artefacto en Vercel y Cloudflare Pages; por eso no hay Server Actions ni rutas dinámicas, y las redirecciones y cabeceras van por plataforma.

## Correr en desarrollo

Requisitos: Node.js 22 o superior (`.nvmrc`) y npm.

```bash
npm install
```

```bash
cp .env.example .env.local
```

Completa los valores; la plantilla está comentada. `src/lib/env.ts` las valida y hace fallar el build si falta una obligatoria.

```bash
npm run dev
```

Abre `http://localhost:3000`. En Git Bash para Windows, un valor que empieza por `/` (por ejemplo `NEXT_PUBLIC_PRIVACY_POLICY_URL=/politica/`) se convierte en una ruta de disco si lo pasas por la línea de comandos: ponlo en `.env.local` o usa `MSYS_NO_PATHCONV=1`.

### Variables de entorno

- Las `NEXT_PUBLIC_*` son visibles en el navegador: nunca pongas secretos en ellas.
- `CATALOG_SOURCE`, `STRAPI_URL`, `STRAPI_API_TOKEN` y las `CMS_*` son solo de build.
- Con `NEXT_PUBLIC_SITE_ENV=production` también son obligatorias `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_WHATSAPP_NUMBER` y `NEXT_PUBLIC_LEGACY_SITE_URL`.
- Si defines `NEXT_PUBLIC_CONTACT_ENDPOINT`, en producción también es obligatoria `NEXT_PUBLIC_PRIVACY_POLICY_URL`. Sin endpoint, el formulario solo ofrece WhatsApp.
- Configura las mismas variables en Vercel y Cloudflare Pages, en Production y Preview.

### Catálogo

`CATALOG_SOURCE` decide de dónde sale el catálogo:

| Valor | Efecto |
|---|---|
| `static` (por defecto) | Sin `/productos/`; los CTA van a la tienda actual. |
| `strapi` | Lee Strapi (`STRAPI_URL`, `STRAPI_API_TOKEN`). |
| `cms` | Lee el CMS experimental (`CMS_URL`, `CMS_SITE`, `CMS_API_TOKEN`). Las fotos se copian a `public/catalogo/` antes de `dev` y `build`. |

Para levantar Strapi en local:

```bash
cd cms && npm install
```

```bash
cd cms && npm run seed
```

```bash
cd cms && npm run token:local
```

```bash
cd cms && npm run develop
```

El panel queda en `http://localhost:1337/admin`; crea el usuario admin al entrar. `token:local` escribe el token de solo lectura en `.env.local`.

## Compilar

Con Strapi encendido si usas `CATALOG_SOURCE=strapi`.

```bash
npm run build
```

Genera `out/`. Para verlo en local: `npx serve out` (no es dependencia del proyecto).

| | Vercel | Cloudflare Pages |
|---|---|---|
| Framework preset | Next.js | Next.js (Static HTML Export) |
| Build command | `npm run build` | `npm run build` |
| Output directory | `out` | `out` |
| Node | 22 | variable `NODE_VERSION=22` |

Mientras no se confirme el despliegue de producción, usa `NEXT_PUBLIC_SITE_ENV=preview`: con `production` el build falla a propósito si faltan variables. Strapi se publica en Render con [`render.yaml`](render.yaml).

### Imágenes

Los originales están en `assets-src/images/` y lo que se sirve está en `public/images/`. `sharp` no es dependencia del proyecto:

```bash
npm install --no-save sharp
```

```bash
node scripts/optimize-images.mjs
```

También regenera `src/content/images.generated.json`. Los archivos generados se versionan, así que el build no necesita `sharp`.

## Estructura

```
src/
├── app/            Rutas finas: /, /contactenos, /productos, 404, sitemap, robots
├── components/     ui, layout, media, motion e icons reutilizables
├── features/       home, contact y catalog
├── content/        Textos y datos de negocio (contacto solo en site.ts)
├── domain/         Tipos del catálogo
└── lib/            env, whatsapp, seo, catalog (strapi y cms), integrations
cms/                Strapi 5, proyecto Node aparte
docs/               Plan, Strapi, CMS experimental y fuentes de contenido
scripts/            Imágenes y sincronización del catálogo
assets-src/         Imágenes originales
```

## Documentación

- [`docs/PLAN_DESARROLLO.md`](docs/PLAN_DESARROLLO.md): diseño, arquitectura, roadmap y decisiones abiertas. Es la fuente de verdad.
- [`docs/PLAN_STRAPI.md`](docs/PLAN_STRAPI.md): modelo del catálogo, Strapi y despliegue en Render.
- [`docs/CMS_EXPERIMENTAL.md`](docs/CMS_EXPERIMENTAL.md): estructura del catálogo y archivo de importación para el CMS de prueba.
- [`docs/activos-provisionales.md`](docs/activos-provisionales.md): procedencia de las imágenes provisionales.
- [`AGENTS.md`](AGENTS.md): reglas para agentes de código.
- [`DESIGN.md`](DESIGN.md) y [`PRODUCT.md`](PRODUCT.md): sistema de diseño y brief de producto.
- [`cms/README.md`](cms/README.md): el proyecto Strapi.
