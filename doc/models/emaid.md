
# Emaid

## Structure

`Emaid`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emaid` | `str` | Required | The eMAID string |
| `vin` | `str` | Optional | Vehicle Identification Number |
| `pcid` | `str` | Optional | Payment Contract ID |
| `pki_contract_start_date` | `datetime` | Optional | PKI contract start date |
| `pki_contract_end_date` | `datetime` | Optional | PKI contract end date |
| `type_of_emaid` | [`TypeOfEmaidEnum`](../../doc/models/type-of-emaid-enum.md) | Required | The type of eMAID. |
| `status` | [`Status2Enum`](../../doc/models/status-2-enum.md) | Required | - |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.emaid import Emaid
from emobilityvmspocpiapis.models.status_2_enum import Status2Enum
from emobilityvmspocpiapis.models.type_of_emaid_enum import TypeOfEmaidEnum

emaid = Emaid(
    emaid='EMAID-0012345678',
    type_of_emaid=TypeOfEmaidEnum.PLUG_AND_CHARGE,
    status=Status2Enum.DEACTIVATED,
    vin='1HGCM82633A123456',
    pcid='PCID-A1B2C3D4E5',
    pki_contract_start_date=dateutil.parser.parse('2026-01-01T00:00:00Z'),
    pki_contract_end_date=dateutil.parser.parse('2026-12-31T00:00:00Z')
)
```

