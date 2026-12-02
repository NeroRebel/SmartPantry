# SmartPantry Implementation Design

## 1. Evidence and Runtime Stack

This document describes checked-in code. [SPEC.md](SPEC.md) contains testable
acceptance scenarios; [AGENTS.md](AGENTS.md) contains contributor constraints.
Paths below are relative to the repository root.

`package.json` declares Expo ~57.0.29, React Native 0.86.3, React 19.2.3,
TypeScript ~6.0.3, Expo Router ~57.0.27, Supabase JS ^2.117.3, i18next and
react-i18next. Native integrations are expo-sqlite, expo-camera, expo-notifications,
expo-image-picker, expo-file-system, expo-status-bar and expo-navigation-bar.
AsyncStorage persists auth state/markers; SQLite persists business data/preferences.
Android is the primary target. Web has manual scanning and no local notification
implementation; iOS code paths are not evidence of a shipped iOS production build.

Cloud schema evidence is the mapper contract and the user-supplied DDL recorded in
[cloud-sync.md](docs/cloud-sync.md). The repository does not contain a complete
CREATE TABLE migration for the four public tables, nor prove current deployed RLS,
triggers, email/provider settings or function deployment. Those are deployment
prerequisites, not facts established by a client unit test.

## 2. Components, Navigation and State

The provider tree in [root layout](src/app/_layout.tsx) is:

```text
AppearanceProvider -> SystemUIProvider -> AuthProvider -> SyncProvider
  -> RootNavigator (navigation theme, loading/error boundary, protected Stack)
    -> (auth) or (tabs), detail/settings routes, auth/callback
    -> FeedbackHost
```

| Location | Runtime responsibility |
| --- | --- |
| `src/app/(tabs)/` | Home, Inventory, Scan, Recipes, More; the only five bottom tabs |
| `src/app/(auth)/` | sign-in, sign-up, check-email, forgot-password, reset-password, auth stack guard |
| `src/app/auth/callback.tsx` | shared OAuth/confirmation/recovery/email-change callback route |
| `src/app/product/` | add, scanned review, name search, `[id]` detail, `[id]/edit |
| `src/app/recipe/[id].tsx` | full recipe and current pantry availability |
| `src/app/profile.tsx`, `shopping-list.tsx`, `statistics.tsx` | non-tab account/list/activity screens |
| `src/app/settings/` | language, appearance, data management, password/email changes, account deletion |
| `src/components/` | ProductForm/Card, RecipeCard, ShoppingItemForm/Row, AuthForm, PasswordForm, UserAvatar, SyncSection, FeedbackHost |
| `src/db/` | schema/migrations, owner-scoped repositories, device settings, account cleanup |
| `src/services/` | auth/avatar/account operations, lifecycle/reminders, feedback and destructive data coordination |
| `src/sync/` | coordinator, cloud/local transports, merge and field mapping |
| `src/api/` | Open Food Facts and TheMealDB response validation/requests/mappers |
| `src/data/` | static presets, bounded pantry recipe discovery, missing-ingredient transfer, ephemeral scanner selection handoff |
| `src/utils/`, `src/types/` | pure validation/status/matching/statistics and UI/domain contracts |
| `src/i18n/`, `src/theme/` | translation resources/formatters, semantic appearance and system bars |

Root navigation waits for auth restoration and, for an authenticated account,
local cache preparation. Protected screens require a real session and exclude
pending recovery/recovery-complete/callback processing. The auth group handles
recovery routing; callback remains reachable outside the protected app group.

`AuthProvider` owns session/user/profile updates. `SyncProvider` owns sync status
and calls `useLocalAccount` before activating cloud work. `AppearanceProvider`
owns persisted appearance/language and resolves OS theme. `SystemUIProvider`
coordinates system-bar visibility with that appearance and keyboard state.
There is no Redux/Zustand store.

`useFocusedData` reads on focus, foreground and (by default) local midnight. It
subscribes to local/account/remote changes, debounces notifications by 80 ms and
serializes/coalesces loads. Blurred request results do not update screen state.
Remote lists can disable unrelated local-change and midnight reloads. Data is
queried again after CRUD/remote application rather than mirrored into a second
business-data store. Feedback is an account-scoped in-memory subscription, normally
dismissed after eight seconds; confirmations use the existing native/web helpers
or Profile's modal. No success toast is evidence of a completed cloud sync.

## 3. Final Local Schema and UI Models

`src/db/database.ts` opens **smartpantry.db**, enables WAL and creates the legacy
bootstrap tables if absent. `migrateSyncMetadata` in `src/db/sync-migration.ts`
then performs the transactional `sync_schema_v1` table-copy migration. Therefore
the bootstrap INTEGER AUTOINCREMENT declarations are not the final runtime schema.
Existing integer IDs/product references survive as their decimal text; new IDs
are SQLite `lower(hex(randomblob(16)))` (32 hexadecimal characters).

### Shared Fields on All Three Syncable Tables

| Column | SQLite declaration / meaning |
| --- | --- |
| `id` | TEXT NOT NULL; stable ID, not regenerated during sync |
| `user_id` | TEXT NOT NULL DEFAULT ''; authenticated owner; empty string marks unclaimed legacy data |
| `updated_at` | TEXT NOT NULL; sync version, ISO timestamp |
| `deleted_at` | nullable TEXT; retained tombstone timestamp |
| `local_revision` | INTEGER NOT NULL DEFAULT 0; local concurrency/acknowledgement counter |

Each table has PRIMARY KEY **(user_id, id)**. Remaining columns follow; every
column in these tables is covered by these shared fields plus its entity table.

### products

| Column | Type / constraint |
| --- | --- |
| `name` | TEXT NOT NULL, trimmed length greater than zero |
| `brand`, `barcode` | nullable TEXT |
| `category` | TEXT NOT NULL, trimmed length greater than zero |
| `quantity` | nullable REAL, value >= 0 when present |
| `unit` | nullable TEXT |
| `expiration_date` | TEXT NOT NULL; repository/form validate real calendar `YYYY-MM-DD` |
| `storage_location`, `image_url`, `notes` | nullable TEXT |
| `notification_id` | nullable TEXT, device-local OS notification identifier |
| `created_at` | TEXT NOT NULL; original creation timestamp |
| `reminder_dirty` | INTEGER NOT NULL DEFAULT 1; device-local reminder reconciliation flag |

Index: `products_expiration_date(user_id, deleted_at, expiration_date)`.
Barcode is not unique. Product status is not a column.

### shopping_list

| Column | Type / constraint |
| --- | --- |
| `name` | TEXT NOT NULL, trimmed length greater than zero |
| `quantity` | nullable REAL, value >= 0 when present |
| `unit`, `category` | nullable TEXT |
| `completed` | INTEGER NOT NULL DEFAULT 0, CHECK IN (0,1) |
| `source` | TEXT NOT NULL DEFAULT 'manual', CHECK IN ('manual','recipe') |
| `created_at` | TEXT NOT NULL |

Index: `shopping_list_completed_created(user_id, deleted_at, completed, created_at DESC)`.

### product_history

| Column | Type / constraint |
| --- | --- |
| `product_id` | nullable TEXT, original product ID; not a cascading local FK |
| `product_name` | TEXT NOT NULL, trimmed length greater than zero |
| `brand`, `category` | nullable TEXT |
| `quantity` | nullable REAL, value >= 0 when present |
| `unit`, `expiration_date` | nullable TEXT |
| `action` | TEXT NOT NULL, CHECK IN ('consumed','wasted') |
| `action_date` | TEXT NOT NULL, lifecycle event timestamp |
| `created_at` | nullable TEXT, original product creation time, not event time |
| `barcode`, `storage_location`, `image_url`, `notes` | nullable TEXT; snapshot additions migrated after sync_schema_v1 |

Index: `product_history_action_date(user_id, deleted_at, action_date DESC, id DESC)`.
The snapshot survives removal of the active product; statistics count snapshots,
not remaining product rows or a quantity-weighted consumption amount.

### notification_settings and local_metadata

Despite its historical name, `notification_settings` is the single device-wide
app-settings row, not a notification queue. Its complete schema is:

```sql
id INTEGER PRIMARY KEY CHECK(id = 1)
notifications_enabled INTEGER NOT NULL DEFAULT 1 CHECK(notifications_enabled IN (0,1))
default_reminder_days INTEGER NOT NULL DEFAULT 1 CHECK(default_reminder_days BETWEEN 0 AND 3)
language TEXT
theme_mode TEXT NOT NULL DEFAULT 'dark'
high_contrast INTEGER NOT NULL DEFAULT 0
accent_color TEXT NOT NULL DEFAULT 'orange'
immersive_mode INTEGER NOT NULL DEFAULT 0 CHECK(immersive_mode IN (0,1))
```

Missing preference columns are added in place; no database reset occurs. Language
null uses detected device language, then English for unsupported codes. Appearance
normalization falls back to dark/orange and uses stored integer 1 for booleans.
These device preferences do not synchronize or disappear on normal logout.

`local_metadata(key TEXT PRIMARY KEY NOT NULL, value TEXT NOT NULL)` stores:

- `sync_schema_v1 = 1`: completed sync table migration.
- `legacy_data_claimed_by_user_id`: first adopter's ID, or `retired` after its account deletion.
- `last_sync:<userId>`: last completed all-entity sync timestamp for that account.
- `deleted_account_cleanup:<userId>`: confirmed-deletion receipt awaiting device/session cleanup.

There is no outbox, pending-changes table, SQLite profiles table, recipe table,
preset table or stored dashboard/statistics/matching table.

### TypeScript Boundaries

`src/types/product.ts` exposes Product with id, name, brand, barcode, category,
quantity, unit, expirationDate, storageLocation, imageUrl, notes, notificationId,
createdAt. ProductInput omits id/createdAt/notificationId. Repository aliases map
snake_case into camelCase; user_id/version/deletion/revision/dirty metadata stay
outside the UI Product type.

ShoppingItem exposes id/name/quantity/unit/category/completed/source/createdAt;
completed becomes boolean. ProductHistoryEntry exposes id/productId/productName/
brand/category/quantity/unit/expirationDate/action/actionDate/createdAt and optional
barcode/storageLocation/imageUrl/notes. Sync row contracts are separate from these
UI models. Dates such as expiry are calendar dates; sync/event timestamps are
instants. Legacy creation values can be date-only and are normalized only when
needed for transport, without regenerating identities.

## 4. Cloud Contract and Mapping

`src/sync/sync-mappers.ts` explicitly selects and validates the following public
Postgres columns. The three business tables use `(user_id, id)` composite keys;
user_id is UUID referencing Auth ownership and id is TEXT. Common columns are
**id, user_id, created_at, updated_at, deleted_at**; creation/update are timestamptz,
deleted_at is nullable timestamptz. The supplied DDL describes before-update
`set_updated_at` triggers assigning `now()`. The client acknowledges their returned
versions; it does not install or disable those triggers.

| Table | All remaining cloud columns | Local mapping / exceptions |
| --- | --- | --- |
| `public.products` | name, brand, barcode, category, quantity, unit, expiration_date, storage_location, image_url, notes | Same business names. Cloud category/expiry can be null; missing category maps to Other. Missing/invalid expiry on an active product rejects the sync payload; no date is invented. Tombstones may carry an empty local expiry because they are never rendered. |
| `public.shopping_list` | name, quantity, unit, category, is_purchased | completed 0/1 <-> is_purchased boolean. No cloud source field: existing local source survives a pull; a new download defaults to manual. |
| `public.product_history` | product_id, name, brand, barcode, category, quantity, unit, expiration_date, storage_location, image_url, notes, action, processed_at | product_name <-> name; action_date <-> processed_at. Missing legacy created_at uploads using action_date; event time remains distinct from the original product's creation time. |

Cloud numeric quantity is double precision in the supplied schema. Other business
values are text except `is_purchased` boolean and `processed_at` timestamptz.
All three cloud names are NOT NULL. History action is NOT NULL and constrained to
consumed/wasted; processed_at is NOT NULL DEFAULT now(). Shopping is_purchased is
NOT NULL DEFAULT false. The other business columns are nullable. Common id/user_id
are NOT NULL; created_at/updated_at are NOT NULL DEFAULT now(), while deleted_at
defaults to null. These declarations describe the supplied contract, not a live
schema inspection or additional constraints silently applied by the app.
Local notification_id, reminder_dirty, local_revision and shopping source never
upload. Pulled created_at/action_date normalize to millisecond UTC-Z for local
date-range queries; updated_at retains PostgreSQL precision for version comparison.

`public.profiles` is not read/written by the app's profile editor or sync service.
The documented deletion prerequisite is user_id UUID referencing auth.users(id)
ON DELETE CASCADE; `supabase/verify-account-cascades.sql` verifies that FK on all
four tables. The rest of the deployed profiles schema is not versioned here and
is not inferred as display_name/avatar columns. Auth user_metadata is the actual
display-name/avatar source of truth.

Required deployed RLS restricts SELECT/INSERT/UPDATE/DELETE by `auth.uid() = user_id`.
Explicit owner filters and response validation are client safeguards, not replacements
for those policies. Live schema/policy inspection is still required for deployment.

## 5. Auth, Profile and Route Lifecycle

`src/lib/supabase.ts` reads exactly `process.env.EXPO_PUBLIC_SUPABASE_URL` and
`process.env.EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. Initialization requires a URL
and `sb_publishable_` key; HTTPS is accepted, with HTTP allowed only for localhost/
127.0.0.1 development. Invalid configuration yields a null client/disabled auth UI.
Native auth uses AsyncStorage, processLock, persistSession/autoRefreshToken true,
detectSessionInUrl false and PKCE. The SDK's lock option is currently used even
though newer SDK versions may warn that it is deprecated.

`AuthProvider` subscribes once to SDK auth events, restores the session and starts/
stops native auto-refresh on foreground/background. Restoration failure exposes
Retry/Sign In; it does not guarantee offline refresh of expired credentials.
Root waits for auth and local readiness, not successful cloud synchronization.

- Sign In calls signInWithPassword; UI validates required fields/email first.
- Signup calls signUp with trimmed email, unchanged password and full_name metadata.
  Native signup/resend explicitly use `smartpantry://auth/callback`; web uses its
  computed browser callback. A null signup session opens Check Email.
- Pending verification AsyncStorage stores only email/resendAvailableAt under
  `smartpantry.auth.pending-verification`, never a password. Resend uses the signup
  resend API with a 60-second cooldown. Confirm-email policy is server-configured.
- Google calls signInWithOAuth, opens the native auth browser, then shares the same
  callback parser. Cancellation is a non-authenticated result. This browser/Supabase
  flow does not use a native Google SDK credential exchange.
- Callback parsing accepts only the configured scheme/host/path. PKCE code calls
  exchangeCodeForSession (including supplied flow ID); legacy complete token pairs
  call setSession. In-flight callbacks are deduplicated. Sessionless recognized email
  confirmation has a sign-in path; recovery without a real session is invalid.
- Forgot Password uses resetPasswordForEmail with explicit native callback.
  PASSWORD_RECOVERY and callback recovery detection retain a real SDK session but
  guard normal screens. A user-ID-only marker in `smartpantry.auth.recovery-user`
  restores recovery routing, never authentication by itself. After updateUser password
  success, the recovery success screen's Continue action clears its route guard.
- Email identity detection reads identities/providers, so linked email accounts
  can change credentials. Google-only Profile omits email/password changes.
  Secure Email Change and password reauthentication requirements are server settings;
  the forms handle mapped errors and the SDK nonce flow instead of checking old passwords.
- Normal signOut awaits SDK success, clears context/recovery state and returns to
  protected-route auth flow. It does not erase SQLite caches/preferences. A server
  sign-out error is not silently described as a completed logout.

Names resolve full_name -> name -> email prefix; avatars resolve a signed custom
image -> metadata avatar_url -> picture -> initials. Profile saves full_name with
Auth updateUser; Google metadata is not copied over from a stale screen object.

`src/services/avatar-picker.ts` uses gallery selection/crop and File.arrayBuffer
on native (browser file.arrayBuffer on web), not unreliable RN Blob/FormData upload.
JPEG/PNG/WebP are signature-checked and limited to 5 MiB. The private avatars bucket
uses the deterministic **<userId>/avatar** object (no extension); MIME type is sent
with upsert true and cacheControl 0. Auth stores avatar_path/avatar_version, not
an expiring URL. Signed URLs last 3600 seconds, refresh five minutes before expiry
and on foreground; failed resolution retries after 30 seconds. AuthProvider owns
the resolver once, so Home/More/Profile do not independently fetch getUser/sign URLs.
Removal deletes the object and clears custom metadata, retaining Google fallback.
Policies in `docs/avatar-storage.sql` enforce the owner-folder boundary, including
a restrictive boundary against broader permissive policies.

## 6. Ownership, Pending Changes and Synchronization

### Local Account Preparation

`useLocalAccount` switches local-state's active owner, retries confirmed deletion
cleanup, claims legacy rows once and reconciles reminders. Empty-owner rows are
assigned to the first prepared authenticated account in a transaction; the claim
flag is recorded even if there were no rows. Later accounts never re-adopt them.
Root blocks the app behind local readiness so account changes do not flash an old
cache. This preparation does not require network.

`withOwnedData` captures the owner before awaiting and serializes repository work.
Entity reads/writes bind owner; normal reads also require deleted_at IS NULL.
Compound operations assert the same account between steps. Account deletion adds
an account-operation gate. The empty-owner repository scope exists for migration/
tests, not an authenticated bypass exposed through the UI.

### Pending Changes and Version Rules

Local create/update/delete succeeds before cloud work. Pending changes are the
stored rows and tombstones themselves, discovered by comparing versions; there
is no separate durable queue. localTimestamp uses a monotonic UTC millisecond
value after wall clock/previous version. Version comparison normalizes instants
while preserving up to six fractional digits from PostgreSQL.

For each `(user_id,id)`: local-only -> push; remote-only -> pull; strictly newer
updated_at -> that whole row wins; equal -> no operation. deleted_at is part of
the winning row, not an independent purge signal. There is no field merge, CRDT
or conflict dialog. Clock skew and equal-version divergent contents are limitations.

### One Sync Run

1. `SyncProvider` requires an owner, real session, prepared local account and no
   recovery/callback/deletion guard. Activation restores that owner's last-success marker.
2. Coordinator processes products -> shopping_list -> product_history. Remote
   reads precede local snapshots for each entity; this is not a single database-wide snapshot.
3. Cloud transport validates the session owner, filters user_id, selects only
   mapped columns and pages 250 rows ordered by ID. Every response validates types,
   owner, IDs, timestamps and active product expiry.
4. planMerge compares complete local/remote sets including tombstones. Proposed
   pushes validate before writes. Remote winners apply through local transactions,
   rechecking version; local-only fields survive. An entity's applied pulls emit
   a remote-change notification rather than an upload-triggering local event.
5. Local winners with a fetched remote row use UPDATE constrained by owner, ID
   and that fetched updated_at. Missing rows use upsert with onConflict user_id,id
   and ignoreDuplicates. Zero returned rows means a race, not permission to overwrite.
6. The returned server updated_at acknowledges only the exact sent local revision/
   timestamp. A concurrent local edit remains intact and its version is rebased
   beyond the acknowledgement before a follow-up attempt.
7. Reminder reconciliation follows the product pass even on failure. Only after
   every entity succeeds is last_sync:<owner> stored and status published as synced.

Same-generation runs share a promise; mutations during a run queue a follow-up.
Account changes increment a generation, abort obsolete requests and reset visible
status. Partial progress remains durable; cross-entity/cloud writes are not a
distributed transaction. A consumed product tombstone may reach cloud before its
history snapshot on a failed run; the local atomic snapshot remains for later retry.

### Triggers, Failures and Deletes

Triggers are authenticated activation/startup after preparation, foreground,
Profile's Sync now and local mutations debounced 1500 ms. Follow-up coalesced work
is scheduled after a run. A run has a 60-second abort timeout and at most two
automatic retries (normally 10 then 30 seconds; conflicts use one second).
Then another manual request/foreground/local mutation is needed. There is no
network-reconnect listener, background OS job or Realtime subscription.

Statuses are idle/syncing/synced/offline/error. UI renders idle with no timestamp
as Never synced; a last timestamp distinguishes prior success. Network-like
errors/abort yield offline; schema/other failures yield error with localized help.
Failed runs do not advance last success, delete pending local data or block CRUD.

Ordinary delete, Clear Purchased and Manage Data write tombstones, hide them from
UI and retain them indefinitely for propagation. They do not hard-delete cloud
rows, clear preferences or sign out. Administratively hard-deleting cloud rows
does not transmit a tombstone and can permit an old device to re-upload its copy.
Confirmed account deletion is the deliberate account-scoped hard-purge exception.

## 7. Domain Calculations and Device Reminders

Products validate trimmed nonempty name/category, real calendar expiry and finite
nonnegative quantity. ProductForm accepts decimal comma, optional null quantity
and selectors for category/unit/storage; presets are static data that initialize
the same form. Inventory intersects status and case-insensitive name/brand/category
search and sorts expiry then ID. Home derives counts from getProducts/getProductStatus.

Expiry differences compare local calendar components through UTC day arithmetic,
not elapsed 24-hour periods. Negative days -> expired; 0-3 inclusive -> expiringSoon;
above 3 -> fresh. No status is stored or altered by reminder preference changes.

Consume/waste uses one owned SQLite transaction: snapshot full product data, then
tombstone exactly one active product. Failure rolls back both. History's created_at
retains original product creation; action_date is the event. Statistics defaults to
30 calendar days, with 7/30 starting at local midnight today minus 6/29 through
tomorrow exclusive, or All Time. Waste rate = wasted/(consumed+wasted)*100, zero if
empty, shown to one decimal. Top five wasted categories sort count descending/name;
recent seven sort actionDate descending then numeric-aware descending ID. Currently
Expired is a current inventory count, not filtered history. These values are not stored.

Product UI mutations go through `src/services/product-lifecycle.ts` so reminders
participate. Add/edit commit local content then attempt reminder sync; reminder
failure does not roll back a product. Delete/finish cancel the mapped reminder
before the local removal and attempt restoration if that write fails.

`src/services/notifications.ts` lazily configures expo-notifications and Android
channel `expiration-reminders` at DEFAULT importance. Preferences default enabled,
one day before. getReminderDate schedules 09:00 device-local time on expiry minus
0/1/2/3 days; past/invalid times are skipped, not shifted. Titles/bodies use i18n
at scheduling time. Switching language alone does not rewrite pending OS requests.
Product Detail's reminder row navigates to More; there is no per-product reminder
timing/enable field. Permission denial/unavailability returns a safe failure; More
does not enable reminders when permission request fails. Web has no scheduling.

OS requests include productId/userId/kind metadata. Scheduling is serialized and
owner-checked; results created after account changes are canceled. Remote product
name/expiry/deletion changes mark reminder_dirty; reconcile cancels obsolete/
inactive-owner IDs and restores active dirty/missing reminders. Repeated equal
pulls do not recreate valid reminders. No server push infrastructure is involved.

## 8. External API Flows

### Barcode and Name Lookup

```text
Focused native Scan / manual barcode
  -> src/api/open-food-facts.ts -> ScannedProduct
  -> review / fallback name selection -> ProductForm
  -> product-lifecycle.addProduct -> SQLite -> scheduled cloud reconciliation
```

CameraView is limited to the visible preview and rendered only when focused,
foregrounded, permitted, not manual and ready. Decorative camera/frame layers
ignore touches; torch/actions are interactive siblings. The lock prevents repeated
detection requests; blur/background aborts pending lookup. Web selects manual mode.
Native camera types are ean13/ean8/upc_a/upc_e. Manual validation is 8 or 12-14
numeric digits, not checksum validation; 12-digit UPC normalizes to zero-prefixed
EAN-13 for duplicate detection.

OFF barcode endpoint is `https://world.openfoodfacts.org/api/v2/product/<barcode>.json`.
Search uses `https://world.openfoodfacts.org/cgi/search.pl` with search_terms,
search_simple=1, action=process, json=1, page_size=20, page=1. Both limit fields to
code/product_name/product_name_en/brands/categories/categories_tags/image_front_url/
image_url/quantity/nutrition_grades, use 12-second AbortController timeouts and send
a SmartPantry User-Agent on native only. Barcode/search caches each hold at most
20 entries for five minutes. Search requires three characters, debounces 400 ms
and spaces actual uncached searches by 6500 ms; obsolete queued searches abort.

The mapper returns barcode/name/brand/category/imageUrl/packageQuantity/nutritionGrade/
quantity/unit. It prefers product_name then product_name_en and HTTPS front image
then general image. Obvious food categories map to app categories, otherwise Other;
plant milk alternatives do not become Dairy solely by the word milk. Only simple
positive g/kg/ml/L quantities parse; multipacks retain display text and null parsed
values. Nutri-Score is informational, not stored nutrition tracking.

Unknown barcode is not a fatal request error. Manual entry retains the code;
fallback name selection deliberately overrides the candidate barcode with the
original. Selections use a bounded in-memory route-handoff map, not persistent
search history; process restart can invalidate that handoff and require retry/manual
entry. No API supplies package expiry. Review requires user input and permits
editing before save. Barcode duplicates are allowed after explicit review.

### Recipes and Missing Ingredients

TheMealDB base is `https://www.themealdb.com/api/json/v1/1`. API endpoints are
search.php?s, lookup.php?i, list.php?c=list, filter.php?c and filter.php?i. Calls have
12-second timeouts. All Recipes initially interleaves eight Chicken/eight Pasta
category results. Nonempty search uses the name endpoint after 400 ms; selected
category then restricts its returned full meals. Category filtering without search
uses partial card models, not per-card detail calls.

Recipe contains id/name/imageUrl/emoji/category/tags/area/description/instructions/
prepTime/difficulty/ingredients. Ingredients are name plus nullable measure, mapped
from numbered fields 1-20 while ignoring empty names. API mapper leaves description,
prepTime and difficulty null instead of inventing estimates. RecipeListItem is the
card subset plus nullable ingredientCount. Detail fetches the full numeric meal ID.
Mock catalog remains test/development data; production screens do not silently use it
when API requests fail.

Pantry discovery filters expired and zero-quantity products (null quantity counts
as usable), chooses four normalized distinct names and filters by ingredient. It
considers five candidates per term, deduplicates IDs round-robin, caps full details
at 12 and fetches in groups of three. Successful candidate/detail promises are
session caches; failed promises are removed. A new process has no persisted recipe
catalog/offline download guarantee.

Normalization lowercases, strips diacritics/punctuation/non-ASCII characters and
applies simple English singular forms. Matching is normalized equality plus a
restricted chicken-cut -> chicken rule, not arbitrary substring/fuzzy matching.
It does not translate pantry names, convert measures or verify sufficient quantities.
RecipeMatch holds recipe/availableIngredients/missingIngredients/availableCount/
totalCount/matchPercentage, rounded to integer percent, zero for no ingredients.
Discovery drops zero-available recipes and sorts complete first, percentage
descending, missing count ascending, available count descending, then recipe name.

Detail recalculates against current SQLite stock from either entry mode. Add missing
re-reads stock/list, skips normalized incomplete duplicates (including within the
batch), but permits a new row when only a completed equivalent exists. Simple
numeric supported measures split into quantity/unit; complex text becomes unit
with null quantity. Each accepted item is a normal source=recipe shopping row.
Insertions are sequential, not a single transaction: failure can leave partial
progress; retry rechecks active duplicates. Feedback gives counts and optional
Shopping List navigation without forcing the user away from detail.

## 9. Localization, Theme and System UI

`src/i18n/index.ts` assembles base/feature dictionaries with flat keys, i18next and
react-i18next. Codes are en (English), sk (Slovak), ru (Russian), uk (Ukrainian), hu
(Hungarian); `ua` is not a configured language. English is fallback. Device locale
initializes an unset preference; selection is saved in SQLite and applied immediately.
`src/i18n/format.ts` localizes status, activity dates and built-in categories/storage.
User content and API recipe names/instructions are not translated; unknown category
values fall back to their original text. English utility strings remain in some
non-screen formatting helpers; these are not a claim that arbitrary raw strings
are localized. Critical screen formatting uses the i18n-facing helpers.

`src/theme/theme.ts` supplies background/surface/elevated surface, text/secondary,
border, accent/fill/onAccent/soft/border, hero and semantic fresh/soon/expired tokens.
Dark is the default, with background #050505. Light uses light surfaces/dark text;
System resolves through useColorScheme. High Contrast changes separation/text/borders.
Orange/purple/green/red/yellow are interaction accents; success/warning/danger remain
separate. Yellow Light uses darker interactive text for contrast. Appearance writes
are optimistic and roll back in-memory settings/language if persistence fails.

Android is edge-to-edge. Root/native stacks paint themed backgrounds and set the
same resolved status-icon style. Normal mode keeps bars visible; optional persisted
immersive_mode hides both only on Android, with transient edge-swipe behavior from
Expo's native navigation module. Keyboard visibility temporarily suspends hiding.
The provider captures a visible bottom inset; tabs reserve it (at least 24 in
immersive mode) while ordinary bars use content height 60 + max(inset,12). Screen
scroll clearance reads useBottomTabBarHeight rather than adding the inset again.
Raised Scan geometry is unchanged. Android 10-and-earlier keyboard-event limitations
and OEM navigation behavior still need physical-device verification.

## 10. Deletion and Security Boundaries

Delete Account requires acknowledgment followed by literal DELETE. Account locks
drain existing operations and pause/abort sync. Client calls authenticated
`delete-account` with confirmation only, pinning the expected user's current JWT;
it validates the successful response's deleted flag/userId before local purge.

The Edge Function's gateway verify_jwt is false in `supabase/config.toml` because
the handler explicitly validates the bearer JWT via admin.auth.getUser. This is
not anonymous deletion: missing/invalid auth returns 401. Body cannot supply a
different user ID. SUPABASE_SERVICE_ROLE_KEY is used only server-side. The function
also requires ACCOUNT_DELETE_CASCADE_VERIFIED=true after the read-only SQL preflight.

Storage cleanup enumerates only the validated user's avatars folder, including
nested files/extensions, in bounded pages; it removes objects before deleting Auth.
Listing/removal failure or concurrent leftover uploads abort Auth deletion to avoid
orphaned personal files. Storage/Auth steps are not one transaction: an Auth deletion
failure after cleanup may leave the surviving account without its custom photo.
The deployed four public tables must cascade from user_id to auth.users(id).

After explicit server success, a local receipt precedes owned reminder cancellation,
transactional hard purge of that user's three tables/last_sync marker, session
cleanup and receipt removal. The legacy claim is retired, not reopened for another
account. Other caches/preferences are untouched. Failed server requests do not wipe
local rows. A confirmed deletion with unfinished cleanup stays blocked and retries
from its receipt at startup. A lost response after server deletion, before the
receipt is stored, is a remaining distributed-operation recovery limitation.

Client config contains only the publishable key. `.env`, keystores and signing
secrets are ignored. Safe diagnostics must exclude passwords, bearer tokens,
callback secrets and session payloads; do not dump Functions error request contexts.
Client owner predicates protect normal paths; remote RLS and Storage policies are
the server authorization boundary. SQLite/AsyncStorage are local app storage, not
a claimed encrypted vault or substitute for OS device security.

## 11. Verification and Deployment Prerequisites

### Acceptance Traceability

These are coverage entry points for the case IDs in SPEC.md, not a claim that each
manual scenario has an automated equivalent or that deployed services passed QA.
Test filenames below are relative to `tests/`; implementation paths are root-relative.

| Requirement group | Implementation area | Automated evidence | Manual/live evidence |
| --- | --- | --- | --- |
| AUTH-* | `src/auth/auth-context.tsx`, `src/services/auth.ts`, auth/callback routes | `auth.test.cjs` | Supabase providers, mail delivery, native redirects/session restart |
| PROFILE-* | `src/app/profile.tsx`, `src/services/avatars.ts`, auth metadata | `auth.test.cjs`, `avatars.test.cjs`, `account-management.test.cjs` | Gallery/upload, private Storage policies, confirmed credential changes |
| DELETE-* | `src/services/account-deletion.ts`, `src/db/account-cleanup.ts`, `supabase/functions/delete-account/handler.ts` | `account-management.test.cjs`, `local-sync-migration.test.cjs`, `sync-service.test.cjs` | Deployed JWT/cascade/Storage cleanup and destructive disposable-account test |
| PANTRY-* | `src/db/products.ts`, `src/components/product-form.tsx`, `src/services/product-lifecycle.ts` | `products.test.cjs`, `product-presets.test.cjs`, `local-sync-migration.test.cjs` | Android forms, persistence and offline cache |
| SCAN-* | `src/app/(tabs)/scan.tsx`, `src/api/open-food-facts.ts`, `src/utils/scanned-product.ts` | `scanned-products.test.cjs`, `polish.test.cjs` | Physical camera/torch/permissions, live barcode and name search |
| RECIPE-* | `src/api/recipes.ts`, `src/data/pantry-recipes.ts`, `src/data/recipe-shopping.ts` | `recipes.test.cjs`, `ingredient-matching.test.cjs`, `recipe-shopping.test.cjs` | Current TheMealDB responses, recipe/detail/shopping UI |
| SHOP-* | `src/db/shopping-list.ts`, `src/app/shopping-list.tsx` | `shopping-list.test.cjs`, `recipe-shopping.test.cjs` | Add/edit/check/delete UI and restart |
| STATS-* | `src/db/product-history.ts`, `src/utils/statistics.ts`, `src/app/statistics.tsx` | `product-history.test.cjs`, `local-sync-migration.test.cjs` | Lifecycle confirmations, date-period UI and displayed metrics |
| NOTIFY-* | `src/services/notifications.ts`, `src/services/product-lifecycle.ts`, `src/utils/expiration-reminder.ts` | `notifications.test.cjs` | Android permission, pending OS requests, delivery/cancellation and account switching |
| SYNC-* | `src/sync/`, `src/db/local-owner.ts`, `src/components/sync-section.tsx` | `sync-merge.test.cjs`, `sync-service.test.cjs`, `local-sync-migration.test.cjs`, `profile-sync.test.cjs` | Deployed schema/RLS/triggers, two devices/accounts, offline reconnect |
| UI-* | `src/i18n/`, `src/theme/`, `src/app/` layouts | `polish.test.cjs`, `system-ui.test.cjs`, `auth.test.cjs` | Five languages/themes, font scaling, Android gestures/keyboard/accessibility |

### Evidence Boundaries

| Evidence | What it establishes / does not establish |
| --- | --- |
| tests/products, shopping-list, product-history, local-sync-migration | Real Node SQLite migrations/CRUD/transactions/ownership with mocked Expo bridge; not phone filesystem behavior |
| tests/sync-merge, sync-service | Merge/conditional transport/retries/acknowledgement fixtures; not deployed RLS/trigger correctness |
| tests/auth, avatars, account-management, profile-sync | Mocked SDK/callback/storage/deletion contracts; not Google/SMTP/production secrets/deployment |
| tests/scanned-products, recipes, ingredient-matching, recipe-shopping | API fixture validation, mapping, bounded discovery and transfer; not API uptime/current catalog completeness |
| tests/notifications, system-ui, polish | Device-effect business rules and mocked state; not actual notification delivery, camera focus or every Android gesture/IME |
| tests/release, branding | Configuration/assets/signing checks; not a production-signed install or Play release |

Actual commands are in package.json: typecheck, lint, test, check:dependencies,
check:security, android:prepare and android:release. The primary release path is
generated Android config plus local Gradle, not a configured EAS workflow.
Generated android/ios folders are ignored; app.json/config plugins are authoritative.
No dedicated Markdown/documentation validator is configured in package.json/scripts.

Release identity is **1.0.1**, Android versionCode **2**. app.json, package.json,
the lockfile's top-level/root-package versions and tests/release.test.cjs agree.
About reads Expo Constants, so it follows app config when available. Future version
changes must keep this metadata consistent; Android versionCode is bumped for a
new Android release, not for repeated validation runs.

Deployment verification still needs the actual public table DDL/policies/triggers,
provider/email-confirmation/Secure Email Change/reauthentication settings, redirect
allow-list, private bucket policies and deployed deletion function/cascade flag.
Neither these documents nor local tests certify those settings. Physical Android
camera, notification, deep-link and immersive/keyboard QA remains separate.
No generic implementation-order list or speculative future feature is a description
of completed work.
