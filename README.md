## Alkarmh Admin Dashboard

A React 18 + Vite admin dashboard for managing products, categories, orders, workers, and user accounts for Alkarmh. It uses Material UI, Tailwind CSS, React Router, Axios, Chart.js, and React-Toastify.

### Tech Stack
- **App**: React 18, React Router v6, Vite
- **UI**: MUI (Material UI), Tailwind CSS
- **Data**: Axios
- **Charts**: Chart.js + react-chartjs-2
- **Notifications**: react-toastify
- **Linting**: ESLint

### Requirements
- Node.js >= 18.18 (LTS recommended)
- npm >= 9 (or use pnpm/yarn if preferred)

### Quick Start
1) Install dependencies

```bash
npm install
```

2) Start the dev server

```bash
npm run dev
```

3) Build for production

```bash
npm run build
```

4) Preview the production build locally

```bash
npm run preview
```

5) Lint

```bash
npm run lint
```

### Available Scripts (from package.json)
- `dev`: Run Vite dev server
- `build`: Production build to `dist/`
- `preview`: Preview built app
- `lint`: Run ESLint

### API Configuration
API requests are centralized in `src/utils/api.js` using an Axios instance with an Authorization header (JWT) sourced from `localStorage` key `authToken`.

Current base URL:

```js
// src/utils/api.js
baseURL: 'https://server.alkaramh.com'
```

For local development, you can:
- Temporarily switch to a local server by uncommenting the localhost line in `src/utils/api.js`, or
- Update calls to use a Vite environment variable (recommended for future improvement) like `import.meta.env.VITE_API_BASE_URL`.

Dev server proxy (optional):

```js
// vite.config.js
server: {
  proxy: {
    '/api': {
      target: 'https://alkarahm.onrender.com',
      changeOrigin: true
    }
  }
}
```

Note: The current Axios `baseURL` points directly to `https://server.alkaramh.com`. The proxy above will only be used if requests go to `/api/...` instead of absolute URLs.

### Routing and SPA Rewrites
Client-side routing uses React Router v6. For static hosting, rewrites are configured:
- `render.yaml` — rewrite all paths to `/index.html`
- `vercel.json` — rewrites `/(.*)` to `/`

Make sure your hosting provider is configured to serve `index.html` for unknown routes.

### Project Structure (high-level)
```
src/
  components/           # Shared components (Header, Sidebar, modals, UI widgets)
  contexts/             # React contexts (Auth, Cart, Wishlist)
  pages/                # Route pages (dashboard, products, orders, auth, etc.)
  utils/api.js          # Axios client and API helpers
  main.jsx              # App bootstrap
  App.jsx               # Top-level routes/layout
```

Notable pages:
- `pages/products/*`: Products, Categories, Add/Edit flows
- `pages/orders/*`: Orders list and details modal
- `pages/auth/*`: Login / Signup (worker/admin)
- `pages/wishlist/*`, `pages/cart/*`
- `pages/Dashboard.jsx`, `pages/DashboardSuperAdmin.jsx`

### Authentication
- Token is read from `localStorage` (`authToken`) and attached to requests in an Axios request interceptor.
- Add login/logout flows in pages/contexts to set/clear this token.

### Styling
- MUI components for structure and interactivity
- Tailwind CSS for utility-first styling

### Deployment
This is a static SPA build (Vite). Typical deployment steps:
1) Build
```bash
npm run build
```
2) Deploy the `dist/` folder to your host (Vercel, Netlify, Render static, S3+CloudFront, etc.)
3) Ensure SPA rewrites are enabled (see Routing and SPA Rewrites).

### Troubleshooting
- Blank page on deep link: ensure SPA rewrites are configured on host.
- 401 responses: verify `authToken` is present in `localStorage` and valid.
- CORS issues: confirm API server CORS settings allow your frontend origin.
- Proxy not working: only applies if requests use `/api/...` relative paths; absolute `https://...` URLs bypass the dev proxy.

### License
Proprietary — internal use for Alkarmh. Contact the maintainers for permissions.

### Maintainers
- Alkarmh Team
