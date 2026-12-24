# marcossantiago.com

Sitio de Marcos Santiago: diseño gráfico, fotografía, video y desarrollo web desde Aibonito, Puerto Rico.

- **Stack:** Astro 7 + MDX, en Cloudflare Pages (`marcossantiago-web`).
- **Desarrollar:** `npm ci && npm run dev` (Node ≥ 22.23.4).
- **Publicar:** push a `main`; GitHub Actions compila, publica y comprueba el sitio. Requiere los secretos `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`.
- **Vista previa:** `npx wrangler pages deploy dist --project-name marcossantiago-web --branch <rama>`.
- **Modo Director** (`src/components/Director.astro` + `public/director.js`): al presionar «Dirígelo» sale una pantalla flotante con la idea y los pasos; se quita cuando llega el título y la página baja al plan. Si cambias `director.js`, sube el `?v=` en `Director.astro`.
- **Portada de /sobre-mi/:** `src/components/PortadaMarcos.astro`, video de las fotos de estudio de Marcos (`arte/marcos/`)
  con el «Efecto Proyector» (así lo llama Marcos): `python scripts/fotos-reel.py public/videos/marcos-reel.mp4 23 scripts/marcos-reel.json`
  (versión 480 y póster con ffmpeg, como dice la cabecera del script).
- **Formularios:** todos arman el mensaje y abren WhatsApp; no hay servidor ni token.
- **Preguntas frecuentes de las landings:** cada una tiene `const faqs` en su cabecera; de ahí salen las preguntas visibles y el FAQPage de Google. Cambiar ahí, nunca en dos sitios.
- **Compilar en el servidor:** Astro pide Node ≥ 22.23.4 y el servidor tiene 22.22: `npx -y -p node@22.23.4 -- sh -c 'npm ci && npm run build'`.

Cómo se trabaja, sistema visual y formato del blog: [CLAUDE.md](CLAUDE.md). Historial: [CHANGELOG.md](CHANGELOG.md).
