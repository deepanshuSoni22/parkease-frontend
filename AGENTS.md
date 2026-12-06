# ParkEase Frontend Agent Guide

## Project Shape

- Vite 5 + React 18 SPA, React Router 6, React Bootstrap 5.
- Entry flow: `src/main.jsx` mounts `AuthProvider`, then `src/App.jsx` owns route selection.
- Shared session state is `AuthContext`; feature data is generally kept in page or hook state.
- Read `src/App.jsx`, `src/state/AuthContext.jsx`, `src/services/api.js`, `src/config/env.js`, and `src/constants/navigation.js` before cross-cutting auth, route, or API changes.

## Routes and Roles

- `/login` is public. The protected `/` route tree is in `src/App.jsx`.
- `ProtectedRoute` checks authentication; it is not a role guard.
- `RoleRoute` exists but is not currently mounted in `App.jsx`. Do not treat sidebar filtering or `ROLE_NAV` alone as authorization.
- Keep UI role behavior aligned with `SIDEBAR_GROUPS` and `ROLE_NAV`, and enforce real permissions through the backend.
- Preserve the `/lots/:lotId` nested route shape and the catch-all redirect to `/`.

## API and Session Conventions

- Use the shared `api` service for `/api/v1` calls; do not create separate fetch wrappers for normal JSON requests.
- API requests use `credentials: 'include'`. Mutating requests expect the `XSRF-TOKEN` cookie and send `X-XSRF-TOKEN` through `buildHeaders`.
- Form login uses `URLSearchParams` and `{ form: true }`; JSON is the default body format.
- Preserve `204` handling and API error rejection behavior in `src/services/api.js`.
- Session bootstrap uses health plus `/api/v1/auth/me`. Update `AuthContext` for changes to login, logout, registration, or session refresh behavior.

## Live Updates and Environment

- Use `@stomp/stompjs` for STOMP/SockJS work, not the legacy `stompjs` package.
- SockJS URLs use the HTTP(S) API base plus `APP_CONFIG.wsPath`; do not turn it into a bare `ws://` URL.
- New slot availability subscriptions should follow `src/services/slotAvailability.js` and clean up STOMP resources on teardown.
- Cross-page refresh currently uses the `parkease:slots-refresh` browser event. Reuse that pattern unless a larger state model is explicitly needed.
- `Vite` environment overrides are `VITE_API_BASE_URL`, `VITE_LOCAL_API_BASE_URL`, `VITE_WS_PATH`, and `VITE_WS_TOPIC_SLOT_AVAILABILITY`.
- Development connects to `http://localhost:8080`; production defaults to `https://parkeasebackend.me`.

## UI and Code Style

- Keep React components in `src/components`, feature pages in `src/pages`, and reusable state in `src/hooks` or `src/state`.
- Use existing React Bootstrap components and `src/styles/app.css` patterns rather than introducing a separate UI framework.
- Add accessible names to icon-only controls and preserve responsive behavior for sidebar/offcanvas navigation.
- Keep route loaders, auth loading, and API errors scoped to the owning component or hook.
- Do not introduce a global store or router redesign when local state or an existing context/hook is sufficient.

## Build and Validation

- Install: `npm install`
- Development server: `npm run dev`
- Production build: `npm run build`
- Local preview: `npm run preview`
- No lint or test script is configured. Run `npm run build` after frontend changes.
- `vercel.json` rewrites all paths to `index.html`; preserve this for `BrowserRouter` deep-link deployment.
- `vite.config.js` maps `global` to `globalThis` for SockJS compatibility; retain this if dependencies or WebSocket setup change.
