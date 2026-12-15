# SmartOps Frontend

The Next.js app provides the chat interface, file uploads, and session switching. See the [SmartOps README](../README.md) for the project overview and full local setup.

## Development

With the backend running, execute these commands from `frontend/`:

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. The browser uses `http://localhost:8000` for the API by default. To use a different backend, set `NEXT_PUBLIC_API_URL` in `.env.local` and restart the dev server. When deploying, set it before building the frontend and include the frontend origin in the backend’s `CORS_ORIGINS`.

## Checks

```sh
npm run lint
npm run build
```

The chat screen and workspace logic live in [`src/app/page.tsx`](src/app/page.tsx). Global styles live in [`src/app/globals.css`](src/app/globals.css).
