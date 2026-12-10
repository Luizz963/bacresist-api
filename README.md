# bacresist-api — BacResist_IA Surveillance API

Java/Spring Boot back-end responsible for genome ingestion, multi-tenant data isolation, orchestration of the AI inference engine, and aggregated outbreak-surveillance alerting for hospital clients.

> **Scope note:** this service is part of a research and portfolio project exploring genomic surveillance of antimicrobial resistance (AMR) in hospital settings. It is not a certified medical device and is not intended to guide individual patient treatment decisions. See [Regulatory framing](#regulatory-framing) below.

## Overview

Laboratories (own or third-party sequencing providers acting on behalf of a hospital) upload bacterial genome files (`.fasta`/`.fna`) through this API. The service stores the file, sends it to the [AI inference engine](#related-components) for analysis, persists the raw per-sample result internally, and periodically aggregates results by hospital unit and time window into surveillance alerts — the only data ever exposed to the client-facing dashboard.

## Architecture / data flow

```
Laboratory (authenticated)
   │  multipart upload (.fasta/.fna) + hospitalName + hospitalUnit
   ▼
POST /api/v1/genomes/analyze  (GenomaController)
   │  202 Accepted — processing is asynchronous
   ▼
GenomeIngestionService
   │  stores raw file (StorageService → S3)
   ▼
AsyncAnalysisService
   │  calls the AI inference engine (MotorGenomicoService → FastAPI /predict)
   ▼
Report  (internal entity — never exposed via a public endpoint)
   │
   ▼
SurveillanceAggregationService
   │  aggregates Report rows by laboratory + hospital unit + time window
   ▼
SurveillanceAlert  (exposed entity — aggregated only)
   │
   ▼
GET /api/v1/genomes/surveillance   →  paginated outbreak alerts
GET /api/v1/dashboard/stats        →  consolidated stats
GET /api/v1/dashboard/recent       →  recent samples (unit/gene/confidence level, no raw ML score)
```

## Tech stack

- **Java 21 + Spring Boot** — REST API
- **Spring Security** (`SecurityConfig`, `SecurityFilter`) — stateless token-based authentication (`TokenService`, `AuthenticationService`)
- **Spring Data JPA + MySQL 8** — persistence, with every query scoped to the authenticated laboratory (`TenantFilterAspect`)
- **Flyway** — versioned database migrations
- **S3-compatible storage** (`AwsS3Config`, `StorageService`) — raw genome file storage (MinIO locally)
- **springdoc-openapi** (`OpenApiConfig`) — API documentation (Swagger UI)
- **Async processing** (`AsyncConfig`, `AsyncAnalysisService`) — non-blocking genome analysis pipeline
- **RestTemplate** (`RestTemplateConfig`, `MotorGenomicoService`) — HTTP client to the Python inference engine
- **Docker Compose** — MySQL, MinIO, the inference engine and the API in one command

## Getting started

Requirements: Docker and Docker Compose. The AI inference engine is built automatically from its GitHub repository, [bacresist-inference](https://github.com/Luizz963/bacresist-inference). To use a local copy instead, set `PYTHON_AI_BUILD_CONTEXT` in `.env` to its folder.

```bash
git clone https://github.com/Luizz963/bacresist-api.git
cd bacresist-api/project
cp .env.example .env      # fill in the values (JWT_SECRET needs at least 32 random characters)
docker compose up --build
```

| Service | Address |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/bacteria-resistant.html |
| MinIO console | http://localhost:9001 |
| MySQL | localhost:3308 |

To run the API outside Docker (with MySQL and MinIO already running), copy `application-local.properties.example` to `application-local.properties`, fill it in, and run `./mvnw spring-boot:run` from `project/`. Secrets always come from environment variables or that local file; neither is committed.

## Project structure

```
com.bacteria_resistant.project
├── config          Async, CORS, OpenAPI, RestTemplate, S3, tenant filter aspect
│   └── security    SecurityConfig, SecurityFilter
├── controller      Auth, Genoma, Dashboard, Surveillance, Report, HospitalUnit, Settings
├── dto             request / response / settings DTOs
├── exception       GlobalExceptionHandler and domain exceptions
├── mapper          ReportMapper
├── model           Laboratory, Report, SurveillanceAlert, HospitalUnit, PasswordResetToken
│   ├── enums       ReportStatus
│   └── settings    InstitutionSettings, SettingsChangeLog
├── repository      one Spring Data repository per entity
├── service         EmailService, RegistrationService, SettingsService, StorageService
│   ├── auth        AuthenticationService, PasswordResetService, TokenService
│   ├── genome      GenomeIngestionService, AsyncAnalysisService, MotorGenomicoService (AI engine client)
│   └── surveillance SurveillanceAggregationService, SurveillanceOverviewService,
│                   DashboardService, FeedbackService, HospitalUnitService
├── util            CnpjUtils
└── validation      @Cnpj and @StrongPassword validators
```

## Endpoints

All `/api/v1` endpoints require a valid token and resolve the calling `Laboratory` via `@AuthenticationPrincipal`. Tenant isolation has two layers: repository methods take the laboratory as a parameter, and `TenantFilterAspect` turns on a Hibernate filter on every controller call. That filter is declared on `Report` and `SurveillanceAlert`, the two entities that hold sample data.

| Method | Path | Purpose | Exposure level |
|---|---|---|---|
| `POST` | `/auth/register`, `/auth/login` | Create a laboratory account, get a token | Public |
| `POST` | `/auth/forgot-password`, `/auth/reset-password` | Password reset by email. Without SMTP configured, the reset link is printed to the server log instead | Public |
| `POST` | `/api/v1/genomes/analyze` | Upload one or more genome files for a given hospital/unit; triggers async analysis | Write, per-sample input |
| `GET` | `/api/v1/genomes/surveillance` | Paginated outbreak alerts for a date range | Aggregated only |
| `GET` | `/api/v1/surveillance/overview` | Weekly resistance curve, alert windows and summary | Aggregated only |
| `GET` | `/api/v1/dashboard/stats` | Consolidated statistics for the authenticated laboratory | Aggregated only |
| `GET` | `/api/v1/dashboard/recent` | Recent processed samples: date, unit, gene, confidence level, resistant flag, status | Per-sample — no raw ML score, no patient identity |
| `GET` | `/api/v1/dashboard/beds` | Latest sample per hospital unit in the last 7 days. A unit named "Leito N" is shown as bed N | Per-unit — no patient identity |
| `GET` | `/api/v1/reports/pending` | Samples waiting for clinical feedback | Per-sample |
| `PUT` | `/api/v1/reports/{id}/feedback` | Record whether the lab confirmed the sample as resistant | Write |
| `GET` `POST` `PUT` `DELETE` | `/api/v1/units`, `/api/v1/units/{id}` | Manage hospital units | Configuration |
| `GET` `PUT` | `/api/v1/settings` | Alert settings for the institution (with change log) | Configuration |

## Database migrations (Flyway)

| Version | Change |
|---|---|
| `V1` | `tb_laboratories` (tenant accounts) |
| `V2` | `tb_reports` (internal, per-sample raw analysis results) |
| `V3` | hospital and gene columns on `tb_reports` |
| `V4` | `tb_surveillance_alerts` (aggregated, client-facing) |
| `V5` | renames the ampicillin column to a generic `resistance_signal` |
| `V6` | laboratory name |
| `V7` | phenotype confirmation columns (clinical feedback) |
| `V8` | confidence level on reports |
| `V9` | email and password reset token |
| `V10` | `tb_institution_settings` (alert configuration per institution) |
| `V11` | `tb_settings_change_log` (audit of settings changes) |
| `V12` | organism on reports |
| `V13` | `tb_hospital_units` |

## Current aggregation logic

After each sample is analyzed, `SurveillanceAggregationService` recomputes the alert for that laboratory + hospital unit over a rolling window:

1. **High-confidence resistant samples:** samples in the window where the AI engine's `mlSignal` is 1 **and** its ML probability is at least the minimum confidence.
2. **Prevalence:** high-confidence resistant samples ÷ all samples of the unit in the window.
3. **Alert** when both hold: count ≥ minimum samples **and** prevalence ≥ threshold.

Each institution can tune the rule in `/api/v1/settings`; the defaults are:

| Setting | Default |
|---|---|
| Window | 7 days |
| Minimum high-confidence resistant samples | 3 |
| Minimum ML probability for a sample to count | 85% |
| Prevalence threshold | 50% |

Today the rule uses **only the ML probability**. The known-gene detection (AMRFinderPlus) and the three-tier confidence level (`ALTA`/`INVESTIGAR`/`BAIXA`) are stored and shown on the dashboard, but they don't trigger alerts. In the companion research, an explicit mechanism rule (carbapenemase, or ESBL/AmpC plus an altered porin) beat the ML model for *K. pneumoniae*, so bringing gene detection into the alert rule is the first item on the roadmap.

This is a deliberately simple first rule. A more robust version — comparing current prevalence against each unit's historical baseline, or a proper statistical test (similar to SaTScan's approach) — is a planned improvement, not yet implemented. See [Roadmap](#status--roadmap).

## Regulatory framing

This service is designed to operate within the scope of **aggregated epidemiological surveillance**, not individual clinical diagnostics. Per Brazilian regulation (ANVISA RDC 657/2022), software that processes demographic/epidemiological medical data without an individual diagnostic or therapeutic purpose is excluded from the medical device software regime. Accordingly:

- `Report` (per-sample raw result) is an internal entity — no controller in this codebase should ever serialize it directly in an HTTP response.
- Only `SurveillanceAlert` (aggregated by hospital unit and time window) and reviewed per-sample summary fields (unit, gene, confidence level — never a raw probability score or patient identity) are meant to reach a hospital-facing view.
- No endpoint accepts or stores patient-identifying information — samples are tracked by laboratory, hospital, and unit only.

This is a design principle, not a legal guarantee — any commercial use should be reviewed with qualified regulatory and legal counsel.

## Related components

- **AI inference engine** — Python/FastAPI service (`bacresist-inference`) that performs known-gene detection (AMRFinderPlus) and the ML pattern signal (XGBoost), called internally via `MotorGenomicoService`. Repository: [Luizz963/bacresist-inference](https://github.com/Luizz963/bacresist-inference).

## Status / Roadmap

Active development / academic project (undergraduate thesis in progress). Not production-ready.

- [x] Multi-tenant authentication and data isolation (Spring Security + `@AuthenticationPrincipal`)
- [x] Async genome ingestion and analysis pipeline
- [x] Internal vs. aggregated data separation (`Report` vs. `SurveillanceAlert`)
- [x] Paginated surveillance alert endpoint
- [x] `RecentSampleDTO` exposes no raw ML probability or patient-identifying data
- [ ] Use gene detection and the three-tier confidence level (`ALTA`/`INVESTIGAR`/`BAIXA`) in the alert rule, not only the ML probability
- [ ] Replace fixed-threshold alert rule with historical-baseline or statistical-test-based detection
- [ ] Real bed registry (today the bed view is derived from hospital unit names)
- [ ] Automated tests beyond the Spring context-load test
- [ ] Validation against real clinical antibiogram data with a partner institution

## License

[MIT](LICENSE)

## Author

Luiz — Data Science & AI student, backend developer.
