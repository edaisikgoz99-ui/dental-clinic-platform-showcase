# Dental Clinic Platform | Engineering Showcase

**Patient mobile application · Clinician workspace · Web appointment experience**

A role-separated dental care platform built with Flutter, Next.js, React, TypeScript and Supabase. It combines patient-facing care workflows, clinician patient management, and a public-facing appointment-request interface.

[Product experience](#product-experience) · [Architecture](#architecture) · [Authorization](#authorization-and-privacy) · [Verification](#verification)

## Product experience

![Product role workflow](role-workflow.svg)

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

![Dental architecture](architecture.svg)

| Layer | Implementation |
| --- | --- |
| Mobile | Flutter/Dart · separate patient and clinician entrypoints |
| Navigation and state | GoRouter · Riverpod |
| Data layer | Feature-based presentation, domain and data layers · repositories · DTOs |
| Backend | Supabase Auth and PostgreSQL · row-level security and consent/audit migrations |
| Web | Next.js · React · TypeScript · Tailwind CSS · React Hook Form · Zod |
| Notifications | Firebase Messaging integration · secure storage |
| Preview | In-memory repositories and synthetic test fixtures; no live clinical backend |

The web appointment form uses validated input and a Next.js server action. The dedicated development preview uses isolated repositories.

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
