# SmartPantry Project Rules

## Scope and Stack

SmartPantry is an offline-first Expo/React Native application, not a web-first
Supabase CRUD client. Read package.json before changing APIs: the current stack is
Expo SDK 57, React Native 0.86, React 19, TypeScript, Expo Router, expo-sqlite,
Supabase JS, i18next/react-i18next and Expo native modules. npm/package-lock.json
is the checked-in dependency workflow; no Bun workflow is configured.

SPEC.md defines acceptance scenarios; DESIGN.md records the actual data model and
architecture. If docs and code disagree, identify the code path and record the
mismatch before expanding scope. Documentation-only requests must not change app
behavior, tests, configuration or database schemas to make a statement become true.

## AI-assisted change workflow

SPEC.md is the source of truth for expected behavior; DESIGN.md is the source of
truth for implementation architecture. If code, SPEC and DESIGN disagree, report
the mismatch rather than silently choosing one or changing product scope.

1. Read the relevant acceptance criteria in SPEC.md.
2. Read DESIGN.md before architecture, schema, auth or sync changes.
3. Inspect the existing implementation before proposing changes.
4. Do not invent behavior unsupported by code or approved requirements.
5. Make the smallest scoped change required.
6. Add or update tests where appropriate.
7. Run the relevant validation commands listed below.
8. Review the diff for unrelated changes, secrets and generated files.
9. Report blocked live/backend/device checks explicitly.
10. Do not commit, push or deploy unless explicitly authorized.

Record substantial AI-assisted tasks, outputs, decisions and validation in
`docs/AI_LOG.md`. Distinguish suggestions from accepted implementation and repository
evidence from human decisions. Do not create noisy log entries for trivial formatting
or typo fixes, or invent dates/models that were not recorded.

## Architecture and Navigation

- Routes live only in `src/app/`. Non-route helpers belong in components/hooks/
  services/db/data/api/sync/utils/types, not extra files under the route directory.
- Preserve the five tabs Home, Inventory, Scan, Recipes, More. Profile, Shopping
  List, Statistics, product/recipe details and settings are stack routes.
- Root providers are Appearance -> SystemUI -> Auth -> Sync. Use useAuth,
  useAppTheme/useThemedStyles, useSystemUI and useSync rather than per-screen
  Supabase session polling or independent theme/sync stores.
- `useFocusedData` already serializes focus/foreground/local-change/midnight reads.
  Remote lists can opt out of unrelated local-change/midnight refresh. Do not add
  an additional effect that fires the same fetch on every render/focus event.
- Existing reusable surfaces include ProductForm/Card, RecipeCard, ShoppingItemForm/
  Row, AuthForm, PasswordForm, UserAvatar, SyncSection and FeedbackHost.

## SQLite, Ownership and Migrations

- SQLite `smartpantry.db` remains the runtime database. Use `src/db/` repositories;
  do not replace local product/shopping/history operations with direct remote CRUD.
- Inspect BOTH `src/db/database.ts` and `src/db/sync-migration.ts`. Bootstrap integer
  tables become text-ID tables with composite `(user_id,id)` primary keys. Do not
  document or modify only the obsolete bootstrap declarations.
- Existing IDs must remain unchanged, including decimal-text legacy IDs. New IDs
  use newLocalId in `src/db/owned-data.ts` (SQLite-generated random hexadecimal text).
  Do not convert string route IDs back into numeric-only identifiers.
- Run business queries through withOwnedData, bind the captured owner, and hide
  deleted_at rows from normal reads. Capture/assert the account across compound
  asynchronous operations; a switch must not retarget a queued operation to B.
- Preserve data with migrations, not database deletion/recreation. The existing
  sync table-copy migration is transactional and has preservation/rollback tests.
  Add a checked migration plus legacy-fixture tests for any authorized schema change.
- Empty user_id is legacy state, not guest access. First-account adoption is
  recorded once by legacy_data_claimed_by_user_id. Never reopen it for the next
  account, including when retiring a deleted account's identifier.
- Normal deletes/clear operations write tombstones and advance updated_at/revision;
  they do not hard-delete syncable records. Preserve local-only notification_id,
  reminder_dirty, shopping source and local_revision during cloud pulls.
- Consume/waste must atomically insert a full history snapshot AND tombstone the
  active product. History action_date is event time; created_at retains original
  product creation time. Ordinary product deletion must not invent a wasted event.
- Device preferences are the singleton notification_settings row, including
  language/theme/contrast/accent/immersive/reminder options. They are not cloud
  settings or account-owned product data. Do not add a competing persistence system.

## Offline-First and Sync

- Core product/shopping/history CRUD must succeed from local storage with a
  restored, locally prepared account, even when Supabase/API requests fail. Do not await
  network success before committing a local mutation.
- Reuse `src/sync/`: merge.ts, sync-mappers.ts, local-store.ts, cloud-store.ts,
  entity-sync.ts, sync-service.ts and sync-context.tsx. Do not create another sync
  coordinator in a screen or subscribe to Realtime without a separately scoped task.
- Preserve exact cloud mappings: shopping completed <-> is_purchased, history
  product_name <-> name and action_date <-> processed_at. Do not upload device
  notification IDs, revision counters, dirty flags or shopping source.
- Version comparison preserves PostgreSQL microseconds. Newer updated_at wins the
  entire row; equal versions do nothing. Keep conditional remote updates and local
  revision-aware acknowledgements so concurrent edits are not silently erased.
- Cloud set_updated_at triggers assign server versions; acknowledge returned values
  rather than forcing client versions or changing triggers to avoid repeated pushes.
- Tombstones remain indefinitely in this version. Never add automatic physical
  deletion that can resurrect an offline copy without an explicit retention design.
- Triggers are session/account activation, foreground, manual Sync now and debounced
  local mutations. There is no reconnect listener/OS background sync guarantee.
  Preserve bounded retries, owner-generation cancellation and nonblocking error state.
- Sync tests use mock cloud transport plus real Node SQLite; they do not certify
  deployed RLS or schema. Do not invent missing remote columns. Consult DESIGN.md,
  docs/cloud-sync.md and the requested cloud DDL before changing mapper contracts.

## Auth, Profile and Deletion

- Use `src/lib/supabase.ts`, `src/services/auth.ts` and AuthProvider. Native client
  session persistence uses AsyncStorage, auto-refresh and PKCE. Preserve loading/
  recovery/callback/local-readiness guards; never fabricate session objects from an
  email, pending marker or decoded unvalidated JWT.
- Expo public configuration must use static direct dot notation:
  process.env.EXPO_PUBLIC_SUPABASE_URL and
  process.env.EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY. Initialization intentionally
  accepts the publishable key format, not a client service-role key.
- Reuse `smartpantry://auth/callback` for native Google, signup/resend, recovery and
  email change. Keep web's explicit browser callback. Do not duplicate callback
  parsing or bypass PKCE exchange. Sessionless email confirmation permits manual
  sign-in; PASSWORD_RECOVERY must reach Reset Password before normal tabs.
- Preserve full_name metadata and the email-identity helper when gating credential
  changes; Google-only accounts must not get misleading email/password forms.
  Do not claim confirmation/reauthentication dashboard settings were inspected unless
  they actually were. Signup verification uses links, not a six-digit OTP screen.
- Profile metadata is Auth user_metadata, not a mirrored public.profiles record.
  Custom avatars use the private avatars bucket at `<userId>/avatar` with MIME-aware
  ArrayBuffer upload/upsert. Persist avatar_path/version, never a signed URL.
  Keep the shared custom -> Google avatar_url -> picture -> initials fallback.
- Normal logout keeps caches/preferences. Per-user cleanup is permitted only after
  the deletion service validates successful server confirmation; never clear all
  accounts' SQLite data during logout/account switching.
- Delete Account must use the authenticated delete-account Edge Function. Only
  server code may call Auth admin deletion with server-side service-role credentials.
  Keep JWT validation inside the handler even though gateway verify_jwt is false.
  Require ACCOUNT_DELETE_CASCADE_VERIFIED and the existing cascade preflight; never
  trust a body-supplied user_id. Keep acknowledgment + exact DELETE confirmation,
  sync drain, mutation lock, owned Storage cleanup and resumable local receipts.

## External APIs and Domain Rules

- Open Food Facts requests/mappers stay in `src/api/open-food-facts.ts`; UI receives
  ScannedProduct/ProductSearchResult, not raw OFF fields. Keep abort/timeouts,
  400 ms debounce, minimum three-character name search, caching and request spacing.
- Barcode fallback selection must preserve the ORIGINAL scanned barcode even when
  a name-search candidate has another SKU/code. Keep duplicate review, not a unique
  barcode constraint. API data never supplies expiry for the user's package.
- CameraView is preview-bounded, focus/foreground gated and detection-locked;
  decorative layers use pointerEvents none. Do not restore an absolute camera
  surface that intercepts tab/manual/torch controls. Web retains manual entry.
- TheMealDB belongs in `src/api/recipes.ts`, with internal Recipe/RecipeListItem
  mapping. No automatic mock fallback on errors and no lookup per category card.
  Preserve bounded pantry discovery (4 terms, 5 candidates each, 12 details,
  concurrency 3), deduplication and successful session caches.
- Reuse ingredient-matching.ts for availability and recipe-shopping.ts for transfer.
  Matching excludes expired/zero-quantity stock; it is conservative English-name
  matching, not translated pantry names, measure conversion or nutrition analysis.
- Expiry status is computed by product-status.ts: before today expired; today
  through +3 days soon; later fresh. Do not persist status or link its threshold
  to the user's separate reminder timing setting.
- Statistics use lifecycle entry counts/action_date, not quantities or created_at.
  Preserve calendar-day windows, zero-safe waste rate and current-inventory metric.
- API failures need explicit localized loading/error/empty states and manual/retry
  paths where implemented. Do not assume the third-party catalog or network exists.

## Notifications and Product Mutations

- Route product UI writes through `src/services/product-lifecycle.ts` to retain
  notification scheduling/cancellation and owner checks. Raw repositories alone
  do not execute all device effects.
- Reminders are local expo-notifications requests at 09:00 device-local time,
  0-3 days before expiry. Past/invalid times are skipped. A scheduling failure
  must not roll back a successfully added/edited product.
- Preserve serialized rescheduling, current-owner checks, dirty restoration and
  cancellation on deletion/lifecycle/account changes. Notification IDs are per-device.
  Do not add server push infrastructure or promise exact OS delivery time.

## Localization and UI

- Every new visible label/error/confirmation/accessibility string goes through the
  existing flat-key i18n resources in all five locales: en, sk, ru, uk, hu.
  Ukrainian's code is uk, not UA/ua. Preserve English fallback and immediate/persisted
  selection. Do not translate user-entered names, brand/API text or technical units.
- Consume existing theme tokens via useAppTheme/useThemedStyles; do not introduce a
  second palette/provider. Preserve Light/Dark/System, High Contrast, five accents,
  and status colors independent of accent. Orange is the default.
- Preserve root/native-stack themed backgrounds, keyboard-aware forms and existing
  accessibility roles/labels. System UI is Android-only for optional immersive
  hiding; do not change iOS behavior as a side effect. Tabs consume bottom inset
  once and screens use measured tab height; do not add another fixed inset.
- Reuse Ionicons, UserAvatar, feedback/confirmation components and established
  error-key mappings. Normal success feedback must not imply remote sync succeeded.

## Expo, Native Configuration and Commands

Before changing an Expo/RN API, read the installed Expo major in package.json and
the matching docs at https://docs.expo.dev/versions/v57.0.0/ (adjust to the actual
installed major if upgraded). Use https://docs.expo.dev/llms.txt to find the specific
page. Prefer installed typings/native implementation over remembered removed APIs.
Install native Expo modules with `npx expo install <package>`; do not blindly upgrade
major dependencies or run install --fix as an unrelated cleanup.

`android/` and `ios/` are generated/ignored. Put native changes in app.json/config
plugins, not hand-edited generated files. Package must stay
`com.nerorebel.smartpantry`, scheme `smartpantry`, unless explicitly requested.
Native dependency/config changes require a development/native rebuild, not only
Metro refresh. Expo Go does not verify the full implemented native experience.

The primary release workflow is local Gradle through these checked-in npm scripts;
there is no configured EAS release workflow to migrate implicitly:

```sh
npm ci
npm start -- --dev-client
npm run android
npm run ios
npm run web
npm run typecheck
npm run lint
npm test
npm run check:dependencies
npm run check:security
npm run android:prepare
npm run android:release
git diff --check
```

Do not run `npm run reset-project`: it is a starter reset script, not a migration.
The release plugin supports explicit environment-only upload signing; without
user-supplied signing configuration the release artifacts are unsigned. Never
generate/replace signing keys, deploy Edge Functions or publish without authorization.

## Verification, Security and Before Committing

- Run typecheck and lint before declaring a task done. Run affected tests and the
  full `npm test` for cross-cutting changes. Tests use node:test, TypeScript and real
  node:sqlite (Node 24 recommended); no live service-role secret is needed.
- Relevant suites: auth/account-management/avatars; products/shopping-list/
  product-history; local-sync-migration/sync-merge/sync-service; scanned-products/
  recipes/ingredient-matching/recipe-shopping; notifications/system-ui/polish.
- For docs changes, verify named source paths, scripts, locale codes, schema fields
  and SPEC/DESIGN consistency; run git diff --check. No dedicated Markdown validator
  is configured. Do not label blocked live/device checks as passing automated tests.
- Current release is 1.0.1/code 2. Keep app.json, package.json, lockfile root
  versions and the release assertion aligned for an authorized version change.
  Do not bump versions or weaken assertions as an unrelated/docs-only fix.
- Never log passwords, tokens, sessions, secret keys or full secret-bearing callbacks.
  Functions error contexts can include authorization: do not dump them. Keep .env,
  keystores and admin/SMTP secrets out of Git; .env.example contains names/empty values.
  `npm run check:security` scans tracked text/history; review before sharing outputs.
- Review screenshot/privacy content before publishing; do not assume docs assets
  are sanitized. Keep original UI captures unchanged unless editing is authorized.
- Before any requested commit: inspect git diff/status; preserve unrelated user edits;
  confirm tests/lint/typecheck results, migration/mapper consistency, localized
  strings, theme/offline/account-isolation behavior and absence of secrets. Use
  native/device checks when changes affect camera, notifications, bars or auth links.
  Do not commit, push, publish or deploy automatically.
