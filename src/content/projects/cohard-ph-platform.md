---
title: COHARD-PH Research Platform
summary: A web platform I’m building for the COHARD-PH registry team, which follows patients with congenital heart disease and pulmonary hypertension. It will hold patient records, follow-up visits, data quality checks and research exports.
role: Designing and building it with AI coding tools, for the registry team I work in
years: "2026"
status: In development
stack: [React, TypeScript, Cloudflare Workers, Supabase, PostgreSQL]
code: Private
featured: true
order: 1
---

COHARD-PH (Congenital Heart Disease and Pulmonary Hypertension) is a registry at the Department of Cardiology and Vascular Medicine, Universitas Gadjah Mada (UGM) and Dr. Sardjito Hospital. It follows patients over many years, and I work in the team as a research assistant. Kept in spreadsheets, a registry like this means duplicate patients, missed follow-up visits and slow exports whenever a study needs data.

The platform is meant to give the team one place for all of it:

- One record per patient, even when they belong to more than one registry
- Clinical data over many years, with follow-up visits scheduled
- Tools to import old spreadsheets, check data quality and merge duplicate patients
- Controlled access to the data, with summaries and exports for research
- An interface in English and Indonesian

Security comes first in the design. Staff will see only the data they are allowed to see, every request is checked on the server, and every change is permanently logged (row-level security, server-side authorisation and an append-only audit trail).
