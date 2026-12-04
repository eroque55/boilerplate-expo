---
trigger: model_decision
description: 'Decisions already made in this Expo app: the anchor route, styling wrappers, haptics, storage, token refresh, session storage, the API URL, error messages, the known lint warnings, dependencies and the NativeWind shim. Read before touching navigation, auth, storage, haptics, styling or dependencies.'
---

# Gotchas

Traps in this project that cost real debugging time. Each one is a decision
already made — do not undo it without reading why.

## The anchor route

`app/index.tsx` must stay a dispatcher.

In `app/_layout.tsx`, `export const unstable_settings = { anchor: 'index' }`
marks `app/index.tsx` as the navigator's anchor route. When a `Stack.Protected`
guard is false, Expo Router redirects there by default. If the index is a real
screen (an intro, a splash, a landing), logout lands there and stays there,
because nothing moves it on.

Keeping it a dispatcher that renders `null` while loading and `<Redirect>`
otherwise makes cold-boot deep links (while `AuthContext` is still loading) and
auth transitions deterministic:

```
logout → (main) guard false → anchor (index) → redirect /login
login  → (auth) guard false → anchor (index) → redirect /home
```

An animated intro is **not** a route. Render it as an absolutely-positioned
overlay sibling of `<ProtectedStack />` in `_layout.tsx`, so it never enters
history and no guard can bounce to it.

## No default-className wrapper components

Tempting idea: a `<Text>` wrapper with a default `className` so nobody forgets
the color. It does not work reliably here.

`react-native-css` implements real CSS specificity, so under equal specificity
the winner is whichever class Tailwind emits **later in the stylesheet** — not
the one written last in `className`. Tailwind emits `.text-neutral-100` before
`.text-neutral-600`, so a wrapper defaulting to `neutral-600` silently beats a
caller passing `neutral-100`.

Making it predictable needs `tailwind-merge`, which is not installed. Write the
classes explicitly instead.

## Haptics on Android

Use `triggerHaptic()` from `@/utils/haptics`, never `Haptics.impactAsync`
directly.

On Android, `impactAsync` builds raw `Vibrator` waveforms at 12–27% amplitude
for 40–60ms — close to imperceptible, which reads as "haptics are broken".
The util routes Android through `performAndroidHapticsAsync`, which uses the
system haptic constants, respects the manufacturer's calibration, and needs no
`VIBRATE` permission.

Haptics require a **physical device**. Emulators have no vibration hardware.

## Storage degrades instead of crashing

`utils/storage.ts` runs at **import time**, before React mounts, so a throw
there kills the app on the splash with no `ErrorBoundary` to catch it. The
`try/catch` returning `undefined` is deliberate: MMKV then opens unencrypted
rather than the app dying.

`recoveryStrategy: 'discard-on-error'` is also deliberate — after a device
restore the Keystore key is gone but the encrypted file is back, and without it
the app cannot recover.

Changing `id` or `encryptionKey` orphans every existing user's data.

## The five known lint warnings

`yarn lint` exits 0 with exactly five warnings. They are understood, not
pending work:

| Where                           | Rule                              | Why it stays                                                                                                                                    |
| ------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Checkbox`, `Switch`, `Shimmer` | `react-hooks/immutability`        | `sharedValue.value = withTiming(…)` is the Reanimated idiom; the compiler rule does not model shared values                                     |
| `Input`                         | `react-hooks/refs`                | `ref={field.ref}` from react-hook-form                                                                                                          |
| `useUpdate`                     | `react-hooks/set-state-in-effect` | `checkForUpdates` is async — setState happens after an `await`, so there is no cascading render. The rule cannot see through the async boundary |

`yarn lint` runs with `--max-warnings 5`, so a sixth warning fails it. Fix
the code that introduced it; do not raise the number, and do not silence any
of these with `eslint-disable` to make a diff look clean.

## Token refresh is deduplicated

`services/http.ts` shares one module-level in-flight refresh promise.
Concurrent 401s await the same promise instead of each firing a refresh — the
API rotates refresh tokens and treats a reused one as theft, so parallel
refreshes revoke the whole session and log the user out.

The interceptors live in `http.ts`, registered once at import, not in a React
effect. When the refresh fails, `http.ts` clears the session and calls the
listener `AuthContext` registered with `onSessionExpired`, which drops the user
so the `Stack.Protected` guards send the app to login.

`PUBLIC_URLS` lists the auth routes that must never carry the `Authorization`
header nor trigger a refresh on 401. A 401 from `/auth/refresh` retried through
the refresh would wait on its own promise forever.

## "Manter-me conectado" and token storage

`session.start(tokens, persist)` always keeps the tokens in memory and writes
them to the encrypted MMKV only when the user asked to stay logged in. On
rotation, `session.rotate` persists the new pair only if the old one was
persisted. Never call `storage.clearAll()` to log out — it also wipes data that
has nothing to do with the session; use `session.clear()`.

At boot, `AuthContext` restores a stored session with `GET /users/me`; an
expired access token is refreshed by the interceptor on the way. A failure for
any other reason (offline) leaves the tokens alone, so the next launch can
still restore the session.

## The API URL in development

`src/env.ts` reads `EXPO_PUBLIC_API_URL`. In development, when it is unset, it
falls back to port 3333 on the host in `Constants.expoConfig.hostUri` — the
computer running Metro. `localhost` would point to the phone or emulator
itself. Outside development the variable is required and the app fails at
boot without it, because `EXPO_PUBLIC_*` values are inlined at build time.

`process.env.EXPO_PUBLIC_API_URL` must be read with that exact member
expression. Destructuring `process.env` or reading it dynamically defeats the
inlining and yields `undefined` in a build.

## API error messages

`handleError` reads `error.response.data`, not `error.message`. Axios's
`message` is `"Request failed with status code 400"` — showing it to the user
hides what the API actually said. The API answers every error with RFC 9457
Problem Details, and `detail` is the pt-BR message meant for the user; a plain
string body is also accepted.

A 422 also carries `errors: [{ pointer: '#/email', detail }]`.
`getFieldErrors(error)` turns it into `{ email: '…' }` for `setError`.

Pass `meta: { suppressErrorModal: true }` on a mutation whose failure the user
should not see as a modal (`useLogout`, the boot-time `useFetchMe`).

## Never run a scaffolding command to diagnose

`expo lint` **generates** an `eslint.config.js` when it does not find one, and
adds `eslint` and `eslint-config-expo` to `package.json`. Running it to find out
why linting is broken therefore makes things worse: the 10-line stub it writes
shadows the real 275-line config, and the `package.json` / `yarn.lock` edits
block `git stash apply` and `git checkout`.

If the tooling looks broken — missing modules, a tool resolving to the wrong
version, `node_modules` out of sync with `package.json` — run `yarn install`
first and re-check. Only then run anything that can write files.

This matters here because the working tree is restored from a stash on every
machine switch, while `node_modules` is not.

## expo-doctor after dependency changes

`yarn doctor` validates that every package matches the SDK. Run it after any
install, remove or version change — it catches misalignment that `yarn install`
happily accepts.

SDK packages use `~` (patch only), never `^`.

## NativeWind 5 + React Native 0.88 Metro shim

`withNativewind` (`react-native-css@3.0.x`) enables `globalClassNamePolyfill`,
which redirects every native `import ... from 'react-native'` to
`react-native-css/components`. That module hardcodes a React Native 0.81 export
list and omits exports added in React Native 0.88 — notably
`NativeComponentRegistry`, which Expo Router 58's `ActivityContents` calls at
import time (`NativeComponentRegistry.get(...)`), crashing on boot with
`TypeError: Cannot read property 'get' of undefined`.

`metro.config.js` routes redirected `'react-native'` imports through
`metro.rn-css-shim.js`, merging property descriptors from both `react-native`
and `react-native-css/components` without invoking lazy getters. Remove the shim
once `react-native-css` re-exports React Native 0.88's full public surface.
