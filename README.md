# CreditLift — Personal Credit Health Assistant

CreditLift is a dark-first FinTech Android application built with **Flutter, Dart, Supabase, Riverpod, go_router, fl_chart, and the Gemini Developer REST API**.

It helps users understand, monitor, manage, and responsibly improve their credit health — supporting **existing credit users**, **new-to-credit users** (students / first-time earners with no salary slip), and **upcoming loan applicants**.

---

## Key Features (Phases 1–8)

- **Authentication & Profile (Phase 1):** Supabase Auth email/password signup, login, forgot/reset password (Android deep link `creditlift://auth-callback`), change password, session persistence, protected routing, and live profile view/edit.
- **Main Dashboard & Financial Management (Phase 2):** 5-tab Material 3 shell (`Home`, `Credit`, `Payments`, `Planner`, `Profile`), optional 5-step onboarding, dynamic INR metrics, credit card & loan CRUD (preserves closed accounts), income/expense management, manual score entry, New-to-Credit experience, and **Guidance / Learn & Improve** (6 categories, search, filters, Supabase-persisted bookmarks).
- **Credit Health Analysis & Action Plan (Phase 3):** Rule-based analyzer covering utilization (active revolving cards only), payment history consistency, credit age, recorded enquiries, credit mix, and Key Insights (*Observed → Why it matters → What to do next*). Deduplicated Personalized Action Plan (`rule_key`) persisted in Supabase, plus a visual **New-to-Credit Timeline** (covering FD-backed secured cards without salary slips).
- **Smart Repayment & EMI Management (Phase 4):** Payment KPI summary, filters, lightweight monthly calendar view, credit card bills & loan EMIs, atomic `record_repayment_payment` Postgres RPC (**never reduces loan principal by full EMI**), minimum-due educational warnings, payment history, and persisted reminder preferences (`0 / 1 / 3` days before due).
- **Interactive Credit Score Simulator (Phase 5):** 8 pure, non-mutating what-if scenarios (*Reduce Balance, Clear Overdue, Close Card, New Card, New Loan, Increase Spending, Multiple Applications, Payment Consistency*) with Current vs. Simulated comparison and explicit save-to-Supabase support. **Zero invented score-point predictions.**
- **Cash-Flow Analysis & EMI Shortfall Predictor (Phase 6):** 7/30/90-day projection engine with month-end recurrence clamping (`Jan 31 → Feb 28 → Mar 31`), `fl_chart` line chart, EMI deduplication, paid-repayment exclusion, early shortfall warnings, and 5 non-destructive what-if scenarios.
- **Loan Readiness Planner & 6-Month Sandbox (Phase 7):** Goal tracking (*Home, Vehicle, Personal, Education, Other*), app-defined educational readiness estimate, customizable checklists persisted in Supabase, and interactive 6-month New-to-Credit milestone roadmap linked to Guidance articles.
- **AI Credit Coach (Phase 8):** Direct Gemini Developer REST API integration (`gemini-flash-lite-latest` default, ~1–2s replies) with privacy-safe minimum financial context (no email, phone, or DOB), strict financial safety instructions, concise point-to-point formatted output, retry/error handling, and Supabase chat history persistence.

---

## Tech Stack

- **Frontend:** Flutter `3.41.7`, Dart `3.11.5`, Material 3
- **State Management:** `flutter_riverpod` (Riverpod 3)
- **Navigation:** `go_router`
- **Charts:** `fl_chart`
- **Formatting:** `intl` (`en_IN` INR currency & dates)
- **HTTP:** `http`
- **Backend:** Supabase Auth + PostgreSQL + Row Level Security (RLS)
- **AI:** Direct Gemini Developer REST API (`x-goog-api-key` header)

---

## Architecture Overview

Feature-based clean separation of concerns:

```text
lib/
  main.dart
  app/
    creditlift_app.dart
    router/app_router.dart
  core/
    config/app_config.dart       # --dart-define compile-time config
    constants/app_constants.dart
    theme/                       # Dark navy/teal Material 3 theme
    utils/                       # INR formatters & validators
    widgets/                     # Reusable buttons, fields, banners, loaders
  services/
    supabase_service.dart
  features/
    auth/
    profile/
    shell/                       # 5-tab Material 3 NavigationBar
    onboarding/
    dashboard/
    finance/                     # Accounts, cashflow, scores, dashboard calculator
    credit/                      # Credit Health Analyzer + upgraded Credit tab
    action_plan/                 # Rule-based recommendation engine + persistence
    payments/                    # Repayments, RPC workflow, calendar, history
    simulator/                   # 8 non-mutating what-if scenario handlers
    cashflow/                    # 7/30/90-day projection engine + fl_chart UI
    loan_readiness/              # Goals, readiness estimate, custom checklists
    sandbox/                     # 6-month New-to-Credit milestone roadmap
    guidance/                    # Indian credit education + bookmarks + timeline
    ai_coach/                    # Direct Gemini REST client + Supabase chat history
supabase/sql/
  01_profiles_trigger_and_rls.sql
  02_phase2_migration.sql
  03_phase3_migration.sql
  04_phase4_migration.sql
  05_phase5_migration.sql
  06_phase6_migration.sql
  07_phase7_migration.sql
  08_phase8_migration.sql
```

---

## Supabase Configuration & Migrations

1. Create a Supabase project and run the **idempotent, non-destructive** SQL scripts in **Supabase Dashboard → SQL Editor** in order:
   - `supabase/sql/01_profiles_trigger_and_rls.sql`
   - `supabase/sql/02_phase2_migration.sql`
   - `supabase/sql/03_phase3_migration.sql`
   - `supabase/sql/04_phase4_migration.sql`
   - `supabase/sql/05_phase5_migration.sql`
   - `supabase/sql/06_phase6_migration.sql`
   - `supabase/sql/07_phase7_migration.sql`
   - `supabase/sql/08_phase8_migration.sql`
2. Under **Authentication → URL Configuration → Redirect URLs**, add:
   ```text
   creditlift://auth-callback
   ```
3. **RLS Security:** Every user-owned table enables Row Level Security scoped to `auth.uid()`. `ai_messages` additionally verifies ownership of the parent `ai_conversations` row on insert. The Supabase **service-role key** is never used in Flutter.

---

## Run & Build Commands

### Run (Debug)

```powershell
flutter run `
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co `
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY `
  --dart-define=GEMINI_API_KEY=YOUR_GEMINI_API_KEY `
  --dart-define=GEMINI_MODEL=gemini-flash-lite-latest
```

### Automated Tests & Static Analysis

```powershell
flutter pub get
dart format lib test
flutter analyze
flutter test
```

### Android Artifacts

```powershell
# Debug APK
flutter build apk --debug --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_PUBLISHABLE_KEY=... --dart-define=GEMINI_MODEL=gemini-flash-lite-latest

# Release APK (currently signed with debug key for prototype testing)
flutter build apk --release --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_PUBLISHABLE_KEY=... --dart-define=GEMINI_MODEL=gemini-flash-lite-latest

# Android App Bundle (AAB)
flutter build appbundle --release --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_PUBLISHABLE_KEY=... --dart-define=GEMINI_MODEL=gemini-flash-lite-latest
```

> **Release Signing Note:** For Google Play distribution, generate a private upload keystore (`keytool`), configure `android/key.properties` (excluded from Git), and reference it from `android/app/build.gradle.kts`. Never commit keystores or passwords.

---

## Data Transparency & Provenance

CreditLift strictly distinguishes:
- **Bureau-verified data (`bureau_api`):** Reserved for future authorized bureau integrations — not active in this prototype.
- **User-entered data (`manual`):** Entered directly by the authenticated user.
- **Demo data (`demo`):** Seeded demonstration records for interview walkthroughs.
- **Calculated indicators:** App-defined educational summaries (Credit Health indicator, Loan Readiness indicator, utilization %) — **NOT official CIBIL scores or loan approval probabilities**.
- **Hypothetical simulations:** Read-only what-if comparisons — never modify real financial records.

---

## Known Limitations (Prototype vs. Production)

1. **Direct Gemini API Key in APK:** Compile-time `--dart-define` does **not** protect secrets embedded in a distributed APK. This is an intentional interview-prototype shortcut. Production deployments must proxy LLM calls through a secure backend or Firebase AI Logic and rotate any exposed keys.
2. **OS-Level Background Push Notifications:** `ReminderService` persists reminder preferences and computes exact trigger dates, cancels on payment, and shows in-app overdue alerts — wiring `flutter_local_notifications` + Android 13+ `POST_NOTIFICATIONS` + Gradle desugaring is planned as a production enhancement.
3. **Manual Financial Data Only:** No live CIBIL/Experian bureau API, Account Aggregator bank sync, or real payment gateway transfers.
4. **Release Signing:** `android/app/build.gradle.kts` currently uses debug signing for local release builds.
