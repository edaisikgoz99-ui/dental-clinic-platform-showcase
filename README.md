# Dental Clinic Platform | Engineering Showcase

**Patient and clinician mobile workflows · Web appointment experience · Privacy-aware architecture**

A role-separated dental care platform combining a Flutter mobile application with a Next.js web appointment experience. It demonstrates patient treatment timelines, interactive tooth charts and appointment management, alongside clinician-facing patient and treatment workflows.

## Product experience

| Appointments | Interactive dental chart | Treatment timeline |
| :---: | :---: | :---: |
| ![Appointments](patient_appointments.png) | ![Dental chart](patient_dental_chart.png) | ![Treatments](patient_treatments.png) |
| Appointment status and filter cards | Numbered teeth and treatment indicators | Staged care plans and progress |

All screenshots are from isolated development visual fixtures; no actual patient or clinician identity is shown.

## Architecture

![Dental architecture](architecture.svg)

| Layer | Implementation |
| --- | --- |
| Mobile | Flutter and Dart · patient and clinician entrypoints |
| Navigation and state | GoRouter · Riverpod |
| Data layer | Feature-based domain, data and presentation layers · repository interfaces · DTOs |
| Backend | Supabase Auth and PostgreSQL · row-level security, consent and audit migrations |
| Web | Next.js · React · TypeScript · Tailwind CSS · React Hook Form · Zod |
| Notifications | Firebase Messaging integration · secure storage |

A dedicated preview entrypoint uses in-memory repositories and synthetic fixtures without a live clinical backend. The web appointment form uses validated input and a Next.js server action.

## Quality and privacy

The mobile source contains 12 Dart test files and 34 test declarations, including routing, authentication, DTO conversion, phone formatting and visual fixture coverage. There are 25 SQL migrations. This showcase does not claim a new passing test run.

No live patient information, clinician identity, credentials, or private source code are published. This is an engineering portfolio, not a public clinical service.
