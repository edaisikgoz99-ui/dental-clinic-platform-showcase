# Dental Clinic App | Engineering Showcase

**Role-separated Flutter application · Patient care · Clinician workspace**

A dental care application built with Flutter, Dart, Riverpod, GoRouter and Supabase. It combines patient-facing treatment workflows, interactive dental charts, appointment management, and clinician-facing patient management.

[Product experience](#product-experience) · [Architecture](#architecture) · [Engineering details](#engineering-details) · [Authorization](#authorization-and-privacy) · [Verification](#verification)

## Product experience

![Patient and clinician workflows](app-role-workflow.svg)

### Patient mobile

| Appointments | Interactive dental chart | Treatment timeline |
| :---: | :---: | :---: |
| <img src="patient_appointments.png" alt="Patient appointments" width="250"> | <img src="patient_dental_chart.png" alt="Interactive dental chart" width="250"> | <img src="patient_treatments.png" alt="Treatment timeline" width="250"> |
| Appointment states and filters | Numbered teeth and treatment indicators | Staged plan and care progress |

### Clinician workspace

![Clinician patient management](clinician_patients_review.png)

The actual responsive Flutter clinician layout was rendered locally in an isolated fixture-based visual test. Search, lifecycle indicators and role-specific navigation are shown. All demo records are synthetic. No patient or clinician identity or private photos are shown.

## Architecture

![Detailed app class and dependency architecture](app-technical-architecture.svg)

| Layer | Implementation |
| --- | --- |
| Mobile UI | Flutter/Dart · separate patient and clinician entrypoints |
| Navigation and state | GoRouter · Riverpod |
| Domain and data | Feature-based presentation, domain and data layers · repositories · DTOs |
| Backend | Supabase Auth and PostgreSQL · row-level security and consent/audit migrations |
| Notifications | Firebase Messaging integration · secure storage |
| Preview | In-memory repositories and synthetic test fixtures; no live clinical backend |

## Engineering details

### Source organization

```text
lib/
  main_patient.dart | main_doctor.dart | main_preview.dart
  core/                         shared services, routing and UI
  features/
    patients/                   presentation · domain · data
    auth/                       repository and remote source
    appointments/               providers, repository, RPC adapter
    consent/                    documents and acceptance
    dental_chart/               tooth state and visual chart
    treatments/                 patient care timeline
supabase/migrations/            application schema, RLS and RPCs
test/                           mapping, authentication and UI tests
```

### Design patterns

| Pattern / decision | Source evidence | Engineering benefit |
| --- | --- | --- |
| Feature-oriented layers | `features/patients/{presentation,domain,data}` | UI, domain entities and data access can change separately. |
| Repository + dependency inversion | `PatientRepository` → `PatientRepositoryImpl` → `PatientRemoteDataSource`; auth, appointment and consent use parallel abstractions | Provider-level substitution makes deterministic previews and tests possible without live services. |
| Constructor / provider DI | `patientRepository(Ref ref)` injects the Supabase-backed data source; Riverpod providers expose repository interfaces | Object construction is separate from the consumer widget. |
| DTO / mapper | `PatientDto.fromJson` and `toEntity()`; separate `LinkedPatientDto` and `ProfileDto` | JSON decoding is isolated from domain entities; immutable Freezed models organize typed state. |
| Observer-style router adapter | `RiverpodRefreshListenable extends ChangeNotifier` bridges auth-state changes to GoRouter | Routing reacts to session changes independently of individual screens. |
| Stateful navigation shell | `StatefulShellRoute.indexedStack` and role-specific routers | Patient tabs and clinician navigation remain separate. |
| Test doubles | `main_preview.dart` overrides auth, profile, patient and self-view repositories with mock implementations | UI verification without production authentication or clinical records. |

This is a feature-based layered implementation with repository abstractions, not a claim that every dependency follows strict Clean Architecture.

### Appointment request and review sequence

![Mobile appointment sequence](app-appointment-sequence.svg)

Patient screen → appointment provider → `AppointmentRepository` → implementation → remote data source → `request_my_appointment`. The RPC validates the authenticated patient's active link before inserting a request and an audit event. Staff approval/rejection uses `review_appointment_request` with a staff role check and audit logging. The own-request cancellation RPC validates ownership.

### Role routing and consent

Separate patient and clinician entrypoints initialize their app-specific providers. The clinician router checks the fetched profile role and signs out unauthorized accounts; this UI boundary complements database authorization, rather than replacing it. Active consent documents and acceptance records have dedicated repository machinery and the registration form checks consent. This is not a claim that consent is automatically re-enforced on every sign-in or independently verified regulatory compliance.

### Test strategy

| Scope | Examples from the source |
| --- | --- |
| Authentication | Login, OTP/signup, recovery and sign-out with recording/mock auth repository |
| Value mapping | Patient/profile/linked-patient DTO conversion, role parsing, lifecycle labels |
| UI and layout | Patient reference goldens, auth visual previews, interactive dental chart |
| Helpers and errors | Turkish phone normalization, typed link RPC error mapping |
| Navigation | Patient shell structure; role-specific router boundaries |

## Authorization and privacy

![Source-verified authorization flow](authorization.svg)

Database migrations implement row-level security and role checks for patient, clinic-staff and support workflows. Patient-facing views exclude the private clinic note. Request/review/resolve actions perform authorization checks and record audit events. This describes source-verified design; it is not an independent security audit.

## Verification

- 12 Dart test files and 34 test declarations, including navigation, authentication, DTO and visualization coverage.
- 25 SQL migrations.
- The clinician fixture visual test passed. All screens use synthetic records.

No project-wide passing test run or production verification is claimed.

## Repository scope

Public engineering portfolio for the Flutter application only. Private app source is maintained separately. No live clinical data, credentials, real clinician or patient identity, production backend, public login or clinical service access are provided.
