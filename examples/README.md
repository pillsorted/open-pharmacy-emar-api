All IDs, codes and people in these examples are made up. dm+d codes are shown as zeros; use real codes from the current NHSBSA dm+d release.

| File | What it shows |
| --- | --- |
| [delivery.json](delivery.json) | A delivery for one resident: two unchanged medicines, a changed dose, a new medicine, an as-required medicine with no dose, a reducing dose with its directions in the label only, and an inhaler whose dose is text only (`doseText`) |
| [delivery-result.json](delivery-result.json) | The eMAR's response: six lines accepted, one rejected |
| [delivery-retry-result.json](delivery-retry-result.json) | The response when the same delivery is sent again after the rejected line is fixed: accepted lines are `ALREADY_RECEIVED`, the fixed line is accepted |
| [medication-item-regular-plus-prn.json](medication-item-regular-plus-prn.json) | One medication item with a regular and a PRN schedule sharing one stock balance |
| [event.json](event.json) | A `delivery.checked_in` webhook |
