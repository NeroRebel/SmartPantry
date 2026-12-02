# SmartPantry Specification

## 1. Scope and Evidence

SmartPantry tracks active food, shopping items and consumed/wasted product snapshots.
SQLite is the UI runtime database. Supabase Auth identifies the account; Supabase
Postgres synchronizes products, shopping items and history. Open Food Facts supplies
product information; TheMealDB supplies recipes. Android is the primary delivery
platform. There is one application-user role, no administrator UI and no guest UI.

This specification describes current code, not a future roadmap. [DESIGN.md](DESIGN.md)
documents exact data structures; [AGENTS.md](AGENTS.md) defines change rules.
The following are acceptance tests, not claims that live backend/device QA has passed.

## 2. Test Protocol

- Record case ID, fixture, observation and PASS/FAIL. Record BLOCKED if a necessary
  device/dashboard/network fixture cannot be established; do not mark it PASS.
- Use disposable accounts A/B with tester-controlled emails. Start sign-in failure
  cases signed out. Never put passwords, tokens or private account data in evidence.
- Quoted messages use English; their translation keys identify other locales.
  Clear filters before comparing row counts. Use controlled dates/timestamps in
  utility tests; do not impose an invented three-second operation deadline.
- API catalog contents change. Record a current barcode/meal fixture or use the
  mocked responses in the existing tests. Distinguish fresh process/cache misses
  from successful in-memory cache hits when testing network failures.
- Inspect local records through repositories/a disposable SQLite test harness;
  inspect remote records as their authenticated owner. Use a second installation
  for download tests, not the mobile app's admin credentials (none exist).
- Offline data cases require A's restorable session and completed local account
  preparation. For deterministic restart tests, supply an unexpired cached session
  to the SDK bridge. They do not assert offline password verification or indefinite
  access when an expired session cannot refresh. SDK/backend failure is a separate case.

## 3. Authentication

Evidence: [AuthForm](src/components/auth-form.tsx), [service](src/services/auth.ts),
[AuthProvider](src/auth/auth-context.tsx), [validators](src/utils/auth.ts),
[messages](src/i18n/auth.ts), [route guards](src/app/_layout.tsx).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| AUTH-01 | Given confirmed account A and network access, submit correct credentials. | Supabase returns a real session; Home opens after local account preparation. Inventory reads A's active cache. Cloud-only rows arrive after sync, not as a prerequisite to opening Home. |
| AUTH-02 | Given A and a wrong password, submit Sign In; SDK returns `invalid_credentials`. | Remain signed out on Sign In with `auth.invalidCredentials`: "Incorrect email or password." No session is fabricated. |
| AUTH-03 | Submit Sign In with empty email or password. | Show `auth.required`: "Enter your email and password." No sign-in service call occurs. |
| AUTH-04 | Submit `not-an-email` and a nonempty password. | Show `auth.invalidEmail`: "Enter a valid email address." No sign-in service call occurs. |
| AUTH-05 | On Sign Up, separately submit blank name, a seven-character password, and nonmatching password confirmation, with other fields valid. | Respectively show `auth.nameRequired`, `auth.passwordLength`, `auth.passwordMismatch`; no signup call occurs. Passwords are not trimmed before validation. |
| AUTH-06 | Register with valid name/email and matching passwords of at least eight characters; Supabase accepts with `session: null`. | Check Email opens, pending email/resend deadline persist, and protected tabs remain unavailable. This is confirmation-required success, not an auth error. The password is not passed to that route or saved by pending-verification storage. |
| AUTH-07 | Repeat signup with a fixture/project returning an immediate session. | AuthProvider accepts that real session and admits the protected app after local preparation; no email OTP screen is required. |
| AUTH-08 | With email confirmation enabled in the test project, sign in before confirmation; SDK returns `email_not_confirmed`. | Show `auth.emailUnconfirmed`: "Confirm your email before signing in." Offer the confirmation-email flow and remain signed out. Supabase configuration enforces confirmation; the client does not independently gate on an email-confirmed flag. |
| AUTH-09 | Open a newly issued confirmation link on Android with allowed redirect `smartpantry://auth/callback`. | The shared callback exchanges its PKCE code or accepts its supplied token pair through SDK APIs. A returned session enters the app. A recognized sessionless confirmation shows "Email confirmed. Please sign in." A desktop browser does not launch an Android emulator. |
| AUTH-10 | Resend from Check Email after the deadline, retry during cooldown, then restart. | Use `auth.resend(type: 'signup')`, not signup. Acceptance starts a 60-second countdown disabling resend; email/deadline survive restart. Server rate-limit errors map to `auth.rateLimited`. |
| AUTH-11 | Complete Continue with Google and return to the configured callback. | Reuse the shared callback/session handler; a real Google session admits the app without local email/password registration. |
| AUTH-12 | Cancel/dismiss Google browser authentication. | Return to the auth form with `auth.googleCancelled`; no new authenticated session is created. |
| AUTH-13 | With no session/network, submit valid-shaped Sign In credentials; SDK reports a retryable fetch/network error. | Remain on Sign In with `auth.networkError`. There is no SQLite password verification. |
| AUTH-14 | Given A's persisted restorable session and cached records, terminate/reopen, including the offline cached-session fixture. | Restoration/local-preparation loading precedes protected screens. A's cache remains available after restoration even if sync fails; B's cache is not displayed. |
| AUTH-15 | Make session restoration fail through the SDK bridge. | Show `auth.restoreError` with Retry/Sign In, not fabricated auth state. An expired session unable to refresh offline is not guaranteed to restore. |
| AUTH-16 | On Profile, cancel Sign Out, then confirm with an SDK sign-out success and restart. | Cancellation keeps the session. Success returns to auth and remains signed out after restart; A's cache/device preferences remain. An SDK sign-out error shows a mapped error instead of claiming success. |
| AUTH-17 | Request password reset for a valid email; open a fresh valid recovery link on Android. | Accepted requests show generic account-existence-neutral success and a 60-second cooldown. Recovery callback/session events open Reset Password instead of admitting the recovery session to Home. Invalid/expired links expose an error and request-another-link path. |
| AUTH-18 | With a real recovery session, submit matching new passwords of at least eight characters; tap Continue after success. | SDK password update succeeds, recovery markers clear, the success view appears, and Continue admits the retained session. A new login accepts the new password, not the old one. Short/mismatched values fail before update. |

## 4. Profile and Account Management

Evidence: [Profile](src/app/profile.tsx), [avatars](src/services/avatars.ts),
[password form](src/components/password-form.tsx), [Change Email](src/app/settings/change-email.tsx),
[deletion coordinator](src/services/account-deletion.ts), [Edge handler](supabase/functions/delete-account/handler.ts).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| PROFILE-01 | Sign in as a Google user with name/avatar, then an email user without avatar metadata; open Profile from Home and More. | Both open `/profile`. Google metadata supplies the original image/name; the email user gets name/email-prefix initials. Email, provider and a parseable creation date (when supplied) are shown. |
| PROFILE-02 | Save a nonblank display name of at most 80 Unicode characters; restart/sign in again. | Auth `user_metadata.full_name` retains it and Home/More/Profile use the updated context. Blank/overlong names are rejected. No `profiles` table write is required. |
| PROFILE-03 | Upload valid JPEG/PNG/WebP at most 5 MiB, replace it, restart, then confirm Remove photo. | The custom image takes precedence across all avatar entries and replacement uses the same owned object path. Removal clears custom metadata and restores Google/picture/initials fallback. Unsupported/oversized input fails before Storage upload. |
| PROFILE-04 | With an email identity, change password and exercise reauthentication-required/network SDK responses. | Successful update shows success; reauthentication errors expose the nonce/send-code flow. Errors never claim a change. Google-only Profile omits the password action and shows provider-managed information. |
| PROFILE-05 | With an email identity, request an invalid address, the existing address with different casing, then a different valid address. | First two fail locally. Third calls Auth `updateUser({ email })` with callback redirect and shows confirmation instructions; the app does not force the new email before Supabase confirms it. Old/new-address confirmations depend on Secure Email Change settings. Google-only accounts have no misleading email-change action. |
| DELETE-01 | Open Delete Account; try before acknowledgment, with `delete`, then with exact `DELETE` after acknowledgment. | Only acknowledged exact `DELETE` enables the destructive request. Other cases perform no server deletion or local purge. |
| DELETE-02 | Confirm deletion of a disposable account with deployed function, verified cascades and avatar policies, including active sync. | Block new account operations and drain/pause sync; delete owned avatar objects before the Auth user. Only after server confirmation, purge that user's local rows/reminders/last-sync state and return to auth. B's cache/preferences remain. Verify actual cloud cascades and Storage on the test project. |
| DELETE-03 | Fail cloud deletion; separately fail device cleanup after server success. | Cloud failure keeps local data and resumes account operations/sync. Confirmed server success followed by cleanup failure keeps the account blocked and offers retry; a persisted receipt permits startup cleanup without deleting the cloud user again. |

## 5. Pantry, Home and Offline CRUD

Evidence: [products](src/db/products.ts), [form](src/components/product-form.tsx),
[lifecycle service](src/services/product-lifecycle.ts), [Inventory](src/app/(tabs)/inventory.tsx),
[status](src/utils/product-status.ts), [presets](src/data/product-presets.ts).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| PANTRY-01 | As prepared A, save Custom Product Milk, Dairy, quantity 1, unit L, a valid future `YYYY-MM-DD` date and Refrigerator. | One active row with those values is saved to A's SQLite scope. Inventory/detail show it. Cloud success is not required for local save. |
| PANTRY-02 | Edit Milk quantity 1 to 2 and its notes; save and return to detail. | Same ID now has quantity 2/edited notes and advanced timestamp/revision, not a second product. |
| PANTRY-03 | Cancel Delete Product, then confirm it. | Cancellation keeps the row active. Confirmation hides it from list/detail/Home and retains an owned tombstone; ordinary deletion does not insert consumed/wasted history. |
| PANTRY-04 | Restart with A's restorable session after local add/edit/delete while offline. | Added/edited values persist, deleted items remain hidden, and tombstones remain stored for later sync. |
| PANTRY-05 | Separately submit blank name, unselected category, `2026-02-30`, quantity `-1`, with other fields valid. | Show the corresponding localized form validation without repository save. Blank quantity saves null, zero is accepted and `0,5` parses as 0.5. |
| PANTRY-06 | Fix the status helper's today to `2026-11-30`; test expiry `2026-11-29`, `2026-11-30`, `2026-12-03`, `2026-12-04`. | Results are expired, expiringSoon, expiringSoon, fresh. Warning includes today through three days ahead, independently of reminder timing. Daylight-saving boundaries do not change calendar-day differences. |
| PANTRY-07 | With those four rows, select every Inventory filter and search a distinctive name/brand/category substring in mixed case. | Status and case-insensitive search intersect; All sorts expiry ascending then ID. Clear filters/search to restore all four active rows. |
| PANTRY-08 | Open Add Product without custom parameters, search `milk`, choose Milk, then use Custom Product. | Quick Add is initially selected and filters locally. Milk pre-fills Dairy/L/Refrigerator; quantity/date remain editable and empty. Custom gives a blank form. Both save normal products, without a preset database table/type. |
| PANTRY-09 | Open Home with the four boundary-fixture rows, then confirm Clear All App Data. | Initially total 4, expired 1, soon 2, fresh 1; hero shows 2 soon items. Afterwards all counts/progress segments are zero and the empty-pantry message appears. One soon item uses singular text; nonempty stock with none soon shows All good. Hero/See all open Inventory; Scan and Shopping List actions open their routes. |

## 6. Scanner and Open Food Facts

Evidence: [Scan](src/app/(tabs)/scan.tsx), [OFF API](src/api/open-food-facts.ts),
[mapping/validation](src/utils/scanned-product.ts), [review](src/app/product/scanned.tsx),
[search hook](src/hooks/use-product-search.ts).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| SCAN-01 | Deny camera permission on Android, including a permanently denied fixture. | Localized permission state retains manual barcode/product actions. If the OS cannot ask again, camera action opens settings. Web starts manual entry. |
| SCAN-02 | Grant permission, scan a recorded known EAN/UPC fixture and repeat detection events before lookup finishes. | One in-flight lookup handles the code. Review shows mapped information when present. No product saves before review and user-entered valid expiry. |
| SCAN-03 | Manually enter `abc` or five digits. | Invalid-barcode state occurs without OFF request. Validator accepts numeric lengths 8 or 12-14, preserves leading zeros and does not check checksum. Camera enables ean13, ean8, upc_a, upc_e. |
| SCAN-04 | Return OFF `status: 0` for a valid-shaped code. | Product not found offers Search by Name, Create Manually, Scan Again. Manual creation retains the original barcode. |
| SCAN-05 | Search at least three characters from an unknown barcode, select a result with a different barcode. | After 400 ms debounce, the mapped result opens review labeled as matched by name; save retains the original scanned barcode. Fewer than three characters makes no search request. |
| SCAN-06 | On uncached lookup/search, disconnect network or return HTTP 429/malformed JSON. | Show localized retry/manual fallback; do not auto-create a product. Known network failures, rate limits and other service failures map to distinct keys. A cached hit may still render without a request. |
| SCAN-07 | Scan A's existing active barcode; also compare 12-digit UPC to its zero-prefixed 13-digit equivalent. | Offer Add Another/View Existing/Cancel. Add Another permits a distinct package ID/date; no barcode uniqueness constraint blocks it. Name-search fallback still performs duplicate detection. |
| SCAN-08 | Switch tabs/background during ready/loading, return, then exercise Scan Again, manual entry and torch. | Camera/detection stop unfocused/backgrounded; requests abort and stale results do not navigate. Return/reset rechecks permission and allows another code. Decorative layers do not intercept actions/tabs. Torch requires available hardware. |

## 7. Recipes and Pantry Matching

Evidence: [API](src/api/recipes.ts), [discovery](src/data/pantry-recipes.ts),
[matching](src/utils/ingredient-matching.ts), [shopping transfer](src/data/recipe-shopping.ts).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| RECIPE-01 | Open All Recipes with empty search/All category against controlled responses. | Request Chicken/Pasta category lists, take at most eight each and interleave cards. Do not fetch the whole database or look up every card. |
| RECIPE-02 | Type `chicken` in All Recipes, allow debounce, then clear it. | Settled search uses `search.php?s=chicken` after 400 ms, not every keystroke. Clearing restores default/category loading. `meals: null` shows No recipes found, not mock recipes. |
| RECIPE-03 | Select Chicken with empty search, then with a search query. | Empty search uses `filter.php?c=Chicken`; nonempty search uses name search plus local category restriction. Chips are the supported subset of All/Breakfast/Chicken/Vegetarian/Pasta/Dessert returned by the category API. |
| RECIPE-04 | Open a card from either top-level mode. | Detail looks up its numeric ID and maps nonempty ingredient/measure pairs/instructions; category/area appear when present. Missing images have fallback; null lookup and request failure have unavailable/error paths. |
| RECIPE-05 | Open From My Pantry with empty inventory; repeat with only expired/zero-quantity stock. | Empty inventory shows the pantry-empty action without candidate requests. Unusable-only inventory produces no useful matches; unusable stock is not counted available. |
| RECIPE-06 | Supply five distinct usable discovery terms and overlapping candidate IDs. | Query at most four terms, consider five candidates per term, deduplicate IDs, look up at most 12 full recipes in batches of three. Repeat loads reuse successful session candidate/detail promises. |
| RECIPE-07 | Compare Milk/milk, Tomatoes/tomato, Eggs/egg, Chicken Breast/chicken, Pasta/pasta; separately cream/ice cream. | First five match usable stock; cream/ice cream do not match through fuzzy containment. Two available of three ingredients yields rounded 67% and exactly one missing. Quantities are not converted/subtracted. |
| RECIPE-08 | Supply complete/partial recipes with different scores/missing counts; edit pantry stock and refocus detail. | Complete recipes sort first, then percentage descending and missing count ascending (further tie-breaks in DESIGN). Detail recalculates from current SQLite for both entry modes. No missing ingredients means no add-missing action. |
| RECIPE-09 | Transfer missing Tomato/Eggs/Cream measured `200 g`/`2`/`to taste`; incomplete Tomatoes and completed Eggs exist. | Skip active Tomato duplicate; add incomplete Eggs (quantity 2) and Cream (null quantity, unit text `to taste`) with source recipe. Report added/skipped counts without forced navigation. Repeat transfer skips the newly active duplicates. |

## 8. Shopping List

Evidence: [repository](src/db/shopping-list.ts), [screen](src/app/shopping-list.tsx),
[form](src/components/shopping-item-form.tsx).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| SHOP-01 | As A, add Eggs/12/pcs/Dairy; repeat offline. | Each accepted submission inserts one incomplete owned item in To Buy, closes the form and updates counts. Blank name/negative quantity fails without insertion. |
| SHOP-02 | Edit its quantity to 6 and name, then restart with A's restorable session. | Same ID retains edited values without an extra item. |
| SHOP-03 | Check an incomplete item, then uncheck it in Purchased. | First it moves to Purchased, then back to To Buy; summary counts and persisted completion state follow the toggles. |
| SHOP-04 | Confirm individual deletion, then Clear Purchased with both sections populated. | The individual becomes a tombstone; clear targets only A's completed active rows. Incomplete rows remain. Cancelling either confirmation makes no mutation. |
| SHOP-05 | Search a mixed-case name substring, then clear the list through confirmed management. | Search restricts item names locally. A search miss differs from empty-list state; genuinely empty list shows Your shopping list is empty and Add Item. |

## 9. Lifecycle and Statistics

Evidence: [history](src/db/product-history.ts), [aggregation](src/utils/statistics.ts),
[screen](src/app/statistics.tsx).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| STATS-01 | Confirm Consumed, then Wasted on a second product. | Each inserts one owned snapshot and tombstones its product atomically; name/category/quantity and all snapshot fields remain readable. Cancelling changes neither table. |
| STATS-02 | Inject failure tombstoning a product after snapshot insertion. | Roll back both: product remains active and no extra history entry persists. |
| STATS-03 | Supply five consumed/one wasted records in the chosen period, then empty history. | First show 5/1/6 and waste rate 16.7%; bars reflect entry counts, not summed quantities. Empty history yields zero counts/rate and no-activity text. |
| STATS-04 | Fix local today to Nov 30, 2026; include entries just before/at 7-/30-day boundaries. | Default is 30 Days. 7 Days includes local midnight Nov 24 through before Dec 1; 30 Days includes Nov 1 through before Dec 1. Filter action_date, not creation/expiry; All Time has no date predicate. Currently Expired independently counts current inventory. |
| STATS-05 | Supply over five wasted categories and over seven history records, with ties. | Top five sort wasted-entry count descending then category name. Recent activity has at most seven sorted action_date descending then implemented ID tie-breaker. Refocusing after lifecycle/remote edits recomputes results. |

## 10. Local Expiration Notifications

Evidence: [date calculation](src/utils/expiration-reminder.ts),
[service](src/services/notifications.ts). Verify native pending requests/device
delivery on Android, not web/Expo Go. OS delivery timing is not guaranteed here.

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| NOTIFY-01 | With reminders enabled/permission granted and time before Nov 29 09:00, save expiry Nov 30 with timing 1. | Schedule one request for Nov 29 at 09:00 local time and store its ID. Timing 0/2/3 uses expiration day/minus two/minus three at that hour. |
| NOTIFY-02 | Edit name/expiry and inspect pending OS reminders after completion. | Cancel old ID before replacement; product references the new result rather than duplicate old/new requests. |
| NOTIFY-03 | Delete/consume/waste a scheduled product. | Lifecycle service cancels its ID before active removal; if the local write fails, it attempts reminder restoration. |
| NOTIFY-04 | Disable notifications in More, then enable and change timing with future products. | Save device preference, cancel current-account reminders on disable, and reschedule eligible stock on enable/timing change. Repeated equal sync pulls do not duplicate reminders. |
| NOTIFY-05 | Deny permission or save a product whose calculated reminder is now/past. | Denial does not undo product save; enabling via More reports denial rather than falsely enabling. Invalid/past times are skipped, not shifted. Web reports unavailable. |
| NOTIFY-06 | Switch A to B/sign out; return to A, including after remote expiry edits/tombstones. | Reconcile cancels inactive/deleted reminders; eligible active missing/dirty reminders restore. Notification IDs are device-local, not downloaded. |

## 11. Sync, Isolation and Data Management

Evidence: [merge](src/sync/merge.ts), [coordinator](src/sync/sync-service.ts),
[cloud transport](src/sync/cloud-store.ts), [ownership](src/db/local-owner.ts),
[UI](src/components/sync-section.tsx). Inject timestamps for deterministic merge
tests; acknowledge real trigger-returned timestamps in live tests.

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| SYNC-01 | With A's local-only rows and required cloud schema/RLS, Sync now, then repeat unedited. | Upload all three entities with unchanged IDs and A's user_id. Repeat produces no duplicate active rows/equal-version updates. Record last success only after every entity finishes. |
| SYNC-02 | Sign into A on an empty second installation with cloud-only data; finish sync. | Same IDs/content appear in SQLite. is_purchased maps to completed; history name/processed_at map to product_name/action_date. Device reminders are scheduled independently. |
| SYNC-03 | Same owned ID has local notes `local` at `2026-11-30T10:00:02.000Z`, remote notes `remote` at `2026-11-30T10:00:01.000Z`; run fixture. | Local content uploads; both sides then contain local notes. SQLite acknowledges the returned server version without replacing newer in-flight local edits. |
| SYNC-04 | Reverse those timestamps; separately make versions equal. | Newer remote whole row replaces older local business content and refreshes UI. Equal versions do neither push nor pull, even with divergent contents. No field merge occurs; comparison preserves PostgreSQL microseconds/timezone equivalence. |
| SYNC-05 | Tombstone offline on device 1, sync, then sync an older active copy on device 2. | Newer tombstone propagates; normal queries hide it on both. Retain the deletion version to prevent resurrection; normal sync does not hard-delete/garbage-collect tombstones. |
| SYNC-06 | Edit local/remote data after sync reads its snapshot but before upload completes. | Conditional remote update cannot overwrite a changed version. Revision checks prevent an older acknowledgement erasing a local edit; conflict is reported/retried, not declared synced. |
| SYNC-07 | Disconnect, mutate products/shopping/lifecycle locally, exhaust retries; reconnect and tap Sync now. | Local edits/tombstones remain; last success is unchanged. Classified network failure shows Offline; manual sync reconciles retained changes. Reconnection alone has no listener guaranteeing a run after retry exhaustion; foreground/local mutation also triggers another attempt. |
| SYNC-08 | A has data, B has none; switch to B, query an A product ID through B's repository/cloud session, then return to A. | B's UI/cache exposes no A record; `getProductById` returns null in this fixture. Deployed RLS must prevent remote A reads/writes. Returning restores A's cache; identical text IDs across owners do not merge accounts. |
| SYNC-09 | Upgrade a legacy fixture with known integer IDs/content; prepare A, then B. | Migration preserves IDs as text/content. A adopts unowned data once and records legacy_data_claimed_by_user_id, even for an empty initial database. B never reclaims it. Migration failure rolls back instead of resetting. |
| SYNC-10 | Overlap sync requests, switch account mid-run, or return malformed active cloud expiry. | Same-generation requests coalesce; switching aborts obsolete work. Invalid rows cause localized invalid-data failure rather than inserting invented/invalid active expiry. Failed runs do not advance last success. |
| SYNC-11 | Open Profile Cloud Sync, start sync; separately confirm Clear Shopping List, Clear Product History and Clear All App Data as A. | Sync now disables while running/unconfigured/not locally ready. Status/time come from the provider. Clears tombstone only A's targeted rows; Clear All cancels active reminders too. Auth/other-account caches/preferences remain; later sync propagates clears. |

## 12. Localization, Appearance and Navigation

Evidence: [i18n](src/i18n/index.ts), [settings](src/db/app-settings.ts),
[tokens](src/theme/theme.ts), [system UI](src/theme/system-ui-context.tsx).

| ID | Given / When | Then / Expected |
| --- | --- | --- |
| UI-01 | Select English/Slovak/Russian/Ukrainian/Hungarian in turn; restart after saving. | Critical navigation, forms, errors, empty states and account/sync labels use selected resources and retain selection. Codes are en/sk/ru/uk/hu; Ukrainian uses `uk`, not country code UA/`ua`. User names/brands and external recipe text are not translated. |
| UI-02 | Test unsupported device language and invalid stored language/theme/accent through settings normalization. | Language falls back to English; invalid theme/accent to dark/orange. High Contrast is false unless stored as 1. |
| UI-03 | Select Light/Dark/System, change OS scheme while System is active, then restart. | Explicit Light/Dark remain selected, System follows resolved OS scheme, and preferences persist. Cards/text/inputs/tabs use active semantic tokens. Initial theme is dark. |
| UI-04 | Toggle High Contrast and every orange/purple/green/red/yellow accent, including yellow in Light. | Preferences persist; contrast changes text/borders/surfaces. Interaction accent changes without replacing fresh/consumed green, soon warning, expired/wasted danger. Yellow light-theme interactive text uses the darker shade. |
| UI-05 | On Android toggle Immersive fullscreen, open/close keyboard and restart. | Default bars remain visible with theme-appropriate icons; opt-in hides both, allows transient edge-swipe reveal and suspends hiding while keyboard is reported visible. Tabs retain captured bottom inset/minimum gesture clearance. No switch/hiding on iOS/web. Physical navigation/IME behavior needs device QA, particularly Android 10 and earlier. |
| UI-06 | Navigate from all five tabs to their implemented detail/settings routes and Back; try a protected route without session. | Home/Inventory/Scan/Recipes/More remain the only tabs. Shopping List/Statistics/Profile are stack routes. Unauthenticated protected access is unavailable. Essential actions remain usable with long text/translations; record device/font scale when testing overflow. |

## 13. Coverage, Dependencies and Exclusions

Available checks: `npm run typecheck`, `npm run lint`, `npm test`, `git diff --check`.
Tests use Node's test runner, TypeScript-transpiled modules, real Node SQLite and
mocked native/cloud transports. They do not prove deployed RLS, SMTP/mail delivery,
OAuth dashboard configuration or a physical camera/notification delivery.
[DESIGN.md](DESIGN.md#11-verification-and-deployment-prerequisites) records release
version metadata and deployment evidence gaps.

No remote push, OS background sync jobs, Realtime, AI recipes, nutrition tracking,
household sharing, cloud preferences, automatic recipe translation or iOS production
release is asserted. Mock recipes exist as fixtures, not a production API-failure
fallback. An implementation-order roadmap is not an acceptance test.
