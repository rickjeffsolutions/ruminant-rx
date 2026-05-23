# RuminantRx Compliance Suite
> Your cattle are still on antibiotics. The slaughterhouse appointment is tomorrow. I built software so you'd know that.

RuminantRx tracks every drug administration event against every individual ear tag and calculates legally binding meat and milk withdrawal deadlines across USDA, EU, and AU jurisdictions in real time. It pulls live withdrawal period tables directly from NUES and EMA drug databases so the numbers are never a guess. If the animal isn't clear, the booking doesn't go through — full stop.

## Features
- Per-animal ear tag drug event logging with full administration history and dosage record
- Jurisdiction-aware withdrawal deadline engine covering 47 distinct antibiotic, antiparasitic, and hormone compounds
- Live sync against NUES and EMA database endpoints so withdrawal tables update the moment a regulatory change is published
- Hard booking blocks on slaughter and milk shipment scheduling until legal clearance is confirmed — not a warning, a block
- Audit-ready export in USDA FSIS and EU Food Chain Information formats

## Supported Integrations
NUES Drug Database, EMA Veterinary Medicines, CattleMax, AgriWebb, Chetu HerdLink, VetPort, USDA FSIS eFoodRecall API, SlaughterSchedulePro, LactiSync, DairyOne LabBridge, FarmLogs, BovineTrace National Registry

## Architecture
RuminantRx is built as a set of discrete microservices — an ingestion layer, a withdrawal calculation engine, and a scheduling enforcement gateway — each deployable independently and communicating over an internal event bus. All drug event records and withdrawal state live in MongoDB, chosen because the document model maps cleanly onto the heterogeneous structure of multi-jurisdiction drug profiles. The regulatory sync worker runs on a separate process and writes fresh withdrawal tables to Redis for long-term persistence and cross-service reads. Every booking request passes through the enforcement gateway synchronously before a confirmation is issued; there is no async path that skips the clearance check.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.