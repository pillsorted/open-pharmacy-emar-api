# Errors

The eMAR rejects a request or a delivery line with a code. `4xx` and line rejections are never
retried: a person fixes the cause. `429`, `500` and `503` are retried with backoff, honouring
`Retry-After`.

## Line errors

`PUT /homes/{pharmacyHomeId}/deliveries/{pharmacyDeliveryId}` returns `200` or `201` with a result for each
line. Accepted lines are applied and carry the eMAR's own ID for the line (`emarLineId`); rejected lines
are not applied.

| Code | Meaning | Pharmacy action |
| --- | --- | --- |
| `RESIDENT_NOT_FOUND` | No resident matches the NHS number, family name and date of birth | Check the resident's details with the home |
| `RESIDENT_DETAILS_MISMATCH` | The NHS number matches a resident whose name or date of birth differs | Check the resident's details with the home |
| `RESIDENT_AMBIGUOUS` | More than one resident matches | Ask the home to resolve the duplicate |
| `PATIENT_ID_LINKED_ELSEWHERE` | `pharmacyPatientId` is linked to another resident | Check for a merged or duplicate patient record |
| `RESIDENT_LEFT` | The resident has left the home | Stop sending for this resident |
| `RESIDENT_DECEASED` | The resident is recorded as deceased | Stop sending for this resident |
| `UNKNOWN_DMD_CODE` | The eMAR does not recognise the dm+d code | Check the code against the current dm+d release |
| `INVALID_DOSE_QUANTITY` | A dose quantity cannot be read | Correct the dose and resend |
| `LINE_ALREADY_CHECKED_IN` | The line has been checked in | Do not resend; contact the home |
| `LINE_ID_IN_USE` | `deliveryLineId` is already used for another resident | Use a new line ID |

## Request errors

Returned as RFC 9457 problem details with `code`.

| Status | Code | Meaning | Retry |
| --- | --- | --- | --- |
| 400 | `INVALID_REQUEST` | The body does not match the schema; `errors` lists each field | No |
| 401 | `UNAUTHORISED` | Credentials are missing or invalid | No |
| 403 | `HOME_NOT_CONNECTED` | The home has not given the pharmacy access, or `pharmacyHomeId` is not linked | No |
| 409 | `DELIVERY_CHECKED_IN` | Check-in has started; the delivery can no longer be replaced | No |
| 429 | `RATE_LIMITED` | Too many requests | Yes |
| 500 | `INTERNAL_ERROR` | Unexpected failure in the eMAR | Yes |
| 503 | `UNAVAILABLE` | The eMAR is temporarily unavailable | Yes |
