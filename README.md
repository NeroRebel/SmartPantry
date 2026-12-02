<div align="center">

<img src="assets/images/icon.png" alt="SmartPantry Logo" width="150"/>

# SmartPantry

### Keep track. Waste less. Cook smarter.

Offline-first mobile pantry manager for Android.

Track food, scan products, monitor expiration dates, discover recipes  
and keep your pantry synchronized across devices.

<br/>

[![Download APK](https://img.shields.io/badge/Download_APK-FF8A00?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NeroRebel/SmartPantry/releases/latest/download/SmartPantry.apk)

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
</p>

## 🎬 SmartPantry in Action

See the complete SmartPantry workflow in action — pantry tracking,
barcode scanning, recipes, shopping lists and statistics.

![SmartPantry: Offline-first pantry manager](docs/images/smartpantry-hero.png)



https://github.com/user-attachments/assets/0ae3dd25-a343-4550-8092-908a123bad0f

## Project documentation

<p align="center">
  <b>Requirements • Architecture • Implementation • QA • Release</b>
</p>

| Document | Description |
| --- | --- |
| 📋 [SPEC.md](SPEC.md) | Testable acceptance criteria and verification scenarios |
| 🏗️ [DESIGN.md](DESIGN.md) | Implemented architecture, data model, synchronization and runtime behavior |
| 🛠️ [AGENTS.md](AGENTS.md) | SmartPantry-specific rules for coding agents and contributors |
| 🤖 [AI_LOG.md](docs/AI_LOG.md) | Record of substantial AI-assisted development work, outputs and decisions |
| 🧭 [project.md](project.md) | Initiative, epics, user stories, MVP and project scope |
| 🔐 [auth-setup.md](docs/auth-setup.md) | Authentication, OAuth and account management |
| ☁️ [cloud-sync.md](docs/cloud-sync.md) | Offline-first synchronization architecture |
| 🗃️ [data-handling.md](docs/data-handling.md) | Application data handling and persistence |
| ✨ [polish-qa.md](docs/polish-qa.md) | UI/UX audit, accessibility and QA |
| 🚀 [release-readiness.md](docs/release-readiness.md) | Android release preparation and validation |

</div>

SPEC, DESIGN and AGENTS describe the checked-in implementation rather than a future
roadmap. Deployment prerequisites and unverified device/backend behavior are
identified separately from implemented code. Older release notes describe their
dated audit; they do not override the current configuration.

## AI-assisted development workflow

AI tools were used as engineering assistants within scoped tasks, with repository
inspection, validation and human review as acceptance gates.

1. **Requirements and acceptance criteria.** Requirements were converted into
   concrete Given/When/Expected scenarios in SPEC. Vague statements such as
   "sign-in works" were replaced with reproducible PASS/FAIL cases; unavailable
   test prerequisites are recorded as BLOCKED rather than assumed to pass.
2. **Repository-aware implementation.** Coding agents inspected the actual
   structure, schemas, services and tests. AGENTS defines project-specific
   constraints, including preserving offline SQLite behavior, user ownership and
   existing auth/sync architecture. Agents were instructed not to invent features
   or expand architecture beyond the task scope.
3. **Architecture and documentation.** DESIGN was derived from the implemented
   SQLite, Supabase Auth/database, sync, external API and UI code paths. Unsupported
   deployment assumptions are recorded as prerequisites or limitations.
4. **Testing and QA.** Generated or modified code was checked with the existing
   automated suite. AI-assisted review searched for edge cases, inconsistencies
   and documentation/code mismatches. Mocked/automated evidence is distinguished
   from live backend and native/device checks; a failing check remains reported.
5. **Human review.** AI output was reviewed before acceptance. A generated commit,
   push or deployment was not treated as approval; final product decisions
   remained with the development team.

Substantial AI-assisted tasks, outputs and decisions are recorded in
[docs/AI_LOG.md](docs/AI_LOG.md).

## Development

Use Node.js 22.13+ (Node 24 recommended for the node:sqlite test harness), npm,
Java 17 and Android SDK 36 with NDK 27.1.12297006 for local Android builds.

```sh
npm ci
```

Read SPEC for expected behavior, DESIGN before architecture/data changes and AGENTS
before AI-assisted changes. Implement the smallest scoped change, run relevant
tests, and use the full verification sequence below for cross-cutting changes.
Review the diff, localization, migrations and secrets before committing. Commit
only after human review; pushing and deployment are separate actions.

## Environment

Create `.env` based on `.env.example`.

Required variables:

```env
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

Only the public Supabase URL and publishable key belong in the mobile environment.

Never place administrative or server-side Supabase credentials inside the application.

---

# Development Build

SmartPantry uses native Expo modules and should be tested with an **Expo Development Build**, not Expo Go.

### Build Android

```bash
npm run android
```

### Start Metro

```bash
npm start -- --dev-client
```

---

# Android Release

Current native identity from `app.json`:

```text
SmartPantry 1.0.1
versionCode 2
package: com.nerorebel.smartpantry
scheme: smartpantry
```

App configuration, package metadata, lockfile root metadata and the release test
are aligned to **1.0.1**, with Android versionCode **2**. This retains the intentional
app version bump from commit `28945b1` after the original 1.0.0 release.

The checked-in local Gradle workflow generates native configuration, then builds
both APK and AAB:

```powershell
npm run android:prepare
npm run android:release
```

Artifacts are written under:

```text
android/app/build/outputs/apk/release/
android/app/build/outputs/bundle/release/
```

Without supplied upload-signing environment settings, the script produces unsigned
verification artifacts, not installable/publishable releases. Signed upgrades must
use the same production/upload keystore. See [release setup](docs/release-readiness.md)
for signing variables and native prerequisites; its original version table is a
historical audit, not the current version. No build or deployment is implied by
running the documentation checks below.

---

# Project Structure

```text
SmartPantry/
│
├── assets/
│   └── images/
│
├── docs/
│
├── plugins/
│
├── scripts/
│
├── src/
│   ├── api/
│   ├── app/
│   ├── auth/
│   ├── components/
│   ├── constants/
│   ├── data/
│   ├── db/
│   ├── hooks/
│   ├── i18n/
│   ├── lib/
│   ├── services/
│   ├── sync/
│   ├── theme/
│   ├── types/
│   └── utils/
│
├── supabase/
│   └── functions/
│
├── tests/
│
├── app.json
├── package.json
└── project.md
```

# Security

SmartPantry follows several security principles:

- Passwords are managed by Supabase Auth
- SmartPantry never stores passwords
- The mobile application contains only the Supabase publishable key
- Service-role credentials remain server-side
- Row Level Security protects cloud records
- Storage policies protect avatars
- Account deletion runs through a server-side Edge Function
- `.env` files are excluded from Git
- Android keystores are excluded from Git
- APK/AAB build artifacts are excluded from Git

---

# External Services

### Open Food Facts

Used for:

- Barcode product lookup
- Product-name fallback search

Product availability depends on the Open Food Facts community database and may vary by country or product.

### TheMealDB

Used for:

- Recipe discovery
- Recipe search
- Categories
- Recipe details

### Supabase

Used for:

- Authentication
- PostgreSQL cloud storage
- Avatar storage
- Edge Functions
- Offline-first synchronization backend

---

# Project Status

### Implemented functionality

Authentication uses Supabase email/password and Google OAuth. SQLite remains the
runtime data source for a restored, locally prepared account; cloud sync merges
owned records without making core CRUD depend on connectivity. Sync runs on account
activation, foreground, debounced local changes and manual Sync now. There is no
OS background job or guaranteed reconnect trigger after bounded retries expire.

Languages are English (`en`), Slovak (`sk`), Russian (`ru`), Ukrainian (`uk`) and
Hungarian (`hu`). Appearance includes Light/Dark/System, High Contrast and five
accent colors.

| Feature | Status |
|---|:---:|
| Inventory | ✅ |
| Barcode Scanner | ✅ |
| Open Food Facts | ✅ |
| Recipes | ✅ |
| Pantry Matching | ✅ |
| Shopping List | ✅ |
| Product History | ✅ |
| Statistics | ✅ |
| Notifications | ✅ |
| Google Authentication | ✅ |
| Email Authentication | ✅ |
| Profile | ✅ |
| Avatar Upload | ✅ |
| Password Management | ✅ |
| Change Email | ✅ |
| Delete Account | ✅ |
| Offline Mode | ✅ |
| Cloud Sync | ✅ |
| Account Isolation | ✅ |
| Localization | ✅ |
| Themes | ✅ |
| Android Release | Local APK/AAB workflow; version alignment and release QA still required |

---

## How to verify

After `npm ci` and environment setup, run the checked-in commands from the project
root. The dependency check reports Expo SDK compatibility without upgrading packages;
the security check scans working-tree files and reachable Git history for its known
credential patterns, not every possible privacy/security issue.

```sh
npm run typecheck
npm run lint
npm test
npm run check:dependencies
npm run check:security
git diff --check
```

Use the case IDs in [SPEC](SPEC.md) to record fixtures, observations and PASS/FAIL
(or BLOCKED). [DESIGN's verification section](DESIGN.md#11-verification-and-deployment-prerequisites)
maps automated suites to their evidence limits. Tests cover auth/account management,
avatars, migrations/CRUD, sync/isolation/conflicts, API mapping, matching, reminders,
system UI and release configuration. Record the actual results for the current
checkout; do not change unrelated product code to hide a failing check.

Native camera, notifications, auth links and Android keyboard/gesture behavior need
a native build/device test. Automated tests do not establish deployed Supabase RLS,
provider settings, SMTP/email delivery or OS notification delivery. Confirm those
separately with disposable accounts using the linked auth, sync and release guides.

---

# Known Limitations

- Synchronization currently uses whole-row Last Write Wins conflict resolution.
- Device clock differences may influence synchronization conflict resolution.
- Simultaneous offline lifecycle actions on multiple devices may create duplicate history events.
- Open Food Facts does not contain every commercial product.
- Recipe ingredient matching currently uses lightweight normalization rather than advanced NLP.
- iOS has not yet received the same level of physical-device testing as Android.

---

# Future Improvements

Potential future development:

- 🤖 AI-generated recipes
- 🥗 Nutrition information
- ❤️ Favorite recipes
- 🧠 Improved ingredient matching
- 📊 Advanced analytics
- 👋 User onboarding
- 🔄 Advanced synchronization conflict handling
- 🍎 Full iOS release

---

# License

This project is licensed under the **MIT License**.

See [`LICENSE`](LICENSE) for details.

---

<div align="center">

<img src="assets/images/icon.png" width="80" alt="SmartPantry"/>

### SmartPantry

**Keep track. Waste less. Cook smarter.**

<br/>

[![Download Android APK](https://img.shields.io/badge/Download_Android_APK-FF8A00?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NeroRebel/SmartPantry/releases/latest/download/SmartPantry.apk)

</div>
