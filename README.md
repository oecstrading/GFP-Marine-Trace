# GFP MarineTrace — Saint Lucia Sea Moss Traceability Demonstration

Standalone demonstration for **BE-CLME+ Activity 1.1.2.3**. Powered by **The OECS AI Institute** under GFP — Grow. Finance. Prosper.

**Synthetic data only.** Fictional participants, transactions, prices and quality events. This is not a certified or production food-safety system. Proposal submission deadline: **7 January 2027**.

## Try the demo
Open [index.html](index.html) in a browser, or enable GitHub Pages for **main / (root)** in repository Settings → Pages. Proposed public URL: https://oecstrading.github.io/GFP-Marine-Trace/ (only after Pages has been enabled).

## Modules
- Dashboard with synthetic activity and batch register.
- Operator registration, harvesting and unique lot creation.
- Batch processing, aggregation, transformation and parent-child genealogy.
- Chain-of-custody transfers and quality holds propagated downstream.
- Browser-generated QR labels and trace-back/trace-forward mock recalls.
- What-if scenario laboratory: baseline, severe weather, contamination, premium pricing, cost increases, and adjustable producer adoption.
- Theory of Change, demonstration metrics, printable records, JSON/CSV exports, and reset.

## Initial scenario
Two fictional producers harvest 150 kg and 100 kg wet sea moss. A **hypothetical** 20% drying recovery produces 30 kg and 20 kg dry mass. These are combined into a 50 kg dry lot, transformed into 30 kg packaged dried product and 100 kg of sea moss gel (20 kg dried product + 80 kg water). All figures are illustrative assumptions, not actual production records.

## Important limitations
Data are stored in the current browser (localStorage); there is no shared backend, identity management, server audit log, verified real-world data or cross-device sync. QR encoding is performed in the browser without a paid service, but the demonstration currently downloads its open-source QR-rendering library from a CDN on first load. QR links for newly entered lots are resolvable only in the originating browser. Please do not enter personal data or use this prototype for actual recalls or food safety decisions.

Production deployment requires secure roles, centralized verified data, offline sync, full CTE/KDE validation, independently tested backups, audit trails, governance and field acceptance testing.

The confidential technical/financial RFP documents should **not** be committed to this public repository.
