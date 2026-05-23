# CHANGELOG

All notable changes to RuminantRx Compliance Suite are noted here. I try to keep this up to date but no promises.

---

## [2.7.1] - 2026-05-01

- Hotfix for a crash that happened when scanning ear tags with certain RFID readers if the tag format had trailing whitespace — was causing the withdrawal deadline calculator to throw a null ref instead of just trimming the string like a normal program (#1421)
- EU jurisdiction withdrawal tables were pulling from a stale EMA endpoint after their API restructure in April; updated the base URL and re-mapped the response fields so milk clearance periods are accurate again
- Minor fixes

---

## [2.7.0] - 2026-03-14

- Added Australian APVMA jurisdiction support — AU meat withdrawal deadlines now calculate correctly and slaughter booking blocks enforce the correct clearance window per drug class (#1337)
- Reworked the drug administration event log UI so you can bulk-enter multi-animal treatment records without clicking through each ear tag individually; should save a lot of time on herd-wide treatments
- NUES database sync now retries with exponential backoff instead of just failing silently when their servers are slow, which they are, constantly (#1289)
- Performance improvements

---

## [2.6.2] - 2025-11-30

- Fixed a long-standing edge case where animals with dual USDA/EU compliance requirements (cross-border shipment bookings) were sometimes getting the shorter of the two withdrawal periods applied instead of the longer one — this was bad, flagging it as a compliance-critical fix (#892)
- Milk withdrawal deadline display now shows the exact clearance timestamp down to the hour rather than rounding to end-of-day, which matters more than I expected based on user feedback

---

## [2.5.0] - 2025-08-09

- First pass at the real-time booking block enforcement — slaughter and shipment scheduling now checks withdrawal status at booking time and hard-blocks the confirmation if any tagged animal in the lot is still in a clearance window (#441)
- Added support for combination drug regimens where two or more drugs with overlapping withdrawal periods are administered to the same animal; the system now takes the longest applicable deadline across all active compounds
- Jurisdiction selector now persists per user account instead of resetting to USDA on every login
- Minor fixes