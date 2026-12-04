# AGENTS.md

Instructions for every AI coding agent (Claude Code, Codex, Cursor, Copilot,
Gemini / Antigravity) and for people. This file is the single source of truth:
`CLAUDE.md` only imports it, and the topic rules live in `.agents/rules/`.

## Ground rules for agents

1. **Never edit this file or `.agents/rules/` to make them describe your
   code.** If a rule blocks what you are doing, stop and ask. Change the rules
   only when the person asked for that change.
2. **Expo HAS CHANGED.** Read the exact versioned docs at
   https://docs.expo.dev/versions/v58.0.0/ and the installed `.d.ts` in
   `node_modules` before writing code. Several APIs here (Testing Library v14,
   `Stack.Protected`, `usePreventRemove`, `performAndroidHapticsAsync`) differ
   from what older examples show.
3. **Verify before claiming.** Run `yarn typecheck`, `yarn lint`, `yarn test`
   and `yarn doctor`, and report the real exit codes. Never say something
   passes without having run it.
4. **Don't silence a lint rule to make a diff look clean.** Every
   `eslint-disable` must name the rule and say why after `--`; the lint fails
   otherwise. Most rules below exist because an agent broke them in a real
   project.

## Project

Expo boilerplate. Every app starts from a clone of this, so a mistake here is
copied into every project — prefer the correct fix over the quick one.

**Stack:** Expo SDK 58 · React Native 0.88 · React 19.3 (Compiler on) ·
Expo Router (typed routes) · NativeWind 5 + Tailwind 4 · TanStack Query 5 ·
Zustand 5 · React Hook Form + Zod 4 · MMKV 4 + SecureStore · Reanimated 4 ·
Jest + Testing Library v14

## Commands

```bash
yarn start          # dev server
yarn android        # build and run (dev build required, Expo Go is not enough)
yarn ios
yarn typecheck      # tsc --noEmit
yarn lint           # ESLint, fails on a 6th warning (--max-warnings 5)
yarn lint:fix
yarn format         # Prettier
yarn test           # Jest
yarn test:watch
yarn test:coverage
yarn doctor         # expo-doctor
```

A pre-commit hook runs ESLint and Prettier on the staged files and then
`yarn typecheck`. CI runs lint, typecheck and tests on every push and PR.

## Read before acting

These files carry decisions already made. Read the relevant one **before**
writing code in that area, not after something breaks.

| Before you                                        | Read                                           |
| ------------------------------------------------- | ---------------------------------------------- |
| Write or change any test                          | `.agents/rules/testing.md`                     |
| Touch navigation, guards or `app/index.tsx`       | `.agents/rules/gotchas.md`                     |
| Touch storage, haptics, auth or the token refresh | `.agents/rules/gotchas.md`                     |
| Style a component, or add one with default styles | `.agents/rules/gotchas.md` + "Theming" below   |
| Add, remove or bump a dependency                  | `.agents/rules/gotchas.md`, then `yarn doctor` |
| Write a commit message or open a PR               | `CONTRIBUTING.md`                              |

## Non-negotiables

1. **`src/app/index.tsx` is a dispatcher**, never a screen.
2. **Colors come from `theme/colors.ts`.** No hardcoded hex, no colors built
   from strings.
3. **Theme with paired classes** (`text-neutral-600 dark:text-neutral-300`),
   not with `isDark ? … : …` in `style`.
4. **A component lives at the lowest common ancestor of its consumers.** One
   screen → `components/screens/<route>`; more than one → `components/ui`.
5. **Screens reach the API only through `hooks/api`.**
6. **English in code, Portuguese only in strings the user reads.**

## Enforced by the linter

These fail `yarn lint`, so the error message is your guide. They are listed so
you know the reason before you hit them.

| Rule                                                                               | Lint rule                                                      |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| No `Pressable`/`TouchableOpacity`/`Image` from RN, no `z` from `zod`               | `no-restricted-imports`                                        |
| No relative import 3+ levels deep                                                  | `no-restricted-imports`                                        |
| No hex color literals                                                              | `react-native/no-color-literals`                               |
| No colors built from strings (`${colors.x}1F`)                                     | `no-restricted-syntax`                                         |
| No `isDark ?` inside `style` of `Text`/`View`/`ScrollView`/`TextInput`/`Pressable` | `no-restricted-syntax`                                         |
| Layers point downward; screens never import `services/api`                         | `import/no-restricted-paths`                                   |
| A route imports only its own screen components (or an ancestor route's)            | `local/screen-boundaries`                                      |
| `ui/` and `layout/` never import `screens/`                                        | `import/no-restricted-paths`                                   |
| No file over 300 lines (tests excluded)                                            | `max-lines`                                                    |
| `eslint-disable` names the rule and gives a reason                                 | `local/require-disable-description`                            |
| No import cycles                                                                   | `import/no-cycle`                                              |
| `type` not `interface`, arrow-function components                                  | `consistent-type-definitions`, `function-component-definition` |
| No more than the 5 known warnings                                                  | `--max-warnings 5`                                             |

The linter cannot judge everything. Read "Components" and "Theming" below even
when the lint is green.

## Architecture

### Folder map

```
src/
  app/                Routes. Expo Router, file-based.
    index.tsx         Anchor route. Dispatcher only — see conventions.
    (auth)/           Guarded by `!user`
    (main)/           Guarded by `!!user`
    _layout.tsx       Providers + ProtectedStack
  components/
    ui/               Generic pieces. Consumed by more than one screen.
    layout/           App chrome (TabBar, ErrorBoundary, screen shell).
    screens/          Mirror of app/. Single-screen components.
  constants/          Query keys. Never inline a key string.
  contexts/           React contexts (AuthContext)
  hooks/
    api/              Server calls. One hook per endpoint.
    common/           Reusable hooks, exported through index.ts
  services/
    api/              Raw API functions. No React.
    http.ts           Axios instance, auth header, deduplicated 401 refresh
    queryClient.ts    QueryClient singleton
  store/              Zustand stores
  test/               Test helpers. Never imported by app code.
  theme/              colors.ts (source of truth) + global.css
  types/              Domain and API types (TUser, TAuthSession, TProblemDetails)
  utils/              Pure helpers. No React, no imports from components.
  validation/         Zod config (zod.ts) + form schemas (*.validation.ts)
  env.ts              API URL (EXPO_PUBLIC_API_URL, Metro host in dev)
@types/               Ambient declarations, module augmentation
```

### Layering

Dependencies point **downward only**. A lower layer must never import from a
higher one.

```
app/  →  components/  →  hooks/  →  services/  →  utils/ · types/
                     ↘  store/  ↗
```

`import/no-cycle` is an ESLint **error**, so a violation fails the lint. The
common way to create one is a low-level module importing a type from a
component. If a store needs a type used by a component, the type belongs in
the store and the component imports it — not the other way around.

### Data flow

```
Screen → hooks/api/useThing → services/api/thing → services/http (axios)
```

- `services/api/*` are plain async functions. No React, no hooks.
- `hooks/api/*` wrap them in `useQuery` / `useMutation`.
- Screens only ever touch `hooks/api/*`, never `services/` directly.

Mutations are preferred over queries for one-shot fetches the app triggers
deliberately. Only use `useQuery` when the data genuinely benefits from cache
and refetch.

### Components

Three buckets. Which one a component belongs to follows from a single rule:

> **A component lives at the lowest common ancestor of its consumers.**

| Consumers                           | Lives in                              |
| ----------------------------------- | ------------------------------------- |
| One parent component                | Nested inside that parent's folder    |
| Two siblings inside the same screen | Hoisted to their shared parent folder |
| More than one screen                | `components/ui/`                      |

`ui/` is not a special category — it is the root of that tree, the common
ancestor of everything. When a component in `screens/` gains a consumer in
another screen, it moves to `ui/`. Without that move, `screens/` fills up with
near-duplicates of the same card written three times.

`layout/` is the exception to the rule: it holds app chrome — the shell around
screens rather than content inside them (`TabBar`, `DefaultContainer`,
`ErrorBoundary`).

#### Why `screens/` exists

Expo Router discovers routes with a recursive `require.context` over the app
root that matches **every** `.ts`/`.tsx` file, ignoring only `+html`,
`+native-intent`, `+api` and `+middleware`. There is no private-folder escape
hatch.

So `app/(main)/home/Chart.tsx` becomes the route `/home/Chart`. Nothing that is
not a route may live inside `app/` — which is exactly why single-screen
components need a mirror folder outside it.

`screens/` mirrors `app/` **literally**: route `app/(main)/home` maps to
`components/screens/main/home`. Same names, no translation step.

#### Barrels

`ui/` and `layout/` each export through an `index.ts`, so screens import from
`@/components/ui` and `@/components/layout`.

`screens/` has **no barrel**. Its components are single-use; a barrel there
would only couple screens to each other.

Between siblings, import relatively (`../ComponentX`). Crossing into another
bucket, use `@/components/ui/ComponentX`. The lint rule that blocks `../../../`
doubles as a depth alarm: needing three levels up usually means the component
should already have been hoisted.

### Where to add things

| Adding                                     | Goes in                                                       |
| ------------------------------------------ | ------------------------------------------------------------- |
| A screen                                   | `src/app/(auth)/` or `src/app/(main)/`, as `name/index.tsx`   |
| A component used by several screens        | `src/components/ui/Name/index.tsx` + export in `index.ts`     |
| App chrome (tab bar, screen shell)         | `src/components/layout/Name/index.tsx` + export in `index.ts` |
| A component used by one screen only        | `src/components/screens/<mirror of the route>/Name/index.tsx` |
| A sub-component used by one component only | Nested: `Parent/Child/index.tsx`                              |
| An endpoint                                | Function in `services/api/`, hook in `hooks/api/`             |
| A reusable hook                            | `hooks/common/`, exported through `hooks/common/index.ts`     |
| Global client state                        | `store/` (Zustand)                                            |
| A pure helper                              | `utils/`                                                      |
| A form schema                              | `validation/name.validation.ts`                               |
| A domain type                              | `types/`                                                      |

### The API contract

The backend is [boilerplate-api](https://github.com/eroque55/boilerplate-api).
The API URL includes the version (`http://<host>:3333/v1`), so services use
paths relative to it (`auth/login`, `users/me`).

| Call                   | Service                   | Returns        |
| ---------------------- | ------------------------- | -------------- |
| `POST auth/register`   | `authService.register`    | `TAuthSession` |
| `POST auth/login`      | `authService.login`       | `TAuthSession` |
| `POST auth/refresh`    | `services/http.ts` (only) | `TTokenPair`   |
| `POST auth/logout`     | `authService.logout`      | `204`          |
| `POST auth/logout-all` | `authService.logoutAll`   | `204`          |
| `GET users/me`         | `usersService.fetchMe`    | `TUser`        |

Lists come as `TPaginated<T>` (`{ data, meta: { page, pageSize, pageCount, total } }`),
single objects with no envelope, errors as `TProblemDetails`. When the API
changes a schema, update `types/` to match its OpenAPI document at `/docs`.

### Query keys

All keys live in `src/constants/queryKeys.ts` and are type-checked through
module augmentation in `@types/tanStack-query.d.ts`. Never inline a query key
string.

Mutations can declare `meta.invalidateQueries` — the `MutationCache` in
`services/queryClient.ts` invalidates it automatically on success.

### Providers

`ExpoRoot` already wraps the tree in `SafeAreaProvider`. Inside it,
`app/_layout.tsx` mounts, outside in:

```
GestureHandlerRootView → QueryClientProvider → KeyboardProvider
  → AuthProvider → ProtectedStack
```

The `QueryClient` is a module singleton from `services/queryClient.ts`. Never
construct one inside a component — it would reset the cache on every render.

## Conventions

### Hard rules

Breaking any of these either fails the lint or breaks the app.

#### Imports the linter blocks

| Never import                                         | Import instead                                      |
| ---------------------------------------------------- | --------------------------------------------------- |
| `Pressable` / `TouchableOpacity` from `react-native` | `@/components/ui`                                   |
| `Image` from `react-native` or `expo-image`          | `@/components/ui`                                   |
| `z` from `zod`                                       | `@/validation/zod` (configured with pt-BR messages) |
| Relative paths 3+ levels deep (`../../../`)          | The `@/` alias                                      |

#### `src/app/index.tsx` stays a dispatcher

It is the anchor route (`unstable_settings.anchor`). When a `Stack.Protected`
guard is false, Expo Router redirects there. Put a real screen in it and the
app gets stuck on that screen after logout. It renders `null` while loading
and a `<Redirect>` otherwise — nothing else.

#### Colors come from `theme/colors.ts`

It is the single source of truth; `tailwind.config.mts` feeds it to Tailwind via
`@config`. Never hardcode a hex — `react-native/no-color-literals` is an error.
Use a Tailwind class or `colors.*`, and they will be the same value.

#### Every visible `Text` needs both themes

React Native `Text` has no default color, so a class without a `dark:` variant
is wrong in one theme. Always pair them: `text-neutral-600 dark:text-neutral-300`.

#### Theming

The theme is class-based. A surface or text gets both variants in `className`:

```tsx
// Right
<Text className="text-neutral-900 dark:text-neutral-100">Saldo</Text>

// Wrong: the linter blocks it, and it skips the stylesheet
<Text style={{ color: isDark ? colors.neutral[100] : colors.neutral[900] }}>
  Saldo
</Text>
```

`useTheme().isDark` is only for props that take no `className`: an icon's
`color`, `placeholderTextColor`, a Reanimated shared value.

For a translucent color, add the shade to `theme/colors.ts` (for example
`alert.errorSoft`) and use its class. Never append alpha to a hex string.

### Language

Code, comments, commits, test names and file names in **English**. Portuguese
**only** for strings the user reads — UI copy, validation messages, error text.

### Style

- Components: arrow functions. `react/function-component-definition` enforces it.
- Types: `type`, not `interface`. `consistent-type-definitions` enforces it.
- Components live in `Name/index.tsx`. Sub-components nest in their parent's folder.
- Props of type "turn a default behavior off" are named `withoutX` (`withoutFeedback`,
  `withoutDelay`). Follow that when adding one.
- Imports are auto-grouped and alphabetized by `import/order`. Run `yarn lint:fix`
  rather than sorting by hand.
- Don't write explanatory comments. The code and the type names carry the intent.
  Comment only what cannot be inferred: a lint rule disabled and why, or a
  non-obvious platform constraint.

### Promises

`@typescript-eslint/no-floating-promises` is an error. A fire-and-forget promise
must be marked with `void`:

```ts
void SplashScreen.hideAsync();
```

Async handlers on JSX props (`onPress={async () => …}`) are allowed —
`no-misused-promises` runs with `checksVoidReturn: { attributes: false }`.

### Intentionally unused arguments

Prefix with `_` — `no-unused-vars` runs with `argsIgnorePattern: '^_'`. Use it
when a signature requires a parameter the implementation does not consume yet
(as in the API stubs in `services/api/`). Do not delete the parameter.

### Native changes need a rebuild

Adding a config plugin to `app.json`, or any dependency with native code,
requires `npx expo prebuild --clean` and a fresh `yarn android` / `yarn ios`.
It cannot be tested over OTA or in Expo Go.

## State of the repo

`typecheck`, `lint`, `test` and `doctor` are green. Keep them that way.

`yarn lint` exits 0 with **exactly 5** known warnings, listed in
`.agents/rules/gotchas.md`, and `--max-warnings 5` fails the run on a sixth.
Do not raise that number: fix the code that introduced the warning.
