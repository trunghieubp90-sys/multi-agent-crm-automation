# Multi-Agent CRM - Functional Test Matrix

## 1. Customer Agent

| Test | Expected Result | Status |
|---|---|---|
| Search existing customer | Return existing customer information | PASS |
| Search unknown customer | Return NOT_FOUND, do not create automatically | PASS |
| Submit missing or invalid information | Return NEED_INFO | PASS |
| Normalize phone number with spaces | Match normalized phone number | PASS |
| Detect duplicate phone number | Request confirmation before updating | PASS |
| Confirm customer update | Return UPDATED and read back updated data | PASS |

## 2. Sales Agent

| Test | Expected Result | Status |
|---|---|---|
| Search available service | Return service information and price from database | PASS |
| Search unknown service | Return service not found | PASS |
| Customer requests booking | Handoff to Booking Agent | PASS |

## 3. Booking Agent

| Test | Expected Result | Status |
|---|---|---|
| Submit incomplete date or time | Return NEED_INFO | PASS |
| Request available appointment slot | Create appointment record | PASS |
| Request unavailable appointment slot | Suggest available alternatives | PASS |
| Attempt double booking | Prevent duplicate appointment | PASS |

## 4. Follow-up Agent

| Test | Expected Result | Status |
|---|---|---|
| Customer has communication consent | Prepare follow-up draft | PASS |
| Customer has no consent | Do not create follow-up record | PASS |
| Duplicate follow-up request | Prevent duplicate record and sending | PASS |

## 5. End-to-End Testing

The integrated system was tested across 9 end-to-end scenarios.

Examples of verified behavior:
- Customer lookup and service information retrieval.
- Follow-up draft generation based on customer consent.
- Missing appointment information returns NEED_INFO.
- Duplicate follow-up requests are handled without sending duplicate messages.

## 6. Test Scope and Limitations

- Tests were performed using n8n, Gemini AI and Google Sheets.
- Follow-up messages are prepared as drafts; automatic customer email delivery is not claimed as a tested feature.
- Test results represent the tested project configuration and are not a guarantee of production readiness.
