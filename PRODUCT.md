# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary: selection committees.** Scholarship reviewers (for example LPDP and other master's funders), master's in public health admissions panels, and later cardiology residency selection boards. They arrive from a CV, application form or email link, usually on a laptop, and skim for a few minutes to judge whether Faiz is credible, committed to cardiology and public health, and more than a list of grades. *(Inferred from the stated purpose; specific target programs not yet named.)*
- **Secondary: professional network.** Supervisors, research collaborators, clinicians and people met through CIMSA or design work, often on a phone from LinkedIn or Instagram, checking what Faiz is doing now.
- **Owner as editor.** Faiz updates content directly through Pages CMS or by editing Markdown with an AI assistant, with coding basics but no engineering background.

## Product Purpose

A personal portfolio and profile for Faiz Dzulfikar, a general practitioner and cardiology research assistant in Yogyakarta, Indonesia. It exists to support scholarship, master's and residency applications and general personal branding. Success means a reviewer leaves knowing who Faiz is, why the heart and public health, what Faiz has actually built and made, and what kind of person Faiz is outside medicine, then can get in touch or read further.

## Positioning

A doctor who builds the tools the ward and the registry need: a production clinical registry platform (COHARD-PH), a patient companion app, a Puskesmas chronic disease record system and several clinical decision aids, built by a clinician rather than an engineer. That sits alongside real design and video work for health campaigns. Clinician, builder and visual communicator in one person is the claim other applicants cannot truthfully copy.

## Operating Context

- Read alongside a CV, motivation letter and application portal; the site is the evidence behind those documents.
- Content lives in the repo: `src/data/profile.json`, `src/data/about.json`, and collections in `src/content/` (about sections, projects, cv/experience, creative, writing). Pages CMS (`.pages.yml`) edits the same files; schema guide in `docs/about-content.md`.
- Faiz drafts long-form narrative (About page) with ChatGPT; `<!-- TODO -->` comments mark gaps still to write.

## Capabilities and Constraints

- Astro static site on GitHub Pages (`faizdzulfikar.github.io`), deployed by GitHub Actions on push to `main`.
- Pages: Home, About (editorial profile built from section files), Experience, Projects (index and detail), Creative, Writing (with RSS), 404.
- Site language is English, first person. Repo docs and CMS guidance are in Indonesian.
- Private projects (JagaIGD, COHARD-PH platform and others handling clinical data) are shown as description and screenshots only, never code links.
- Contact: email, LinkedIn, Instagram, ORCID, GitHub. Never WhatsApp, phone number or home address. The CV PDF is not published because it contains the phone and address.
- Excluded from the site: gymhub (not highlighted), jabodetabek-subway-builder.
- Every content field must stay editable without code through Pages CMS.
- Undecided: profile photo (coming later), public CV PDF (needs a redacted version), final About narrative.

## Brand Commitments

- Name: Faiz Dzulfikar. Title in use: "Medical doctor and research assistant in cardiology".
- Voice: first person, plain, specific and modest. No awards are claimed because there are none yet.
- Personal colors are not set. Faiz has said they like dark themes, an editorial and academic, slightly blog-like feel, and prefers sans serif type.

## Evidence on Hand

- Education: UGM FK-KMK, B.Med 2019 to 2023 (GPA 3.78) and medical doctor 2023 to May 2025 (GPA 3.65, cum laude).
- Clinical and research: internships at Santa Elisabeth Hospital and Puskesmas Pundong; research assistant at COHARD-PH, Department of Cardiology and Vascular Medicine, FK-KMK UGM and Dr. Sardjito Hospital.
- Projects (7) in `src/content/projects/`, creative work (5) in `src/content/creative/`, experience and certificates (16) in `src/content/cv/`.
- Certificates: TOEFL ITP 617, ALTEM PERDATIN, PERKI ECG workshop, JCU 2024 poster (acute limb ischemia case report).
- Not on hand, do not fabricate: testimonials, publications beyond the poster, awards, metrics for the apps beyond what the project files state, photos of Faiz.

## Product Principles

1. Evidence over adjectives: show the built thing, the role and the outcome instead of claiming qualities.
2. One coherent story: medicine, public health, software and design read as one path toward cardiology, not separate hobbies.
3. Respect a reviewer's minute: the essentials (who, now, direction, proof, contact) are reachable fast; depth is there for those who keep reading.
4. Privacy by default: patient data, private code and personal contact details never appear.
5. Faiz can maintain it alone: structure and content stay editable through the CMS without code.

## Accessibility & Inclusion

No specific standard was set. Baseline: WCAG 2.2 AA contrast and keyboard access, `prefers-reduced-motion` respected (already in `global.css`), readable on phones, since reviewers include non-native English readers. *(Inferred baseline, to confirm.)*
