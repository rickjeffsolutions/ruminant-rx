# RuminantRx Compliance Suite — API Reference v2.3.1
### REST API for External Farm Management System Integrations & Slaughterhouse Booking Webhooks

> **WARNING**: v2.3.1 breaks the `/withdrawal` endpoint shape. Migrating from v2.2.x? See the migration notes at the bottom. Sorry. I had to. The old design was genuinely broken and Pieter kept complaining.

---

## Authentication

All requests require a Bearer token in the `Authorization` header. Tokens are scoped per-farm per-integration.

```
Authorization: Bearer rrx_prod_8xKm3Pq9TvW2nJ5bL0dF7hA4cE1gI6kR
```

Token rotation: every 90 days, or when someone quits. You know which one happens more often.

**Base URL**: `https://api.ruminantrx.io/v2`

Staging: `https://staging.ruminantrx.io/v2` — do NOT hit this from prod. Yes it happened. No I won't say who.

---

## Rate Limits

| Plan       | Requests/min | Burst |
|------------|-------------|-------|
| Standard   | 60          | 120   |
| Enterprise | 600         | 1200  |
| Slaughterhouse partners | 300 | 300 |

Exceed the burst and you get `429`. Back off exponentially. We use a token bucket, not a sliding window — this matters for the booking webhooks.

---

## Core Endpoints

### GET /animals/{animal_id}/withdrawal_status

Returns current withdrawal period status for a single animal. **This is the one endpoint you actually need.**

**Path parameters**

| Param | Type | Notes |
|-------|------|-------|
| `animal_id` | string | EID tag or internal RuminantRx UUID |

**Query parameters**

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `include_history` | bool | false | Full treatment history. Slow. Don't use in loops. |
| `as_of` | ISO8601 date | now | Check withdrawal status as of a specific date. Useful for pre-booking checks. |

**Response 200**

```json
{
  "animal_id": "NL_0123456789",
  "status": "WITHDRAWAL_ACTIVE",
  "withdrawal_ends": "2026-06-04T00:00:00Z",
  "days_remaining": 12,
  "blocking_treatments": [
    {
      "drug": "oxytetracycline",
      "administered": "2026-05-18T08:30:00Z",
      "withdrawal_days": 28,
      "ends": "2026-06-04T00:00:00Z",
      "administered_by": "vet_license_NL_44821"
    }
  ],
  "slaughter_eligible": false,
  "flags": []
}
```

**status values**

- `CLEAR` — good to go
- `WITHDRAWAL_ACTIVE` — do not book. Seriously.
- `WITHDRAWAL_EXPIRING_SOON` — within 72h of clearance. Check `withdrawal_ends`.
- `DATA_INCOMPLETE` — missing treatment records, do not assume clear. JIRA-8827 is supposed to fix how this surfaces but it's been open since February.

---

### GET /animals/batch_withdrawal_check

Pass up to 500 animal IDs, get back statuses. Use this for pre-slaughter batch screening.

**Request body**

```json
{
  "animal_ids": ["NL_0123456789", "NL_9876543210"],
  "appointment_date": "2026-05-24",
  "facility_id": "slaughterhouse_ams_03"
}
```

`appointment_date` is required here, not optional. I know the individual endpoint has `as_of` as optional. They're different. Don't @ me.

**Response 200**

```json
{
  "checked_at": "2026-05-23T02:14:55Z",
  "appointment_date": "2026-05-24",
  "summary": {
    "total": 2,
    "eligible": 1,
    "blocked": 1,
    "incomplete_data": 0
  },
  "results": [
    {
      "animal_id": "NL_0123456789",
      "slaughter_eligible": false,
      "status": "WITHDRAWAL_ACTIVE",
      "days_remaining": 12
    },
    {
      "animal_id": "NL_9876543210",
      "slaughter_eligible": true,
      "status": "CLEAR",
      "days_remaining": 0
    }
  ],
  "blocked_ids": ["NL_0123456789"]
}
```

---

### POST /treatments

Log a new antibiotic treatment. Triggers withdrawal period calculation immediately. Also fires the compliance alert pipeline — if a booking exists within the calculated window, relevant parties get notified automatically. This is the whole point of the product.

**Request body**

```json
{
  "animal_id": "NL_0123456789",
  "drug_name": "oxytetracycline",
  "drug_code": "QJ01AA06",
  "dose_mg_per_kg": 20.0,
  "route": "IM",
  "administered_at": "2026-05-18T08:30:00Z",
  "vet_license": "vet_license_NL_44821",
  "withdrawal_override_days": null,
  "notes": "respiratory infection, pen 4B"
}
```

`withdrawal_override_days` — only use with documented veterinary justification. We log everything here. We have been audited. You will be audited.

**Response 201**

```json
{
  "treatment_id": "trt_8Km3xP9qR2vW5nJ",
  "withdrawal_ends": "2026-06-04T00:00:00Z",
  "conflicts_detected": true,
  "conflicts": [
    {
      "type": "BOOKING_WITHIN_WITHDRAWAL",
      "booking_id": "bk_slm_ams03_20260524_lot7",
      "booking_date": "2026-05-24",
      "days_before_clearance": 11,
      "notification_sent": true,
      "notified_parties": ["farm_manager", "slaughterhouse_ams_03"]
    }
  ]
}
```

If `conflicts_detected` is true and you're a FMS integration, **please surface this to the farmer immediately**. The whole architecture assumes you'll do something with this. Afficher ça. Show it. Don't swallow the response.

---

### GET /bookings/{booking_id}/compliance_check

Check a specific slaughter booking against current withdrawal status of all animals in that booking's lot.

**Response 200**

```json
{
  "booking_id": "bk_slm_ams03_20260524_lot7",
  "facility": "Amsterdam Slaughterhouse 03",
  "appointment": "2026-05-24T06:00:00Z",
  "lot_size": 24,
  "compliant_count": 23,
  "non_compliant_count": 1,
  "compliance_status": "BLOCKED",
  "non_compliant_animals": ["NL_0123456789"],
  "recommendation": "RESCHEDULE_OR_REMOVE_NON_COMPLIANT"
}
```

`compliance_status` options:
- `COMPLIANT` — all clear
- `BLOCKED` — at least one animal in withdrawal
- `PARTIAL_DATA` — some animals have incomplete records

---

## Webhook Events (Slaughterhouse Booking Systems)

Configure your webhook endpoint in the dashboard. We sign all payloads with HMAC-SHA256.

**Signature header**: `X-RuminantRx-Signature: sha256=<hex>`

Your webhook secret is set per-integration. Ours for the Hendriksen & Zonen integration is hardcoded in the staging config which I really need to fix — TODO: rotate before we give them prod access, remind me Sofía.

### Event: `treatment.withdrawal_conflict`

Fired when a new treatment creates a withdrawal period that overlaps an existing booking.

```json
{
  "event": "treatment.withdrawal_conflict",
  "event_id": "evt_7Rk2mX9pQ4vN1jL",
  "timestamp": "2026-05-23T02:14:55Z",
  "farm_id": "farm_nl_0044821",
  "data": {
    "treatment_id": "trt_8Km3xP9qR2vW5nJ",
    "animal_id": "NL_0123456789",
    "drug": "oxytetracycline",
    "withdrawal_ends": "2026-06-04T00:00:00Z",
    "conflicting_booking": {
      "booking_id": "bk_slm_ams03_20260524_lot7",
      "facility_id": "slaughterhouse_ams_03",
      "appointment": "2026-05-24T06:00:00Z"
    },
    "days_remaining_at_appointment": 11
  }
}
```

### Event: `withdrawal.cleared`

Fired when an animal's last withdrawal period expires.

```json
{
  "event": "withdrawal.cleared",
  "event_id": "evt_2Bx9nP5qM7kR3vJ",
  "timestamp": "2026-06-04T00:00:01Z",
  "farm_id": "farm_nl_0044821",
  "data": {
    "animal_id": "NL_0123456789",
    "cleared_at": "2026-06-04T00:00:00Z",
    "last_drug": "oxytetracycline",
    "pending_bookings": []
  }
}
```

### Event: `booking.compliance_status_changed`

Fires any time the compliance status of a booking changes — new treatment added, withdrawal cleared, animal removed from lot, etc.

```json
{
  "event": "booking.compliance_status_changed",
  "event_id": "evt_5Wn4kR8qT1mX6pJ",
  "timestamp": "2026-05-23T02:14:55Z",
  "data": {
    "booking_id": "bk_slm_ams03_20260524_lot7",
    "previous_status": "COMPLIANT",
    "current_status": "BLOCKED",
    "changed_by": "treatment_logged",
    "changed_by_id": "trt_8Km3xP9qR2vW5nJ"
  }
}
```

Respond to webhooks with `200 OK` within 10 seconds. We retry 3 times on failure with exponential backoff (30s, 5min, 30min). After that we give up and send an email, which nobody reads apparently.

---

## Error Responses

Standard shape:

```json
{
  "error": {
    "code": "WITHDRAWAL_DATA_MISSING",
    "message": "Animal NL_0123456789 has no treatment records on file. Cannot determine withdrawal status.",
    "docs_url": "https://docs.ruminantrx.io/errors/WITHDRAWAL_DATA_MISSING",
    "request_id": "req_4Xm9kP2qR7vW5nJ"
  }
}
```

| HTTP Status | When |
|-------------|------|
| 400 | Bad request shape |
| 401 | Invalid/expired token |
| 403 | Token doesn't have access to this farm/resource |
| 404 | Animal or booking not found |
| 409 | Conflict — usually duplicate treatment log |
| 422 | Business logic rejection (animal not in system, drug not in formulary) |
| 429 | Rate limited |
| 500 | Our fault. Sorry. |

---

## Drug Formulary

We maintain the withdrawal period database internally. It's based on the EU MRL register + manufacturer datasheets. If a drug isn't in `/v2/formulary`, you can still log treatments with explicit `withdrawal_override_days` — but this creates an audit flag. Regulators have opinions about this.

### GET /formulary

Returns all known drugs and their withdrawal periods by species and route.

Not documenting the full response here — it's 847 entries right now. Use the endpoint. It's paginated.

---

## Migration Notes: v2.2.x → v2.3.1

The `/withdrawal` endpoint in v2.2.x returned `days_until_clear` as a float (decimal days). v2.3.1 returns `days_remaining` as an integer (ceiling). This is correct. A cow that clears in 0.4 days is NOT clear today. Floor was wrong. Ceiling is right. Change your comparisons accordingly.

Also, `status: "PENDING_CLEAR"` is gone. Use `WITHDRAWAL_EXPIRING_SOON`.

Old field name → new field name:
- `withdrawal_period_end` → `withdrawal_ends`
- `days_until_clear` → `days_remaining`
- `is_clear` → `slaughter_eligible`

---

## Support

Questions: api-support@ruminantrx.io

Emergencies (animal at facility, actual compliance breach): +31 20 555 0147 — this rings Benedikt's phone. He will answer. He will not be happy but he will answer.

Bugs, feature requests: https://github.com/ruminant-rx/api-issues

---

*Last updated: 2026-05-23 — honestly still need to add the `/lots` endpoint docs, CR-2291, doing it tomorrow*