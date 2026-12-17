# Backfilling

Conversion: `CONVERT_TZ(col, 'Australia/Sydney', '+00:00')` in a UTC session, skipping NULLs and the `1970-01-01 00:00:01` sentinel.

## Stage 1: TIMESTAMP Instants written by Laravel

| Table | Columns | Rows each |
|---|---|---|
| notifications | created_at, updated_at | 535,946 |
| audits | created_at, updated_at | 103,889 |
| enquiry_histories | created_at, updated_at | 51,550 |
| enquiry_histories | reminder_sent_at (real values only) | 17,343 |
| enquiry_comments | created_at, updated_at | 27,976 |
| enquiries | created_at, updated_at | 21,710 |
| enquiries | notification_sent_at | 19,538 |
| search_details | created_at, updated_at | 11,824 |
| application_files | created_at, updated_at | 8,515 |
| application_files | deleted_at | 86 |
| application_preferred_locations | created_at, updated_at | 2,638 |
| map_searches | created_at, updated_at | 1,919 |
| applications | created_at, updated_at | 1,991 |
| application_representatives | created_at, updated_at | 1,656 |
| users | created_at, updated_at | 1,141 |
| companies | created_at, updated_at | 924 |
| password_reset_tokens | created_at | 641 |
| user_codes | created_at, updated_at | 620 |
| application_hospital_transfers | created_at | 149 |
| permissions | created_at, updated_at | 57 |
| failed_jobs | failed_at | 26 |
| specific_service_deliveries | created_at, updated_at | 25 |
| roles | created_at, updated_at | 12 |
| room_types | created_at, updated_at | 9 |
| accommodation_types | created_at, updated_at | 4 |

Empty, no work: users.email_verified_at, personal_access_tokens.last_used_at / expires_at.

### Not touched in stage 1
- Mixed join tables (known gaps, decision (a)): facility_user, facilities_relationships, vacancies_relationships, user_groups.
- Legacy tables with no app code: searches_facilities (3.4M rows), searches, searches-results, location_analytics, convatec, emails.
- datetime columns (MySQL does not convert them with the session timezone).
- Civil Dates: date columns and enquiry_histories.admission_date.

## Stage 2: datetime Instants

| Table | Columns | Rows each |
|---|---|---|
| facilities | created_at, updated_at, refreshed_at | 3,495 |
| vacancies | created_at, updated_at | 1,238 |

TIMESTAMP columns need no data change at stage 2, because stage 1 makes them true epoch values.


# Code Changes

Source: local copy of the prod DB and a read of the repo on 2026-12-17.
Decision record: `docs/adr/0055-stage-the-timezone-fix-sydney-session-now-utc-later.md` (proposed).
Column lists: `backfill-breakdown.md`.

## Stage 1: align the DB session to Sydney, add User Timezone

App timezone stays `Australia/Sydney`. One maintenance window per environment (staging first), with an RDS snapshot.

### Data
- Set the MySQL connection `timezone` to `Australia/Sydney`.
- Backfill the Laravel-written `TIMESTAMP` columns (25 tables, `backfill-breakdown.md`) with `CONVERT_TZ(col, 'Australia/Sydney', '+00:00')`.
- Skip NULLs and the `1970-01-01 00:00:01` sentinel in `enquiry_histories.reminder_sent_at`.
- Leave `datetime` columns, Civil Dates, the 4 mixed join tables and the legacy tables alone.

### Code
| Area | Files | Change |
|---|---|---|
| Database config | `config/database.php` | Add the connection `timezone`. |
| Backfill | new Artisan command or migration | Raw SQL per table. Check the `enquiries` and `enquiry_histories` triggers, or disable them for the run. |
| User Timezone column | new migration, `app/Models/User.php` | Add `users.timezone` (nullable, short list of Australian zones). `getTimezone()` reads it and falls back to Sydney. Update `tests/Unit/UserTimezoneTest.php`. |
| Admin setting | user create and edit controller, request and form | System Administrator and Super Admin set it. Validate against the short list. |
| Scheduler | `routes/console.php` (5 commands) | Add `->timezone('Australia/Sydney')` so nothing moves in stage 2. No behaviour change now. |
| Exports and emails | `InventoryCsvWriter`, `FacilitiesInventoryExport`, `EnquiriesExport`, `VacanciesInventoryExport` | Already explicit Sydney (4 places). No change. |
| Reports period bounds | `app/Services/ReportsFilterResolver.php` | Already uses `getTimezone()`. Check only. |
| Audit log display | audit views and exports | Convert to the User Timezone first. |
| Frontend | `resources/js/utils/portal-date-time.ts` and the screens that show Instants | Add one helper that converts with the user timezone. Use it on the audit log and Reports first, then on screens as they are touched. |

Known gap until stage 2: the 5 resource classes still return Sydney strings with no offset (`config('app.timezone')`), so a Perth user sees Sydney time on those screens.

## Stage 2: move the app to UTC

### Data
- Convert `datetime` Instants from Sydney to UTC: `facilities` (`created_at`, `updated_at`, `refreshed_at`) and `vacancies` (`created_at`, `updated_at`), about 4,700 rows.
- `TIMESTAMP` columns need no data change, because stage 1 made them true values.
- Do not convert `enquiry_histories.admission_date` or any `date` column.

### Code
| Area | Files | Change |
|---|---|---|
| App and DB timezone | `config/app.php`, `config/database.php` | `UTC` and `+00:00`. |
| API resources (5 uses of `config('app.timezone')`) | `FacilityResource` (3), `VacancyResource` (1), `MapFacilityResource` (1) | Return ISO 8601 with an offset. |
| Reports raw SQL (13 lines in `ReportsRepository.php`) | lines 899, 901, 906, 916, 974, 1306, 1308 (`DATE_FORMAT` on `created_at`) | Wrap in `CONVERT_TZ(..., '+00:00', user tz)` before grouping by month. |
| | lines 921, 927 (`DATE_FORMAT` on `admission_date`) | No change. It is a Civil Date. |
| | lines 681, 1276, 1514, 1540 (`TIMESTAMPDIFF`) | No change. Differences between two UTC values are correct. |
| Report period bounds | `ReportsFilterResolver` | Convert the user-timezone bounds to UTC before the query. |
| Scheduler | `routes/console.php` | Already pinned to Sydney in stage 1. Check. |
| Exports and emails | 4 export classes, 5 export commands | Keep Sydney. Check the `DateTime`/`now()` in `SendLoginAndSearchCsvExport` and its 3 sibling commands. |
| Other date code | `now()`, `startOfDay()`, `Carbon::parse` in 23 files (see below) | Review each. Not yet reviewed. |
| Frontend | the 17 files listed below | Replace direct `dayjs` or `new Date` formatting with the helper. `print-application.tsx` keeps a fixed Sydney label. |

Files with `now()`, `startOfDay()`, `Carbon::parse` or `new DateTime` (match counts): `FacilityMapListRepository` 9, `ReportsRepository` 5, `ReportsFilterResolver` 3, `FacilityResource` 3, `PasswordResetTokenService` 2, `SourceCredentials` 2, `VacancyController` 2, `MonitorStaleStatusEnquiries` 2, and 1 each in 15 other files (resources, controllers, listeners, export commands, `DashboardFilter`, `CompanyOffboardingExporter`, `S3ObjectStore`, `TwoFAController`).

Frontend files with date code: `BaseLayout`, `history-entry-facts`, `print-application`, `comments-display`, `print-history`, `format-date-of-birth`, `status-transition-modal`, `FileUploadComponent`, `TableFacilities`, `notification-item`, `enquiries-modal`, `applications/form`, `build-date-timeline`, `reports/index`, `StatusRanking`, `LegendList`, `portal-date-time`.

## Not yet checked
- Whether the sentinel `1970-01-01 00:00:01` default still works under a Sydney session.
- Whether the `enquiries` and `enquiry_histories` triggers change derived statuses during the backfill.Wjw
- Each `now()` call site and each frontend file. The tables are counts, not a reviewed list.
- Whether `facilities.refreshed_at` is mixed at creation (its `CURRENT_TIMESTAMP` default writes UTC).
