
# Benefit

## Structure

`Benefit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `benefit_id` | `str` | Required | Unique identifier for the benefit. |
| `benefit_type` | `str` | Required, Constant | Type of benefit.<br><br>**Value**: `"WALLET"` |
| `benefit_unit` | `str` | Required, Constant | Unit of the benefit.<br><br>**Value**: `"CREDIT"` |
| `name` | `str` | Required | Name of the benefit. |
| `currency` | `str` | Optional | Currency code, ISO4217. |
| `priority` | `int` | Required | Priority level of the benefit. |
| `cpos_included` | `List[str]` | Optional | List of CPO IDs that are included for this benefit. If specified, only these CPOs are eligible. If not specified along with cpos_excluded, all CPOs are included. |
| `cpos_excluded` | `List[str]` | Optional | List of CPO IDs that are excluded from this benefit. If specified, all CPOs except these are eligible. |
| `initial_value` | `float` | Optional | Initial credit value assigned to the benefit, if applicable. |
| `remaining_value` | `float` | Optional | Remaining credit value associated with the benefit, reflecting what is left for the customer to use. |
| `activated_on` | `datetime` | Required | Date when the benefit was activated for the customer in ISO 8601 format. |
| `expires_on` | `datetime` | Required | Expiration date of the benefit, indicating until when it remains valid in ISO 8601 format. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.benefit import Benefit

benefit = Benefit(
    benefit_id='ionna-wallet',
    name='IONNA wallet',
    priority=1,
    activated_on=dateutil.parser.parse('2026-01-01T00:00:00Z'),
    expires_on=dateutil.parser.parse('2026-12-31T00:00:00Z'),
    currency='USD',
    cpos_included=[
        'ION'
    ],
    cpos_excluded=[
        'TSL'
    ],
    initial_value=300,
    remaining_value=250
)
```

