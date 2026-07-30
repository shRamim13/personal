# Frontend Project Structure & Conventions

> A reusable **skeleton / scaffold guide** distilled from the `roben-crm-fe` codebase.
> Drop this file into any new React + TypeScript + Vite project and follow it to get the
> same feature-based architecture. It is written so a human **and** an AI agent
> (Claude Code) can both read it and apply the conventions mechanically.

---

## 1. Overview

A **feature-based** single-page app. Each business capability lives in its own
self-contained module under `src/features/*` that owns its API calls, Redux state,
components, hooks, types, and constants. A thin `pages/` layer mounts features into
routes, `components/` holds cross-cutting UI, `common/` holds leaf-level shared kit,
and `store/`, `routes/`, `providers/`, `config/` wire the app together.

**Core rule:** *dependencies point inward and downward.* Pages depend on features;
features depend on shared components and `common/`; `common/` depends on nothing in
the app. **No feature imports another feature.**

---

## 2. Tech Stack

| Layer              | Library                                   | Purpose                                   |
| ------------------ | ----------------------------------------- | ----------------------------------------- |
| Framework          | **React 18**                              | UI                                        |
| Language           | **TypeScript** (strict)                   | type safety                               |
| Build / dev server | **Vite** (`@vitejs/plugin-react-swc`)     | bundling, HMR, env loading                |
| Server state       | **Redux Toolkit + RTK Query**             | data fetching, caching, cache invalidation|
| Client state       | **Redux Toolkit slices** + `redux-persist`| local/UI state, persisted auth etc.       |
| Routing            | **react-router-dom v6**                   | routing, nested layouts                   |
| Design system      | **@robendevs/design-system** (Ant-based)  | primitives, `DesignSystemProvider`        |
| Styling            | **styled-components** + **Tailwind** + CSS vars | theming + utilities             |
| Data grid          | **MUI X DataGrid (Premium)**              | tables                                    |
| Rich text          | **Tiptap**                                | editors                                   |
| i18n               | **i18next / react-i18next**               | translations (`locales/en/*.json`)        |
| Monitoring         | **Sentry** (+ optional Elastic APM)       | errors, route perf                        |
| Testing            | **Cypress** (e2e + component)             | tests                                     |
| Lint / format      | **ESLint + Prettier + Husky + lint-staged** | quality gates                           |

---

## 3. Top-Level `src/` Tree

```
src/
├── main.tsx              # ReactDOM root render; imports global SCSS; mounts <App/>
├── App.tsx               # <AppProvider><AppRoutes/></AppProvider>
├── assets/               # static svg icons (fill/outline), illustrations, logos
├── common/               # CROSS-CUTTING shared kit — leaf level, no feature imports
│   ├── apis/             # shared RTK Query endpoints (files, folders, permissions…)
│   ├── constants/        # *.constant.ts + index.ts barrel (app, http, rtk, i18n, permissions…)
│   ├── hooks/            # reusable use*.hook.ts + ProtectedRoute.tsx + index.ts barrel
│   ├── interfaces/       # shared TS interfaces (api responses, auth, user…)
│   ├── types/            # ambient/global types (RootState, AppDispatch — redux.d.ts)
│   └── utils/            # pure helper functions + index.ts barrel
├── components/           # SHARED UI (not business-feature specific)
│   ├── partials/         # reusable primitives: Form/, Table/, Header/, Rbac/, Sort/, ConfirmModal/, AppDrawer, AppTab…
│   ├── layouts/          # route "shells" (one folder per section) — MAY own slices/, api/, hooks/
│   ├── error/            # ErrorFallback
│   ├── rich-editor/      # Tiptap wrapper (components/, extensions/, constants/, interfaces/, styles/)
│   └── …                 # History/, Workflow/, Apploader, CurrencyText, Unauthorized
├── config/               # one-off init/config: i18n.ts, sentry.ts, styled-theme.ts, axios.ts
├── features/             # THE WORK — one folder per business capability (see §5)
├── locales/
│   └── en/               # one kebab-case .json per feature + index.tsx barrel → enLocales
├── pages/                # THIN route entry points; compose feature + layout, little logic
├── providers/            # AppProvider.tsx (provider tree) + axios.ts + sentry.ts
├── routes/               # Router.tsx + *.route.tsx + paths/*.path.ts + hooks/
├── store/                # configureStore, RTK Query base slices, typed hooks, root slices
├── styles/               # index.scss (+ tailwind directives), global-styles, custom-styles
├── *.d.ts                # ambient decls: svg.d.ts, styled.d.ts, vite-env.d.ts, tiptap.d.ts
└── apm.ts                # optional Elastic APM init (currently disabled)
```

---

## 4. Layering & Dependency Rules

Read these as hard rules — they are what keep the codebase from turning into spaghetti.

- **`pages/` → `features/`** : a page imports a feature's single `index.tsx` entry and a layout. Pages hold almost no logic.
- **`features/` → `components/partials` + `common/`** : features compose shared UI and use shared hooks/utils/constants.
- **A feature OWNS its own `slices/` and `api/`.** These are registered centrally (see §6), but the *code* lives in the feature.
- **No cross-feature imports.** If feature A needs something from feature B, the shared bit moves to `components/` or `common/`.
- **`components/partials` are pure composition** — they may use Form context and the styled-components theme, but **must NOT import the Redux store or any slice**. If a partial needs Redux, it belongs in a feature or a layout.
- **`components/layouts` may own slices/api** — they coordinate feature state and render `<Outlet/>` for child routes, but contain no domain logic.
- **`common/` is leaf-level** — it imports nothing from `features/`, `pages/`, `components/`. Only truly cross-cutting things go here.
- **`store/` aggregates** — it imports feature slices/apis to build the root reducer, but features never import the store's root (only the typed hooks and `common/types`).

```
pages ──▶ features ──▶ components/partials ──▶ common
   │          │                                  ▲
   │          └────────────▶ common ─────────────┘
   └──▶ components/layouts ──▶ (may own slices/api) ──▶ store registration
```

---

## 5. Anatomy of a Feature Module

Every feature is a folder under `src/features/<FeatureName>/`. Use this canonical layout:

```
features/<FeatureName>/
├── index.tsx                      # SINGLE public entry — composes the feature, consumed by a page
├── api/                           # RTK Query endpoints
│   ├── <thing>.api.ts             #   injectEndpoints(...) on protected/publicApiSlice + export hooks
│   └── index.ts                   #   barrel: export * from './<thing>.api'
├── components/                    # feature-local React components (PascalCase .tsx)
│   ├── <subFeatureA>/             #   group by sub-feature (e.g. addContact/, bulkEmail/)
│   │   ├── SomeComponent.tsx
│   │   └── someComponent.styles.ts   # co-located styled-components (camelCase + .styles.ts)
│   └── <subFeatureB>/
├── constants/
│   ├── <area>.constant.ts         #   export const FOO = {...} as const
│   └── index.ts                   #   barrel (include even if only one file)
├── context/                       # OPTIONAL — feature-scoped React Context
│   ├── index.tsx                  #   createContext + useContext hook
│   └── Provider.tsx               #   the Provider component with useState/logic
├── hooks/
│   ├── useThing.hook.ts           #   logic hooks
│   ├── useThing.tsx               #   hooks that return JSX (e.g. table columns)
│   └── index.ts                   #   barrel
├── interfaces/
│   ├── <area>.interface.ts        #   TS interfaces/types, organized by concern
│   └── index.ts                   #   barrel
├── slices/                        # OPTIONAL — Redux local state for this feature
│   └── <feature>.slice.ts         #   createSlice; export actions, reducer, selectors
├── selectors/                     # OPTIONAL — selector hooks wrapping useAppSelector
│   └── <feature>.selector.ts
└── utils/                         # OPTIONAL — pure helpers (NO index.ts barrel needed)
    └── <thing>.util.ts
```

### File-naming suffix conventions

| Suffix / name        | Holds                                    | Casing            | Barrel?       |
| -------------------- | ---------------------------------------- | ----------------- | ------------- |
| `*.api.ts`           | RTK Query `injectEndpoints` + hooks      | kebab-case        | yes (`index.ts`) |
| `*.slice.ts`         | `createSlice` (actions + reducer)        | kebab-case        | optional      |
| `*.selector.ts`      | selector functions / hooks               | kebab-case        | optional      |
| `*.constant.ts`      | `export const X = {…} as const`          | kebab-case        | **yes**       |
| `*.interface.ts`     | interfaces/types                         | kebab-case        | yes           |
| `*.hook.ts`          | logic hooks                              | camelCase `useX`  | yes           |
| `*.tsx` (in hooks/)  | hooks returning JSX                      | camelCase `useX`  | yes           |
| `*.util.ts`          | pure functions                           | kebab-case        | no            |
| `*.styles.ts`        | co-located styled-components             | camelCase         | n/a           |
| `Provider.tsx`       | context provider component               | PascalCase        | n/a           |
| `index.tsx`          | feature public entry                     | —                 | n/a           |
| Components           | React components                         | **PascalCase**    | via folder    |

> **Consistency note:** prefer plural `hooks/` (one feature historically used singular `hook/` — don't copy that).
> Sub-features nested inside `components/` reuse the parent feature's slices via selectors; they do **not** create their own slices.

---

## 6. State Management

**Two layers:** RTK Query for *server* state, slices for *local/UI* state. A feature can use both.

### Base API slices (`src/store/api.ts`)
- `publicApiSlice` — unauthenticated endpoints (login, refresh).
- `protectedApiSlice` — uses `baseQueryWithRefresh`: attaches `Bearer` token from `auth` state, and on a **401** silently calls the refresh-token endpoint, dispatches `setTokens`/`setUser`, and retries the original request once. Endpoints `login`/`refresh` are excluded from the auth header.
- `tagTypes: RTK_QUERY_TAG_TYPES` enables tag-based cache invalidation.

### Feature endpoints — extend, don't recreate
```ts
// features/<F>/api/<thing>.api.ts
export const thingApi = protectedApiSlice.injectEndpoints({
  endpoints: (builder) => ({
    getThings: builder.query({ query: ..., providesTags: [RTK_QUERY_TAGS.THINGS],
      transformResponse: (r) => snakeToCamel(r.data) }),
    addThing: builder.mutation({ query: ..., invalidatesTags: [RTK_QUERY_TAGS.THINGS] }),
  }),
});
export const { useGetThingsQuery, useAddThingMutation } = thingApi;
```
- Backend sends **snake_case** → convert with `snakeToCamel()` in `transformResponse`.
- Reads `providesTags`; writes `invalidatesTags` (the same tag) → auto-refetch.

### Store wiring (`src/store/index.ts`)
- `combineReducers` registers the two API slice reducers (`reducerPath`) + every feature slice reducer.
- Selected slices are wrapped in `persistReducer` using keys from `PERSIST_KEYS` (e.g. `auth`, `invoiceDetails`, `contactsTabs`, workflow slices). Storage is `localStorage` or `sessionStorage`.
- `configureStore({ middleware: getDefaultMiddleware({ serializableCheck: false }).concat([publicApiSlice.middleware, protectedApiSlice.middleware]) })`.
- `devTools` only in development; `setupListeners` enables refetch-on-focus/reconnect; `persistStore(store)` exported as `persistor`.

### Typed access
- `src/store/hooks.ts` exports `useAppDispatch` and `useAppSelector` (`TypedUseSelectorHook<RootState>`). **Always use these**, not raw `useDispatch`/`useSelector`.
- `RootState` / `AppDispatch` types live in **`common/types`** (not `store/`) to avoid circular imports.

### Register a NEW feature slice
1. Write `features/<F>/slices/<f>.slice.ts` (export the reducer).
2. Import it in `store/index.ts` and add `mySlice: mySliceReducer` to `combineReducers`.
3. (Optional) add a `PERSIST_KEYS` entry + `persistReducer` wrapper if it must survive reload.

---

## 7. Routing

Split into **route definitions** and **path constants**:

```
routes/
├── Router.tsx                 # assembles all route objects; wraps useRoutes with Sentry
├── <section>.route.tsx        # exports `<section>Routes` (array of RouteObject)
├── paths/
│   └── <section>.path.ts      # exports `<section>Paths` object (path strings, `as const`)
└── hooks/                     # e.g. useContactsRoutes — routes computed from ACL
```

Conventions:
- **`*.route.tsx`** exports a `*Routes`/`*Route` constant array of `RouteObject`.
- **`*.path.ts`** exports a `*Paths` object. Paths are prefixed with `appName` (from `VITE_APP_NAME`). Dynamic paths are **factory functions** with placeholder defaults: `billingPaths.default()` → `…/:contactsId` (pattern); `billingPaths.default('123')` → real URL.
- Pages are lazy-loaded via a `lazyImport()` util (named exports only) and wrapped in `<Suspense fallback={<AppLoader/>}>`.
- **Chain:** `DefaultLayout → FeatureLayout → PageComponent`. Layouts render `<Outlet/>` for children. Combine route arrays with spread: `children: [...sectionRoutes]`.
- **Auth gating in two places:** session redirect in `DefaultLayout`; per-feature permission gate via `ProtectedRoute` / `useCheckAcl` (shows loader, then Unauthorized if denied).

### Add a NEW routed section
1. `routes/paths/<section>.path.ts` → export `<section>Paths`.
2. `routes/<section>.route.tsx` → export `<section>Routes` using those paths + `lazyImport` page.
3. Spread `<section>Routes` into the right parent in `Router.tsx`.
4. Create the layout in `components/layouts/<Section>Layout/` and the page in `pages/<Section>/`.

---

## 8. App Bootstrap & Providers

`main.tsx` renders `<App/>`, which is `<AppProvider><AppRoutes/></AppProvider>`.

**Provider nesting order is load-bearing — keep it exactly:**
```
<Provider store={store}>                       // Redux — outermost (context for everything)
  <DesignSystemProvider theme={…}>             // before Suspense (design-system needs context during lazy load)
    <Suspense fallback={<Spin/>}>              // lazy route/component fallback
      <ErrorBoundary fallback={<ErrorFallback/>}>
        <GlobalStyles/> <CustomStyles/>        // inject :root CSS variables BEFORE theme uses them
        <ThemeProvider theme={styledTheme}>    // styled-components theme = var(--token) references
          <AircallProvider>                    // needs router context
            <BrowserRouter>{children}</BrowserRouter>
          </AircallProvider>
        </ThemeProvider>
      </ErrorBoundary>
    </Suspense>
  </DesignSystemProvider>
</Provider>
```
- `initI18n()` and `initSentry()` are called at **module scope** (run once before render). `LicenseInfo.setLicenseKey()` (MUI) likewise.
- **Theming:** `GlobalStyles` defines CSS variables on `:root`; `styledTheme` (in `config/styled-theme.ts`) maps readable keys → `var(--token)` strings. If GlobalStyles fails to inject, styled-components render with fallback values — this coupling is intentional but invisible.
- Tailwind preflight is **disabled** (design-system provides resets) — don't re-enable it.

---

## 9. Shared Layers — who holds what

| Folder                 | Use for                                                                 | May import Redux? |
| ---------------------- | ----------------------------------------------------------------------- | ----------------- |
| `components/partials/` | Reusable UI primitives (Form fields, Table cells, Modals, Tabs, RBAC)   | **No**            |
| `components/layouts/`  | Route shells per section; render `<Outlet/>`; coordinate feature state  | Yes (own slices)  |
| `common/`              | Cross-cutting non-UI kit: constants, hooks, types, utils, shared apis   | Types/hooks only  |
| `config/`              | One-time init/config (i18n, sentry, theme, axios interceptors)          | No                |
| `features/`            | Business logic + feature UI + feature state                             | Yes (owns it)     |

---

## 10. i18n

- One JSON per feature in `locales/en/<kebab-name>.json` (nested objects, `{{var}}` interpolation).
- All files barrel-exported from `locales/en/index.tsx` into `enLocales`; `LocaleType` is **inferred** from its keys.
- `I18_MAIN_KEYS` maps UPPERCASE namespace keys → camelCase keys; **always pass these constants** to `useLocales`, never string literals.
- Usage: `const { locale, dynamicLocale } = useLocales(I18_MAIN_KEYS.CONTACTSLAYOUT);` → `locale.subNav.basicInfo` or `dynamicLocale('subNav.basicInfo', { name })`.
- Add a language: add `locales/<lang>/`, register in the i18n resources, expand `I18N_LANGUAGES`.

---

## 11. Permissions / RBAC

- Permission strings use dot-notation `crm.<domain>.<subdomain>.<action>` (e.g. `crm.billing.invoices.create`), stored in `PERMISSIONS_LIST`. **Never** hardcode the string — import the constant.
- `useCheckAcl(permission)` → `{ canView, isLoading }`. Wrap gated UI in `<ProtectedRoute>` (shows loader, then Unauthorized).
- `usePermissionPairs()` handles hierarchical view/edit/create/delete groups for permission-management UIs.

---

## 12. Conventions Cheat-Sheet

- **Imports use path aliases, not relative paths**: `import { X } from "common/hooks"`. Aliases are auto-generated by `vite.config.ts` from each top-level `src/` subdir name (+ `tsconfig` `"paths": { "*": ["./src/*"] }`). **Adding a new top-level `src/` folder creates its alias automatically** — no config edit.
- **Always import from the barrel** (`common/constants`), never a deep file (`common/constants/x.constant.ts`) — keeps refactors safe.
- **Every categorical folder has an `index.ts` barrel** (`constants/`, `hooks/`, `interfaces/`, `types/`, `utils/`, feature `api/`). `utils/` inside a feature is the exception (import directly).
- **Components: PascalCase. Non-component files: kebab-case with a typed suffix.**
- **A feature exposes exactly one entry: `index.tsx`.** Pages import that, nothing deeper.
- **No cross-feature imports** — promote shared code to `components/` or `common/`.
- **Use `useAppSelector`/`useAppDispatch`**, never raw react-redux hooks.
- **Backend is snake_case** → convert with `snakeToCamel()` in `transformResponse`.
- **Use the theme** (`theme.colors`, `theme.fontSizes`) via styled-components — don't hardcode colors.
- **Strict TS + ESLint `--max-warnings 0`** — unused vars/imports fail the build. No `console` except `warn`/`error`.

---

## 13. Tooling & Scripts

```
npm run dev       # vite dev server (default port 4002, override VITE_PORT)
npm run build     # tsc type-check + vite build (NODE_OPTIONS=--max-old-space-size=2048)
npm run lint      # eslint . --ext ts,tsx --max-warnings 0
npm run format    # eslint --fix
npm run cypress:open
npm run prepare   # installs Husky hooks
```
- **Env vars**: client-exposed vars must be prefixed `VITE_*`; typed in `vite-env.d.ts` (`ImportMetaEnv`). `.env` is gitignored — populate locally from `.env.example`.
- **Vite `base`** is `/crm/` — change it (and `index.html`) if deploying under a different path.
- **Git hooks (Husky):** `pre-commit` runs `lint-staged` (ESLint `--fix` on staged `*.ts/*.tsx`); `pre-push` blocks the `master` branch and runs a full `build`.
- **Prettier import order:** third-party → `pages/` → `components/` → `features/` → `common/constants/` → `common/hooks/` → `context/` → `store` → `common/utils/` → `assets/` → relative. Groups separated by blank lines.
- **Tests:** Cypress e2e + component, with per-environment config files (LOCAL / STAGING / PRE-PROD / PROD-US / PROD-APAC).
- **Ambient types** in `src/*.d.ts`: `svg.d.ts` (svgr imports), `styled.d.ts` (theme typing), `vite-env.d.ts` (env), `tiptap.d.ts`.

---

## 14. Step-by-Step: Add a New Feature

1. **Create** `src/features/<FeatureName>/` with sub-folders: `api/ components/ constants/ hooks/ interfaces/` (+ `slices/ selectors/ context/ utils/` if needed).
2. **API:** add `api/<thing>.api.ts` (`protectedApiSlice.injectEndpoints`) + `api/index.ts` barrel. Define/extend `RTK_QUERY_TAGS`.
3. **State (if local UI state):** add `slices/<f>.slice.ts`; register in `store/index.ts` `combineReducers` (+ `PERSIST_KEYS`/`persistReducer` if persisted).
4. **Types & constants:** add `interfaces/*.interface.ts` + barrel, `constants/*.constant.ts` + barrel.
5. **UI:** build PascalCase components under `components/<subFeature>/`, co-locate `*.styles.ts`. Logic in `hooks/use*.hook.ts`.
6. **Entry:** compose the feature in `index.tsx` (wrap in its `context/Provider.tsx` if it has context).
7. **Routing:** add `routes/paths/<section>.path.ts` + `routes/<section>.route.tsx`; spread into `Router.tsx`.
8. **Layout/Page:** add `components/layouts/<Section>Layout/` and `pages/<Section>/index.tsx` that mounts the feature.
9. **i18n:** add `locales/en/<feature>.json`, register in `locales/en/index.tsx`, add an `I18_MAIN_KEYS` entry; use `useLocales`.
10. **Permissions:** add permission constants to `PERMISSIONS_LIST`; gate with `ProtectedRoute` / `useCheckAcl`.
11. **Verify:** `npm run lint && npm run build`.

---

## 15. Gotchas to Carry Forward

- **Provider order is functional, not cosmetic** — reordering breaks design-system, theming, or routing context (see §8).
- **Redux-persist has no schema versioning** — changing a persisted slice's shape can silently fail rehydration; bump the persist key or clear storage.
- **`bypassAcl` must never ship enabled** — it short-circuits permission checks for dev only.
- **`--max-warnings 0`** — even one lint warning fails CI; the `pre-push` hook runs a full build.
- **MUI license is set at module load** — an invalid/expired key degrades premium components silently (no throw).
- **Multiple styling systems coexist** (Tailwind + styled-components + design-system + MUI) — watch specificity; prefer theme tokens over hardcoded values.
