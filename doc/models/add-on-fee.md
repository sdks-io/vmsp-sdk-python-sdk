
# Add on Fee

## Structure

`AddOnFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | [`ChargeTypeEnum`](../../doc/models/charge-type-enum.md) | Optional | - |
| `description` | `str` | Optional | Description of the add-on fee |
| `amount` | `float` | Optional | Amount of the add-on fee |
| `fee_charged` | `float` | Optional | Fee charged |
| `mtype` | [`AddOnFeeTypeEnum`](../../doc/models/add-on-fee-type-enum.md) | Optional | - |

## Example

```python
from emobilityvmspocpiapis.models.add_on_fee import AddOnFee
from emobilityvmspocpiapis.models.add_on_fee_type_enum import AddOnFeeTypeEnum
from emobilityvmspocpiapis.models.charge_type_enum import ChargeTypeEnum

add_on_fee = AddOnFee(
    name=ChargeTypeEnum.TAX,
    description='description6',
    amount=251.98,
    fee_charged=35.08,
    mtype=AddOnFeeTypeEnum.HOURLY
)
```

