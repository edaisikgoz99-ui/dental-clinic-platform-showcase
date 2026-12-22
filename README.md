# Dental Clinic Management Platform

A mobile and web application for managing appointments, patient records and treatment tracking. The project focuses on connected clinician and patient workflows and controlled access to records.

## What I built

- Mobile interfaces for patient and clinician workflows using Flutter and Dart.
- Web appointment request workflow using React, Next.js and TypeScript.
- Relational data operations using PostgreSQL and Supabase.
- Role-based access policies to separate patient and clinician functions.

## Architecture

```mermaid
flowchart TD
    A[Flutter mobile interfaces] --> C[Supabase backend]
    B[React / Next.js web application] --> C
    C --> D[PostgreSQL database]
    C --> E[Role-based access policies]
```

**Stack:** Flutter · Dart · React · Next.js · TypeScript · Supabase · PostgreSQL

## Repository scope

This is a technical showcase, not a running production service. No real patient records, clinic credentials, personal information, secrets or private source code are included. The complete application's access and any demonstration data are handled separately.
