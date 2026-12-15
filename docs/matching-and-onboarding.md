# Resident matching and onboarding

## Matching residents

Every delivery line carries `pharmacyPatientId` and the resident's NHS number, family name, given
name and date of birth.

1. **First delivery for a resident.** The eMAR matches on NHS number, family name and date of birth,
   and stores `pharmacyPatientId` against the resident.
2. **Every later delivery.** The eMAR matches on `pharmacyPatientId` only. NHS number, name and date
   of birth can change over time.
3. **Mismatch.** No match, more than one match, or a `pharmacyPatientId` already linked to another
   resident: the eMAR rejects the line with a code from [errors.md](errors.md).

When an NHS number changes, the eMAR sends `resident.nhs_number_changed` with the old and new
numbers. The link is not affected.

Events keep links current: `resident.moved`, `resident.nhs_number_changed`, `resident.left`.

## Matching medicines

Within a linked resident, a medicine is matched on its prescribed dm+d code: `vmpCode`, or `ampCode`
when the prescription names a brand. A new strength or a different prescribed product is a new item.
A brand change on a generic prescription is the same item.

Each delivery line stands on its own. Two lines for the same resident and medicine are two supplies:
their schedules are added to that medicine, and a line never removes schedules that came on another line.

## Connecting a home

No onboarding-specific API is needed.

1. **Grant access.** In the eMAR's settings, the home turns the pharmacy on.
2. **Link the home.** The pharmacy gives the eMAR its own ID for the home (`pharmacyHomeId`). The eMAR
   stores it against the home once. Deliveries use `pharmacyHomeId`.
3. **Link residents.** On the first delivery, as above. This works whichever system held the resident first.
4. **Go live.** The pharmacy picks a start date. The first delivery after it carries every item in
   full, which also fills the MAR for a home new to the eMAR. Opening stock is counted once
   and booked as `CARRIED_FORWARD`.
5. **Stop.** The home turns access off. Further calls are refused with 403.

Consent to change pharmacy, nomination changes and clinical review stay outside the API.
