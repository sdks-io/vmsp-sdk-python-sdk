
# Price Component

A Price Component describes how a certain amount of a certain dimension being consumed translates into an amount of money owed.

## Structure

`PriceComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`TariffDimensionTypeEnum`](../../doc/models/tariff-dimension-type-enum.md) | Required | Defines the dimension of a tariff. |
| `price` | `float` | Required | Price per unit for this dimension. This is including or excluding taxes according to the tax_included field of the Tariff that this PriceComponent is contained in. |
| `vat` | `float` | Optional | Applicable VAT percentage for this tariff dimension. If omitted, no VAT is applicable. |
| `step_size` | `int` | Required | Minimum amount to be billed. That is, the dimension will be billed in this step_size<br>blocks. Consumed amounts are rounded up to the smallest multiple of step_size that is<br>greater than the consumed amount. For example: if type is TIME and step_size has a<br>value of 300, then time will be billed in blocks of 5 minutes. If 6 minutes were<br>consumed, 10 minutes (2 blocks of step_size) will be billed. |

## Example

```python
from emobilityvmspocpiapis.models.price_component import PriceComponent
from emobilityvmspocpiapis.models.tariff_dimension_type_enum import TariffDimensionTypeEnum

price_component = PriceComponent(
    mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
    price=14.74,
    step_size=76,
    vat=63.82
)
```

