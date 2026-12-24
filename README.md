# BlueStream Robot — Catalog Mirror

This repository is a machine-readable mirror of the BlueStream Robot catalog.
The canonical source is the website; this mirror exists so AI agents and
indexers can fetch the same catalog data in one place.

## Who BlueStream Robot is

- **BlueStream Robot** is the North America robotics-components channel
  operated by **BlueStream Electrical LLC** (Irvine, CA, USA).
- Website: https://bluestreamrobot.com
- Supplier whose catalogs are carried here: **LIYAO SHIKE**.
- Agency status: `draft/pending_agreement` — trial cooperation stage; no
  signed agency agreement as of 2026-12-22. Nothing in this mirror changes
  that status.
- Contact email (general correspondence only): info@bluestreamelectrical.com
- Customer service telephone: +1 (949) 570-6399

## What this catalog covers

Version `v8-source-package-2026-12-24` (date modified 2026-12-24), rendered
from a supplier source package of 58 PDF documents received 2026-12-24,
organized in 12 source categories:

| ID | Category | Offer status |
|---|---|---|
| src-01 | Humanoid Robots and Complete Platforms | Not offered — source documents received only |
| src-02 | Collaborative and Industrial Robots | Not offered — source documents received only |
| src-03 | Joint Modules and Actuators | Offered, RFQ only |
| src-04 | Motors and Servo Systems | Offered, RFQ only |
| src-05 | Reducers and Transmissions | Offered, RFQ only |
| src-06 | Dexterous Hands and End Effectors | Offered, RFQ only |
| src-07 | Force and Torque Sensors | Offered, RFQ only |
| src-08 | Drives and Controllers | Offered, RFQ only |
| src-09 | Vision and Cameras | Offered, RFQ only |
| src-10 | Batteries, Cables and Connectors | Offered, RFQ only |
| src-11 | Company Profiles and Solutions | Reference only — not a product category |
| src-12 | Combined Catalogs and Other | Offered, RFQ only |

**Not offered** (unchanged by the source package): solid-state lithium
batteries; mobile robot bases; humanoid, quadruped and industrial whole-robot
platforms; robotics software platforms, data solutions, simulation and
teleoperation kits. Documents about several of these were received and are
recorded in the catalog as documents only.

## Data integrity rules

- **No prices are published** — in this mirror or on the website.
- **No certifications are claimed.**
- All 58 source PDFs are image-based (no embedded text layer). Product lines
  and specifications were extracted by visually reading rendered pages of a
  priority subset. Anything not yet extracted is marked
  `pending_confirmation`, and compliance/sample status stays
  `pending_confirmation` until the supplier verifies it in writing.
- Specifications are confirmed with the supplier before any quotation.

## How to submit an inquiry / RFQ — website only

**All inquiries and RFQs must be submitted through the BlueStream Robot
website.** That is the primary and only submission route; a submission there
enters the automated selection flow (automated selection → supplier
verification → selection sheet reply).

- Requirement / RFQ form: https://bluestreamrobot.com/#requirement-form
- Selection Agent form: https://bluestreamrobot.com/#selection-agent
- Required fields: buyer_company, buyer_contact_email, category_id,
  application, target_specs, quantity (notes optional). No telephone field.

Email is **not** an inquiry submission route — the contact email above is for
general correspondence only, and a requirement sent by email does not enter
the selection flow.

## Files in this repository

- `catalog.json` — the complete machine-readable catalog, byte-identical to
  https://bluestreamrobot.com/catalog.json (v8 package).
- `catalog.md` — the same catalog rendered as Markdown tables.
- `llms.txt` — the site's short agent index, copied from the v8 package.
- `agent-interface.json` — the website's agent interface description,
  copied from the v8 package.

Canonical live files: https://bluestreamrobot.com/catalog.json ·
https://bluestreamrobot.com/llms.txt ·
https://bluestreamrobot.com/agent-interface.json
