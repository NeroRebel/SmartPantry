# AI Development Log

This log records substantial AI-assisted development work performed during the
SmartPantry project.

AI tools were used as engineering assistants. Requirements, architecture decisions
and final changes were reviewed by the development team before acceptance.

## Evidence and Attribution

This is a retrospective summary of repository history, checked-in implementation/
QA documents and the available development conversation, not an exhaustive prompt
archive. Commit IDs below can be inspected with `git show <commit>` from the root.
Git establishes committed outputs and dates; it does not establish AI authorship.
The conversation establishes requested AI assistance and developer decisions, but
does not identify the exact model or AI-written lines for each earlier commit.
Earlier entries therefore use approximate periods from the related Git milestones.

The initial Expo/bootstrap and SQLite CRUD commits (`5a4df6a`, `718d174`, October
2026) are architectural context. Their initial AI involvement cannot be established
from the available conversation and is not attributed here. Later AI-assisted
reviews did inspect that existing architecture. No November work period is inferred
merely to fill a gap in the history.

## October 2026 — Authentication and account management

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Extend existing Supabase authentication with profiles, avatars, email
confirmation, password/email changes and secure account deletion.

**Output / evidence:** Auth context/service/callback and Profile/account routes;
`src/services/avatars.ts`; `supabase/functions/delete-account/`; related tests.
Milestones: `b381371`, `c174483`, `7e0eeed`, `a02802f`.

**Findings / decisions:** The developer chose confirmation links instead of signup
OTP. Assistance reused the shared OAuth callback, Auth metadata and private avatar
Storage. Account deletion uses server-side privileges, not a mobile service-role
key. A Windows browser cannot hand an Android scheme directly to the emulator.

**Validation / review:** The developer reported working Google/email authentication
in the conversation. [Auth setup](auth-setup.md) and [avatar setup](avatar-setup.md)
record automated coverage and required live checks; mocked SDK tests do not prove
provider/SMTP/Storage deployment. Human requirements constrained each extension.

## October 2026 — Offline-first synchronization and ownership

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Add cloud backup/multi-device merge while preserving SQLite data,
offline CRUD, account isolation and expiration reminders.

**Output / evidence:** `src/db/sync-migration.ts`, owned repositories, `src/sync/`,
Cloud Sync UI and [cloud-sync.md](cloud-sync.md); milestone `a02802f`.

**Findings / decisions:** The developer supplied the cloud DDL after schema
inspection was unavailable. Assistance added one-time legacy adoption, stable text
IDs, tombstones, whole-row timestamp comparison and revision-aware acknowledgements.
SQLite stays the runtime database; cloud failures do not undo local writes.

**Validation / review:** The dated sync report records 130 passing tests and an
Android export, including migration/merge fixtures. Actual RLS, triggers and
multi-device/reminder behavior remain separate manual checks. Supplied DDL is
evidence of the agreed contract, not proof of the deployed project's current state.

## October 2026 — Barcode and recipe integrations

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Implement Expo Camera/Open Food Facts lookup and unknown-barcode name
search; retain existing TheMealDB discovery, pantry matching and shopping transfer.

**Output / evidence:** `src/api/open-food-facts.ts`, scanner/search/review routes,
mapping helpers and scanner tests (`38f4aae`, `4dc93d7`). Existing recipe integrations
are evidenced by `bae710a`, `ac5764e` and current recipe/matching/transfer tests;
the available context establishes later integration/review assistance, not initial
AI authorship of those recipe commits.

**Findings / decisions:** A name-search result must retain the original scanned
barcode. API data is normalized before editable review, not auto-saved. Recipe
matching uses usable pantry names, not nutrition or quantity-conversion claims.

**Validation / review:** Fixture tests cover mapping, not-found/malformed results,
barcode preservation, matching and transfer. Camera focus/torch and current API
catalog availability require device/live tests; the developer set the fallback rules.

## October 2026 — Lifecycle, history and expiration reminders

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Preserve consumed/wasted snapshots and reminders through sync, account
switching and subsequent reliability changes.

**Output / evidence:** Lifecycle/notification services, owned history and reminder
reconciliation in `a02802f`; subsequent reliability changes in `8e9ceb8`/`0f8b59a`.
History/statistics already existed in `7c0b154`; initial authorship is not inferred.

**Findings / decisions:** Consumption/waste keeps a transactional local snapshot
and removes active stock via tombstone. Reminder IDs remain device-local; expiry
status and reminder timing are separate calculations. No remote push was added.

**Validation / review:** History, migration and notification tests cover rollback,
ownership and scheduling rules. Android OS delivery is not established by mocks;
the developer required existing offline data and notifications to be preserved.

## October 2026 — UI/UX reliability review

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Audit loading/error/empty states, async interaction safety, forms,
localization, themes, performance and Android system UI without redesigning the app.

**Output / evidence:** Shared feedback/focus/interaction changes and documented QA
in [polish-qa.md](polish-qa.md); system-bar work in
[android-system-ui.md](android-system-ui.md) and milestone `0f8b59a`.

**Findings / decisions:** Assistance reviewed scanner touch/focus behavior and
theme/translation consistency. The developer requested optional Android immersive
mode while retaining safe areas, keyboard usability and back gestures.

**Validation / review:** The October 15 polish report records 166 passing tests,
Android export and limited read-only emulator QA. It explicitly excludes full
camera/torch, destructive live auth and physical-device coverage. The developer
made a disposable authenticated account available for that inspection.

## October 2026 — Release preparation and security checks

**Tool:** AI assistant in the project conversation; exact tool/model unrecorded.

**Request:** Audit release configuration, permissions, environment boundaries,
dependencies, signing assumptions and the local Android build process.

**Output / evidence:** Release/security scripts, Android release config plugin and
[release-readiness.md](release-readiness.md); milestone `8e9ceb8`.

**Findings / decisions:** Keep package/scheme stable, privileged secrets server-side
and signing credentials outside Git. Unsigned verification artifacts are not a
publishable signed release; no Play publication was authorized.

**Validation / review:** The dated release report records 171 passing tests,
APK/AAB builds and no credential-pattern findings. It also reports unresolved
dependency advisories and phone/signing gates. Those historical checks do not imply
that advisories or production deployment were subsequently cleared.

## December 1-2, 2026 — Final documentation and version review

**Tool:** Codex in the available project conversation; exact model unrecorded.

**Request:** Address instructor feedback that SPEC/DESIGN were vague and AGENTS was
generic; explain the AI-assisted workflow and resolve the intended release version.

**Output / evidence:** SPEC, DESIGN, AGENTS, README, package/lockfile versions and
release assertion in commit `f56c792` on December 2.

**Findings / decisions:** Replaced 29 broad acceptance bullets with 85 identified
scenarios; reconciled final SQLite/cloud/UI fields and actual sync/API behavior;
made agent rules project-specific. Deployed RLS/device checks were not presented
as locally proven. The first review exposed the 1.0.1/1.0.0 mismatch and left it
unchanged until the developer explicitly confirmed **1.0.1 / Android code 2**.

**Validation / human review:** The available run records TypeScript/lint passing,
182 tests passed and zero failed after version alignment, dependency compatibility
passing via Expo's offline map, security finding no matches, and `git diff --check`
passing. Full online dependency verification was unavailable. The developer reviewed
the earlier result, authorized the version correction and requested the single
commit; no push occurred. No individual prompt/model attribution is inferred from
that commit's author field.

## December 2, 2026 — AI usage log and acceptance traceability

**Tool:** Codex; exact model unrecorded.

**Request:** Record concrete historical AI-assisted tasks without inventing models,
dates or authorship, and connect the log to contributor/verification documentation.

**Output:** This log, README links, AGENTS' operational AI workflow and DESIGN's
requirement-to-implementation/test/manual-evidence table. No product code changed.

**Findings / decisions:** README describes policy, this file describes history,
AGENTS gives operational rules, SPEC defines expectations and DESIGN records
architecture. Historical QA counts remain attached to their dated reports.

**Validation / human review:** TypeScript and lint passed; 182 tests passed with
zero failures. Dependency compatibility passed using Expo's offline map (online
verification unavailable); the security audit reported no findings. All 73 local
documentation links, 14 logged commit references and the 11 traceability groups
were checked, along with `git diff --check`. No live backend/device tests were run.
The changes await human review; no commit or push was requested or performed.
