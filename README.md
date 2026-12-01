# Missing Middle Command Centre

A private project workspace for taking a postcode opportunity through to a documented site brief. [Open the command centre](https://missing-middle-command-centre.auraofintelligence.workers.dev/) · [Explore the fictional demo](https://missing-middle-command-centre-demo.auraofintelligence.workers.dev/).

The workspace presents nine illustrated desks, with a project selector, a portfolio, 16 working registers, linked records, calendar and signed revisions. Search by project name, record title, locality or postcode. The separate view-only demo contains fictional projects and records across the desks.

Later releases extend the application to manage the full journey from postcode discovery and candidate location through funding, installation, commissioning and accepted local co-op management. Media and community participation develop alongside delivery.

[National Coverage](https://missing-middle-command-centre.auraofintelligence.workers.dev/coverage) maps the 2021 ABS population baseline and lets the Webmaster compare and save postcode catchments before selecting project sites. [Read the data and planning method](docs/NATIONAL-COVERAGE.md).

## Role in Aura of Intelligence

This is the project-delivery and operating-readiness component of **[Aura of Intelligence](https://auraofintelligence.github.io/)**, Luke Nathan Hayes's single master system for Joyful Responsible Abundance. This public repository documents the application behind a private workspace for postcode catchment planning, candidate hosts, site briefs, funding, supplier work and local co-op readiness. Project-scoped records and signed revisions connect the delivery stages. The separately isolated fictional demo shows the workflow without exposing real operational records.

[Explore the fictional demo](https://missing-middle-command-centre-demo.auraofintelligence.workers.dev/) · [Explore the master system's project map](https://auraofintelligence.github.io/project-atlas/)

## National coverage: current controls

The reference layer uses 2,641 mapped 2021 ABS Postal Areas containing 25,369,823 people, compared with the published national Census total of 25,422,788. Postal Areas are not every Australia Post delivery code. Keep leading zeroes and unknown matches visible.

- National overview: zoom, pan, fit, jurisdiction filter, postcode/prefix search, reversible register sorting and CSV export.
- 10,000 and over: larger areas only, largest first.
- Smaller areas: below 10,000, smallest first, with scale/exact cutoff to zero.
- Catchment comparison: select and compare multiple areas; count each code once. A small postcode need not have a separate rack.
- Saved catchments: authorised Webmaster edits, deduplicated combined footprint and signed revision history. The isolated demo uses public reference data without live saved catchments.

The model defaults to 30 million people and one rack equivalent per 10,000 residents (3,000 nationally). Fractional equivalents and unallocated Census coverage remain visible; this is a planning scenario, not an allocation or installation commitment.

## Current release and remaining gates

The [28 November build status](docs/BUILD-STATUS.md) records nine desks, 16 tools, project-scoped manager/auditor grants, read-only Webmaster previews and an isolated demo with two projects and 18 worked records. The owner has confirmed sign-in. Password setup, per-account three-attempt window and local validation are documented there. Additional account enrolment and grant administration UI, private file storage, procurement/payment integrations, advanced editorial workflows, co-op transfer acknowledgement and automatic deployment remain pending as of that status record.

The current Worker/D1 implementation is not evidence that all planned R2 and integration services are active. Keep the deployed workspace and demo separate; do not recreate resources or broaden permissions during a documentation change.

## Read the plan

- [Command-centre plan](docs/COMMAND-CENTRE-PLAN.md): project lifecycle, familiar desks, roles, data model, privacy boundary, CMS and implementation releases.
- [Co-op integration contract](docs/COOP-INTEGRATION-CONTRACT.md): linked identifiers, management acceptance, permissioned exports, receiving acknowledgement and later narrow APIs.
- [Cloudflare architecture](docs/CLOUDFLARE-ARCHITECTURE.md): deployment resources, identity checks and release evidence.
- [Current build status](docs/BUILD-STATUS.md): what exists and what is still planned.

## Key decisions

- Company delivery, funding and local co-op readiness proceed in parallel.
- Aim for management handover at commissioning or soon afterwards. Record an accountable interim operator until the receiving entity accepts.
- Keep installation completion, management commencement, asset ownership, data custody and software hosting as distinct events.
- UPS contractors receive installation-only work packages, with limited site access and an agreed end.
- Reuse familiar desks, return navigation, visible summaries, revisions, signatures and monthly media planning from the reference systems.
- Owner/Webmaster permissions cover all operational areas. Role preview is read-only and preserves the actual actor. Demonstrations use separate fictional data.
- Project records use scoped server-side permissions and relational D1. Private R2 file storage is planned, not a completed service.
- Public media is an approved, versioned projection of selected fields and permissioned evidence.

## Source visibility and runtime privacy

This repository can remain public while it contains general planning and application source. Revisit visibility before adding confidential implementation material. Keep credentials, contacts, commercial agreements and real project records outside Git.

The deployed workspace requires a workspace password. Use [Set up your password](https://missing-middle-command-centre.auraofintelligence.workers.dev/account/setup) once to verify the owner’s Cloudflare account and choose a password. Routine sign-in uses the workspace password. The signed-out redirect is verified, and the owner confirmed they signed in. The live portfolio begins with records created by the team. See [deployment and acceptance](docs/DEPLOYMENT.md).

Run `node --test` with Node 24 or later for the source checks. See [build status](docs/BUILD-STATUS.md) for the current release and outstanding work.

## Connections

[Missing Middle Financing](https://github.com/auraofintelligence/missing-middle-financing): separate financial and agreement-planning workbench. Do not automatically import scenario inputs as approved project commitments.


[Company source](https://github.com/auraofintelligence/missing-middle-infrastructure)  
[ready SET Co-op](https://ready-setco.auraofintelligence.workers.dev/index.html)  
[Co-op formation and governance hub](https://github.com/auraofintelligence/ready-set-co-op-trust-hub)  
[Cultural Intelligence Node](https://github.com/auraofintelligence/ready-set-co-op-cultural-intelligence-node)  
[Joyful Responsible Abundance](https://auraofintelligence.github.io/joyful-responsible-abundance/index.html)

The co-op hub has its own active development. This repository defines an integration contract without modifying that hub.

Hosting target: the owner's Cloudflare account. No ChatGPT Sites.

Updated 28 November 2026. Original programme by Luke Nathan Hayes / Strange But True / Aura of Intelligence. See [LICENCE.md](LICENCE.md).
