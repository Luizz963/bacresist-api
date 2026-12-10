# bacresist-api — BacResist_IA Surveillance API

Java/Spring Boot back-end for **genomic surveillance of carbapenem resistance in hospitals**. Laboratories upload bacterial genomes, the API sends each one to the [AI inference engine](https://github.com/Luizz963/bacresist-inference), and turns the per-sample results into **outbreak alerts per hospital unit**. Every laboratory sees only its own data.

> **Scope note:** research and portfolio project (undergraduate thesis in progress). It is not a certified medical device and is not intended to guide individual patient treatment. See [Regulatory framing](#regulatory-framing).

## How it fits together

```
Laboratory (signed in)
   │  POST /api/v1/genomes/analyze   (.fasta/.fna + hospital + unit)
   ▼
bacresist-api  ──────────────►  MinIO / S3        stores the raw genome
   │
   │  async: POST /predict {fileKey}   (X-Internal-Key)
   ▼
bacresist-inference (Python)  ──►  AMRFinderPlus gene detection + XGBoost probability
   │
   ▼
Report            internal, per sample — never returned by any endpoint
   │
   ▼
SurveillanceAlert aggregated per hospital unit and time window — what the dashboard shows
```

| Repository | What it is |
|---|---|
| **bacresist-api** (this one) | Accounts, uploads, storage, aggregation, alerts, dashboard API |
| [bacresist-inference](https://github.com/Luizz963/bacresist-inference) | Python/FastAPI service: gene detection and ML signal for one genome |

## Tech stack

- **Java 21 + Spring Boot 4.1** — REST API
- **Spring Security + JWT** (`java-jwt`) — stateless sign-in; tokens last 2 hours
- **Spring Data JPA + MySQL 8** — persistence, scoped to the signed-in laboratory
- **Flyway** — 13 versioned database migrations
- **S3-compatible storage** (AWS SDK) — raw genome files (MinIO locally)
- **springdoc-openapi** — Swagger UI
- **Async processing** — analysis runs in the background; uploads return `202 Accepted`
- **Docker Compose** — MySQL, MinIO, the inference engine and the API in one command

## Getting started

Requirements: Docker and Docker Compose. The inference engine is built automatically from its GitHub repository; nothing else to download.

```bash
git clone https://github.com/Luizz963/bacresist-api.git
cd bacresist-api/project
cp .env.example .env      # fill in every value
docker compose up --build
```

The first build takes a while: the inference image installs AMRFinderPlus and downloads its database.

| Service | Address |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/bacteria-resistant.html |
| MinIO console | http://localhost:9001 |
| MySQL | localhost:3308 |

### Configuration (`project/.env`)

| Variable | What it is |
|---|---|
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | MinIO credentials (the secret needs at least 8 characters) |
| `S3_ENDPOINT`, `S3_BUCKET` | Storage address and bucket (defaults work with Compose) |
| `DB_ROOT_PASSWORD`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL |
| `BACRESIST_INTERNAL_KEY` | Shared secret between this API and the inference engine. Use a long random value |
| `JWT_SECRET` | Signs sign-in tokens. At least 32 random characters |
| `PYTHON_AI_BUILD_CONTEXT` | Optional: build the inference engine from a local folder instead of GitHub |

`.env` is in `.gitignore`. Never commit it.

To run the API outside Docker (with MySQL and MinIO already running), copy `application-local.properties.example` to `application-local.properties`, fill it in, and run `./mvnw spring-boot:run` from `project/`.

### Try it

```bash
# 1. Create a laboratory account (taxId must be a valid CNPJ; the password needs
#    8+ characters with upper case, lower case, a number and a symbol)
curl -X POST http://localhost:8080/auth/register -H "Content-Type: application/json" \
  -d '{"taxId":"11222333000181","password":"<your-password>","name":"Lab Demo","email":"lab@example.com"}'

# 2. Sign in and copy the token
curl -X POST http://localhost:8080/auth/login -H "Content-Type: application/json" \
  -d '{"taxId":"11222333000181","password":"<your-password>"}'

# 3. Upload a genome
curl -X POST http://localhost:8080/api/v1/genomes/analyze -H "Authorization: Bearer <token>" \
  -F "file=@sample.fna" -F "hospitalName=Hospital Demo" -F "hospitalUnit=UTI Adulto" \
  -F "organism=Klebsiella pneumoniae"

# 4. A few seconds later, see the result
curl http://localhost:8080/api/v1/dashboard/recent -H "Authorization: Bearer <token>"
```

Or do the same from the Swagger UI.

## Endpoints

All `/api/v1` endpoints need `Authorization: Bearer <token>`.

| Method | Path | Purpose | Exposure level |
|---|---|---|---|
| `POST` | `/auth/register`, `/auth/login` | Create a laboratory account, get a token | Public |
| `POST` | `/auth/forgot-password`, `/auth/reset-password` | Password reset by email. Without SMTP configured, the reset link is printed to the server log instead | Public |
| `POST` | `/api/v1/genomes/analyze` | Upload one or more genome files for a hospital/unit; analysis runs in the background | Write, per-sample input |
| `GET` | `/api/v1/genomes/surveillance` | Paginated outbreak alerts for a date range | Aggregated only |
| `GET` | `/api/v1/surveillance/overview` | Weekly resistance curve, alert windows and summary | Aggregated only |
| `GET` | `/api/v1/dashboard/stats` | Consolidated statistics for the laboratory | Aggregated only |
| `GET` | `/api/v1/dashboard/recent` | Recent samples: date, unit, gene, confidence level, resistant flag, status | Per-sample — no raw ML score, no patient identity |
| `GET` | `/api/v1/dashboard/beds` | Latest sample per hospital unit in the last 7 days. A unit named "Leito N" is shown as bed N | Per-unit — no patient identity |
| `GET` | `/api/v1/reports/pending` | Samples waiting for clinical feedback | Per-sample |
| `PUT` | `/api/v1/reports/{id}/feedback` | Record whether the lab confirmed the sample as resistant | Write |
| `GET` `POST` `PUT` `DELETE` | `/api/v1/units`, `/api/v1/units/{id}` | Manage hospital units | Configuration |
| `GET` `PUT` | `/api/v1/settings` | Institution details and alert settings (with change log) | Configuration |

## How alerts work today

After each sample is analyzed, `SurveillanceAggregationService` recomputes the alert for that laboratory + hospital unit over a rolling window:

1. **High-confidence resistant samples:** samples in the window where the engine's `mlSignal` is 1 **and** its ML probability is at least the minimum confidence.
2. **Prevalence:** high-confidence resistant samples ÷ all samples of the unit in the window.
3. **Alert** when both hold: count ≥ minimum samples **and** prevalence ≥ threshold.

Each institution can tune the rule in `/api/v1/settings`. Defaults:

| Setting | Default |
|---|---|
| Window | 7 days |
| Minimum high-confidence resistant samples | 3 |
| Minimum ML probability for a sample to count | 85% |
| Prevalence threshold | 50% |

The rule uses **only the ML probability**. Gene detection (AMRFinderPlus) and the three-tier confidence level (`ALTA`/`INVESTIGAR`/`BAIXA`) are stored and shown on the dashboard, but they don't trigger alerts. In the companion research, an explicit mechanism rule (carbapenemase, or ESBL/AmpC plus an altered porin) beat the ML model for *K. pneumoniae*, so bringing gene detection into the alert rule is the first roadmap item. A historical-baseline or statistical test (similar to SaTScan) is planned after that.

## Security

- **Tenant isolation, two layers:** repository methods take the signed-in laboratory as a parameter, and `TenantFilterAspect` turns on a Hibernate filter for `Report` and `SurveillanceAlert` on every controller call.
- **No per-sample raw data leaves the API:** no endpoint returns the `Report` entity, and no response includes the raw ML probability or patient identity.
- **Secrets come only from environment variables** (`.env`, never committed). The link to the inference engine is protected by `BACRESIST_INTERNAL_KEY`, and the engine is meant to stay on the internal Docker network.
- **Passwords** are stored with BCrypt and must meet a strength rule (`@StrongPassword`).
- **Dependencies** are checked by Dependabot and CodeQL on GitHub.

Found a security problem? Please report it privately: **Security → Report a vulnerability** on this repository.

## Tests

```bash
cd project
./mvnw test
```

The current suite is one context-load test: it starts the whole application and applies every Flyway migration. It needs MySQL on `localhost:3308` with the user and password in `src/test/resources/application.properties`. To use another database, pass `-Dspring.datasource.url=...` and `-Dspring.flyway.url=...`.

## Project structure

```
project/src/main/java/com/bacteria_resistant/project
├── config          Async, CORS, OpenAPI, RestTemplate, S3
│   └── security    SecurityConfig, SecurityFilter, TenantFilterAspect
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
│   ├── genome      GenomeIngestionService, AsyncAnalysisService, MotorGenomicoService (engine client)
│   └── surveillance SurveillanceAggregationService, SurveillanceOverviewService,
│                   DashboardService, FeedbackService, HospitalUnitService
├── util            CnpjUtils
└── validation      @Cnpj and @StrongPassword validators
```

### Database migrations (Flyway)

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

## Regulatory framing

This service is designed for **aggregated epidemiological surveillance**, not individual clinical diagnostics. Under Brazilian regulation (ANVISA RDC 657/2022), software that processes epidemiological data without an individual diagnostic or therapeutic purpose is outside the medical device software regime. Accordingly:

- `Report` (per-sample raw result) is internal: no controller serializes it in an HTTP response.
- Only `SurveillanceAlert` (aggregated by hospital unit and time window) and reviewed per-sample summary fields (unit, gene, confidence level — never a raw probability or patient identity) reach the hospital-facing views.
- No endpoint accepts or stores patient-identifying information: samples are tracked by laboratory, hospital and unit only.

This is a design principle, not a legal guarantee. Any commercial use should be reviewed with qualified regulatory and legal counsel.

## Status / Roadmap

Academic project, not production-ready.

- [x] Multi-tenant authentication and data isolation
- [x] Async genome ingestion and analysis pipeline
- [x] Internal vs. aggregated data separation (`Report` vs. `SurveillanceAlert`)
- [x] Paginated surveillance alert endpoint
- [x] `RecentSampleDTO` exposes no raw ML probability or patient-identifying data
- [ ] Use gene detection and the three-tier confidence level in the alert rule, not only the ML probability
- [ ] Replace the fixed-threshold alert rule with historical-baseline or statistical-test-based detection
- [ ] Real bed registry (today the bed view is derived from hospital unit names)
- [ ] Automated tests beyond the context-load test
- [ ] Validation against real clinical antibiogram data with a partner institution

## License

[MIT](LICENSE)

## Author

Luiz — Data Science & AI student, backend developer.
