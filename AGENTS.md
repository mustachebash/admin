# AGENTS.md — Mustache Bash Admin

Guidance for AI coding agents (and humans) working in this repo. This file is
provider-agnostic; tool-specific files such as `CLAUDE.md` point here.

This file describes how the admin app is built and how new work should be
built. Where existing code still does something differently, treat this file
as the standard and bring the code you touch in line with it.

## What this repo is

The staff app for The Mustache Bash: the dashboard, orders, transactions,
guests, promos, check-in at the door, ticket inspection and settings. It is an
internal, signed-in single-page app. There is no server code here; everything
it shows or changes goes through the Mustache Bash API (`mustachebash/api`).

It is a Vite + TypeScript + React SPA. Server state lives in TanStack Query.
The UI is built from shadcn/ui components that sit on a small design system of
tokens. There is no Redux or other global store.

It is used two ways, and both matter:

- **At a desk:** staff working through orders, transactions, promos and
  reports on a laptop.
- **At the door:** doormen checking guests in on a phone, outdoors, in a hurry,
  often on a weak connection. Check-in, guest lookup and the QR scanner must be
  fast, readable and usable one-handed.

## Where this repo lives

This repo is a git submodule of `mustachebash/development`, which runs it with
the API, Postgres, nginx and the public site in Docker Compose. Read that
repo's `AGENTS.md` for the stack, local URLs and the rules on testing with
Mailgun and Mailchimp. This file doesn't repeat them.

- Features and fixes land as PRs **on this repo**, against `main`.
- Never bump this repo's submodule pointer in `development` as part of a
  feature. Pointers there are allowed to be stale and get bumped later in their
  own PR, only when someone asks for it.
- If a change here needs a new or changed endpoint, that's a separate PR on the
  API repo. Land the API change first, or keep the UI working against the old
  shape.

## Running it

- **Parent checkout with Compose available:** run `docker compose up` from
  `development`. The `admin` service runs `npm start` (the Vite dev server on
  port 8080) behind the dev nginx proxy at
  `https://admin-mustachebash.local.mrstache.io` or
  `https://admin.mustachebash.localhost`.
- **Standalone checkout:** `npm ci`, then `npm test` and `npm run build`. Both
  pass without the API. To click through the app, point it at the
  development API or mock the API (see "Validation").
- **Never point the app at the production API** from a dev server or a cloud
  session. `npm run build` uses `.env.production`, so a production build served
  locally talks to production.
- **Parity:** CI and production build the Alpine Docker image. If native and
  Docker disagree, Docker wins.

Commands (`package.json`):

```bash
npm start            # vite dev server (what Compose runs), port 8080
npm run build        # tsc --noEmit && vite build -> dist/
npm test             # eslint + tsc --noEmit + prettier --check + vitest run (what CI runs)
npm run test:watch   # vitest in watch mode
npm run format       # prettier --write
npm run lint:fix     # eslint --fix
```

## Stack

| Concern       | Choice                                                         |
| ------------- | -------------------------------------------------------------- |
| Build and dev | Vite, `@vitejs/plugin-react`                                   |
| Language      | TypeScript, `strict`, no `any`                                 |
| UI library    | React (function components and hooks only)                     |
| Routing       | React Router                                                   |
| Server state  | TanStack Query (`@tanstack/react-query`)                       |
| Client state  | React state, a few contexts, and the URL. No Redux, no store.  |
| Components    | shadcn/ui (Radix primitives), owned in `src/components/ui/`    |
| Styling       | Tailwind CSS v4 on design tokens (CSS variables)               |
| Class linting | `eslint-plugin-better-tailwindcss` (unknown classes fail lint) |
| Icons         | `lucide-react`                                                 |
| Forms         | React Hook Form + Zod, through the shadcn `Form` components    |
| Tables        | TanStack Table through the shadcn data table pattern           |
| Charts        | shadcn charts (Recharts) themed from the tokens                |
| Toasts        | shadcn `Sonner`                                                |
| Dates         | `date-fns`                                                     |
| QR scanning   | `html5-qrcode`, wrapped in one component                       |
| Auth          | Google sign-in (`@react-oauth/google`), API-issued JWTs        |
| Tests         | Vitest, React Testing Library, MSW for API mocks               |

Don't add a second library for something on this list.

## Layout

```
src/
├── main.tsx                 # entry: providers (QueryClient, Google OAuth, user), router
├── App.tsx                  # route table and the signed-in app shell
├── config.ts                # every env var, read once and exported
├── styles/
│   ├── tokens.css           # design tokens: color, type, radius, spacing, motion
│   └── globals.css          # Tailwind import, @theme mapping of tokens, base styles
├── lib/
│   ├── api-client.ts        # the one fetch wrapper: auth header, token refresh, APIError
│   ├── query-client.ts      # the one QueryClient and its defaults
│   ├── auth.ts              # session, roles, checkScope
│   ├── format.ts            # money, numbers, dates
│   └── utils.ts             # cn() and small shared helpers
├── components/
│   ├── ui/                  # shadcn/ui components (generated, then owned)
│   └── ...                  # app-level shared components built from ui/ (AppShell, PageHeader, DataTable, EmptyState, ConfirmDialog, QrScanner)
├── features/
│   ├── dashboard/
│   ├── orders/
│   ├── transactions/
│   ├── guests/
│   ├── promos/
│   ├── check-in/
│   ├── inspect/
│   └── settings/
├── types/                   # API resource types shared across features
└── test/                    # test setup, MSW handlers and fixtures
```

Each feature folder has the same shape:

```
features/orders/
├── api.ts          # query keys, query and mutation hooks for this resource
├── routes.tsx      # the feature's route elements (views)
├── components/     # components used only by this feature
└── *.test.tsx      # tests next to what they cover
```

A component used by two features moves to `src/components/`. A component that
only wraps a shadcn primitive with a different look is a variant in
`components/ui/`, not a new component.

## Architecture and patterns

### App shell and routing

- `App.tsx` holds the whole route table. Signed-out users only reach `/login`.
- A route guard checks the signed-in user's role before rendering a section,
  and a matching check hides nav items the user can't use.
- The signed-in shell is one layout: a sidebar on desktop, a sheet menu on
  mobile, a header with the event selector, and the page.
- Lists keep their filters, search, sort and page in the URL search params, so
  a view can be reloaded or shared and the back button works.
- Every route renders inside the error boundary and shows a skeleton while its
  first query loads, an empty state when there's nothing, and an error state
  with a retry when a query fails.

### Server state: TanStack Query

All data from the API is server state and lives in TanStack Query. Components
don't keep copies of it in `useState`, and nothing fetches in `useEffect`.

- **One QueryClient** in `lib/query-client.ts` sets the defaults: a short
  `staleTime`, refetch on window focus and reconnect, and no retries for 4xx
  responses. Override per query only with a comment saying why.
- **Each feature's `api.ts`** owns its resource:
    - a query key factory, for example `orderKeys.all`, `orderKeys.list(filters)`,
      `orderKeys.detail(id)`;
    - query hooks (`useOrders(filters)`, `useOrder(id)`) built with
      `queryOptions` so keys and fetchers stay together;
    - mutation hooks (`useRefundOrder()`, `useUpdateGuest()`).
- **Components call hooks, never `apiClient`.** Only `api.ts` files import the
  API client.
- **Mutations keep the cache true.** On success, update the affected detail
  with `setQueryData` when the response is the new record, and invalidate the
  lists it appears in. Use optimistic updates only for quick, reversible
  toggles (check-in, VIP flag), always with a rollback on error.
- **Event-scoped data** includes the event ID in its query key, so switching
  events never shows the previous event's data.
- **Check-in data stays fresh.** Guest lists and check-in status use a short
  `staleTime` and refetch on focus, because several doormen check in the same
  list at once.
- The React Query Devtools load in development only.

### Client state

- **Local UI state** (open dialogs, form drafts, toggles) is `useState` in the
  component that owns it.
- **Shared app state** is limited to two contexts: the signed-in user and the
  selected event. Add a third only with a clear reason.
- **URL state** holds anything a user would expect to survive a reload:
  filters, search, sort, page, selected tab.
- No Redux, Zustand, MobX or other global store.

### Talking to the API

- The base URL comes only from `API_HOST` in `config.ts`. Paths are relative to
  `/v1` and built by `lib/api-client.ts`; never hard-code a host.
- `api-client.ts` attaches the access token, refreshes it once on a 401 and
  retries the request, and signs the user out when refreshing fails. Queries
  and mutations just see a thrown `APIError` with `statusCode` and
  `responseBody`.
- Type every request and response with types from `src/types/`. Narrow
  unknown data; don't cast.
- The API contract lives in `mustachebash/api` (see its `AGENTS.md`). A change
  to a response shape there is a change here.

### Auth and roles

- Staff sign in with Google; the API exchanges that for an access token and a
  refresh token. Only `mustachebash.com` accounts are accepted.
- Roles, most to least privileged, as this app ranks them: `root`, `god`,
  `admin`, `write`, `doorman`, `read`. `checkScope(role, required)` in
  `lib/auth.ts` is the only place that ranks roles.
- What each role sees:
    - `doorman`: check-in and guests only.
    - `read`: the dashboard, check-in and guests.
    - `write`: adds orders and promos.
    - `admin`: adds transactions, inspect and settings.
    - `god` / `root`: everything.
- Hiding a route or button is a convenience, not security. The API enforces
  permissions on every request. Never rely on the UI to protect an action, and
  don't add client-side checks that pretend to.
- Tokens live in `localStorage` under the existing keys. Never log them or put
  them in a URL.

### Actions with real consequences

Refunds, voids, comps, ticket transfers, guest edits and promo changes act on
real orders, money and tickets in production.

- Every such action goes through a `ConfirmDialog` (shadcn `AlertDialog`) that
  says exactly what will happen, to whom and for how much. No `window.confirm`.
- The confirm button names the action ("Refund $120.00"), and disables while the
  mutation runs so it can't be pressed twice.
- Show the result with a toast, and the API's error message when it fails.

## Design system and UI

The design system comes first. Tokens define the look, shadcn components are
built from the tokens, and features are built from the components. Features
never style around the system.

### Tokens

- All tokens are CSS variables in `src/styles/tokens.css`: semantic colors
  (`--background`, `--foreground`, `--card`, `--primary`, `--muted`,
  `--accent`, `--destructive`, `--border`, `--ring`, plus `--success` and
  `--warning`), chart colors (`--chart-1` …), radius, font families and motion
  durations.
- `globals.css` maps the tokens into Tailwind with `@theme`, so utilities like
  `bg-primary` and `text-muted-foreground` resolve to tokens.
- Components and features use semantic utilities only. No raw hex values,
  no arbitrary color values (`bg-[#303032]`), no inline color styles.
- A token change is a design system change: make it in `tokens.css`, and say
  in the PR which components it affects.

### The look

The admin is a working dashboard, not the public site. It does not use the
salesy public brand. The look is clean, calm and timeless:

- **Charcoal and white.** The base palette is charcoal (`#303032`) and an
  off-white (`#f2f2f2`), with a few steps of gray between them for cards,
  borders and muted text. The app sits on the charcoal; text and key surfaces
  are the off-white.
- **Muted pastels for meaning.** Status colors (success, warning, destructive,
  info) and chart series are soft, desaturated pastels that read clearly on
  charcoal. Nothing neon, nothing saturated, no gradients.
- **Brand colors only as highlights.** A website brand color can be the
  `--primary` or an accent for links, focus rings and the active nav item. It's
  optional, and it never becomes a background or a large fill.
- **Two brand marks, nothing else.** The classic Mustache Bash logo (in the app
  shell) and the Fro Man (favicon, sign-in, empty states) are the only branded
  elements. No brand illustration, patterns or photography elsewhere.
- **Type.** Proxima Nova for UI text and numbers, from Adobe Typekit (loaded in
  `index.html`). League Gothic is reserved for the occasional display heading,
  not body or data.
- **Light theme.** Light-theme tokens (off-white surface, charcoal text, same
  pastels) are defined alongside the default so a light mode needs no
  component changes.

### Components (shadcn/ui)

- shadcn components are added with the CLI (`npx shadcn@latest add <name>`),
  configured by `components.json`, and land in `src/components/ui/`. They are
  our code: edit them to fit the tokens and add variants with `cva`.
- Use an existing `ui/` component or variant before making a new one. Build
  app-level components (`DataTable`, `PageHeader`, `EmptyState`,
  `ConfirmDialog`, `StatCard`) from `ui/` primitives.
- Compose class names with `cn()` from `lib/utils.ts`.
- Every class must be a real Tailwind utility or come from the tokens. Lint
  fails on a class Tailwind doesn't know, so there are no no-op classes (see
  "Formatting and linting").
- Don't add CSS Modules, styled-components or another component library. The
  only stylesheets are `tokens.css` and `globals.css`.
- Icons come from `lucide-react`. Inline SVG is only for the Bash logo.

### Layout and responsiveness

- Mobile first. Every view works at 360px wide; desk-heavy views (tables,
  reports) may switch to cards or fewer columns on small screens.
- Use Tailwind's default breakpoints; don't add custom ones.
- Door-facing views (check-in, guests, inspect) use large tap targets (at
  least 44px), high contrast and no hover-only controls.

### Accessibility

- Use the Radix-based components as built; don't strip their roles, focus
  handling or keyboard support.
- Every control has a visible label or an `aria-label`. Every dialog has a
  title.
- Respect `prefers-reduced-motion`.

## Forms

- Forms use React Hook Form with a Zod schema, through the shadcn `Form`
  components, so labels, descriptions and errors render the same way
  everywhere.
- The Zod schema is the form's type. Keep it next to the form.
- Submit through a mutation hook; disable the submit button while it runs and
  show the API's validation errors on the right fields.

## Charts

- Charts use the shadcn chart components (Recharts), colored from the
  `--chart-*` tokens.
- Chart data comes from query hooks and is shaped in a selector, not in the
  component's render.

## Environment and config

All env vars are read in `src/config.ts` and nowhere else, and typed in
`src/vite-env.d.ts`. Every `VITE_` variable is **bundled into the browser**,
so only public values go in them. Never put a secret in an env file.

| Var                          | Purpose                                 |
| ---------------------------- | --------------------------------------- |
| `VITE_API_HOST`              | API base URL                            |
| `VITE_TICKET_LINK_HOST`      | public site host for "my tickets" links |
| `VITE_BRAINTREE_HOST`        | Braintree control panel host, for links |
| `VITE_BRAINTREE_MERCHANT_ID` | Braintree merchant ID, for links        |
| `VITE_GOOGLE_CLIENT_ID`      | Google sign-in client ID                |

`.env.development` and `.env.production` are committed because these values
are public. Event IDs, client IDs and contact details don't get hard-coded in
components; the current event comes from the API's event list.

## Build, CI and releases

- **Dockerfile** is multi-stage: `base` → `build-deps` (`npm ci`) → `build`
  (bind-mounts the source and config, runs `npm run build`) → `release` on
  nginx with `admin.mustachebash.conf`, serving `dist/` as a SPA. New build
  inputs outside the existing bind mounts need a mount in the `build` stage.
- **CI** (`continuous-integration.yml`, on PRs): `npm cit` (install plus
  `npm test`), then builds and pushes the image to
  `ghcr.io/mustachebash/admin`. Keep it green.
- **Production** (`deployment.yml`): publishing a GitHub release builds the
  image and deploys it to DigitalOcean App Platform (`mustachebash-admin`).
  Never create a tag or publish a release unless asked; publishing deploys to
  production.
- Node is pinned in the Dockerfile and CI. Keep them on the same version, and
  don't add another place that pins it.

## Standards going forward

- TypeScript is `strict` with no `any`. Type API resources in `src/types/`.
- Function components and hooks only. No class components except the error
  boundary.
- Import with the `@/` alias (`@/components/ui/button`).
- Data access goes through feature `api.ts` hooks; UI goes through
  `components/ui/` and the tokens.
- Add a dependency only when it clearly earns it, and commit the updated
  `package-lock.json`. Install with `npm ci` unless you're intentionally
  changing dependencies.
- No `console.log`. Use `console.error` only for errors you can't surface to
  the user.
- Before pushing: `npm test` and `npm run build` must pass.

## Validation

- `npm test` and `npm run build` on every change.
- Tests run in Vitest with React Testing Library. Mock the API with MSW
  handlers in `src/test/`; tests never call a real API.
- Cover `api.ts` hooks (keys, cache updates after mutations) and any view with
  a consequential action (refund, transfer, check-in).
- For UI changes, run the app against the development API from `development`,
  or against MSW in the browser, and check it at phone (about 375px) and
  desktop widths. Include before and after screenshots in the PR.
- Test interactive changes with keyboard and pointer, and check door-facing
  views on a real phone or a mobile emulator.
- Report what you tested, the results and any checks you couldn't run.

## Formatting and linting

Prettier (`prettier.config.mts`): tabs (width 4), single quotes, no trailing
commas, `arrowParens: avoid`, print width 200, 2-space YAML, with the Tailwind
Prettier plugin sorting classes. `.editorconfig` matches: tabs by default,
2 spaces for YAML and `package.json`, LF endings, final newline.
`npm run format` is safe to run across the repo.

ESLint (`eslint.config.js`) runs TypeScript, React and React Hooks rules, plus
`eslint-plugin-better-tailwindcss` for class names:

- Its `correctness` rules are errors, with `entryPoint` set to
  `src/styles/globals.css` so it reads the Tailwind v4 theme and tokens.
- `better-tailwindcss/no-unknown-classes` fails on any class Tailwind doesn't
  generate: typos, made-up names, leftovers from removed styles. A class that
  silently does nothing never reaches `main`.
- It checks `className`, `cn()` and `cva()` out of the box. A new helper that
  builds class strings gets added to the plugin's settings.
- Class order is left to the Prettier plugin, so the plugin's ordering rule
  stays off.
- Unknown classes fail `npm test`, and so CI. Fix the class or define the
  token; don't disable the rule inline.

## Git and PRs

- Default branch is `main`. Branch with a short prefix: `feature/…`, `fix/…`,
  `update/…`.
- One concern per PR. Describe what changes for staff using the app
  (before/after), with screenshots for visual changes, and list any API
  endpoints the change starts or stops using.
- Don't merge your own PR, and don't publish releases or tags.

## Don't

- Don't point the app at the production API or run real refunds, voids,
  transfers or comps while testing.
- Don't add Redux or another global store, CSS Modules, or a second component
  library.
- Don't fetch in `useEffect` or call the API client from components.
- Don't use raw colors or one-off styles outside the tokens, or classes
  Tailwind doesn't know.
- Don't treat hidden UI as access control.
- Don't put secrets, tokens or personal contact details in env files, code or
  logs.
- Don't edit `dist/`; it's generated.
- Don't bump this repo's pointer in `development`.
