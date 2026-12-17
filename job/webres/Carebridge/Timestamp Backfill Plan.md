# Backfill breakdown (local copy of prod DB, 2026-12-17)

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
