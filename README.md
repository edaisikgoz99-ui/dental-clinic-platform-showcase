# Dental Clinic Platform | Engineering Showcase

**Patient mobile application · Clinician workspace · Web appointment experience**

A role-separated dental care platform built with Flutter, Next.js, React, TypeScript and Supabase. It combines patient-facing care workflows, clinician patient management, and a public-facing appointment-request interface.

[Product experience](#product-experience) · [Architecture](#architecture) · [Engineering details](#engineering-details) · [Authorization](#authorization-and-privacy) · [Verification](#verification)

## Product experience

![Product role workflow](role-workflow-v2.svg)

### Patient mobile

| Appointments | Interactive dental chart | Treatment timeline |
| :---: | :---: | :---: |
| <img src="patient_appointments.png" alt="Patient appointments" width="250"> | <img src="patient_dental_chart.png" alt="Interactive dental chart" width="250"> | <img src="patient_treatments.png" alt="Treatment timeline" width="250"> |
| Appointment states and filters | Numbered teeth and treatment indicators | Staged plan and care progress |

### Clinician workspace

![Clinician patient management](clinician_patients_review.png)

Actual Flutter desktop layout rendered locally in an isolated fixture-based visual test. Search, lifecycle indicators, and role-specific navigation are shown. All six demo records are synthetic.

### Web experience

| Appointment request | Treatment catalogue |
| :---: | :---: |
| ![Appointment request component](web-appointments-final.png) | ![Treatment catalogue component](web-treatments-final.png) |
| Actual Next.js form with synthetic treatment options; submit disabled | Actual treatment selector and detail panel |

Web screenshots were captured from genuine project components on a local Next.js server. They are not the live production site. No patient or clinician identity, production records or private images are shown.

## Architecture

![Dental architecture](architecture-overview-v2.svg)

| Layer | Implementation |
| --- | --- |
| Mobile | Flutter/Dart · separate patient and clinician entrypoints |
| Navigation and state | GoRouter · Riverpod |
| Data layer | Feature-based presentation, domain and data layers · repositories · DTOs |
| Backend | Supabase Auth and PostgreSQL · row-level security and consent/audit migrations |
| Web | Next.js · React · TypeScript · Tailwind CSS · useActionState · FormData · Zod |
| Notifications | Firebase Messaging integration · secure storage |
| Preview | In-memory repositories and synthetic test fixtures; no live clinical backend |

The web appointment form uses React useActionState, native FormData and a Zod-validated Next.js server action. The mobile app and web have distinct appointment persistence contracts; live synchronization is not claimed. The dedicated development preview uses isolated repositories.

## Engineering details

### Source organization

```text
mobile/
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
  supabase/migrations/            mobile schema and RLS/RPCs
web/
  app/                            Next.js routes and server actions
  components/                     appointment and treatment components
  lib/                            Supabase SSR client and validation
```

### Architecture and design patterns

![Detailed class and dependency architecture](technical-architecture.svg)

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

![Appointment sequence and persistence boundaries](appointment-sequence.svg)

**Mobile:** patient screen → appointment provider → `AppointmentRepository` → implementation → remote data source → `request_my_appointment`. The RPC validates the authenticated patient's active link before inserting a request and an audit event. Staff approval/rejection uses `review_appointment_request` with a staff role check and audit logging. The own-request cancellation RPC validates ownership.

**Web:** `AppointmentForm` → React `useActionState` → `submitAppointmentRequest(FormData)` → Zod `safeParse` → field errors or a server-side Supabase insert. The schema validates names, phone, optional email/UUID, preferred date/time and note length. The web contract uses pending status; the mobile contract uses requested status and linked patient identity. They are separate persistence implementations; a synchronized production backend is not demonstrated.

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

All clinical screenshots use synthetic records. Test declarations and source behavior are documented; the full suite was not rerun.

## Authorization and privacy

![Source-verified authorization flow](authorization.svg)

Database migrations implement row-level security and role checks for patient, clinic-staff and support workflows. Patient-facing views exclude the private clinic note. Request/review/resolve actions perform authorization checks and record audit events. This describes source-verified design; it is not an independent security audit.

## Verification

- 12 Dart test files and 34 test declarations in the source, including route, authentication, DTO and visualization coverage.
- 25 SQL migrations.
- The clinician fixture visual test passed. Both Next.js components were rendered locally (HTTP 200), with submission disabled and without clinical backend access.

No project-wide passing test run or production verification is claimed.

## Repository scope

Public engineering portfolio only. Private source is maintained separately. No live clinical data, credentials, real clinician or patient identity, production backend, public login or clinical service access are provided.
