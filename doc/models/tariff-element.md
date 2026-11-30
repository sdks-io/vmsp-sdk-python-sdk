
# Tariff Element

A Tariff Element is a group of Price Components that share a set of restrictions under
which they apply. That the Price Components share the same restrictions does not mean that
at any time, they either all apply or all do not apply. Applicable Price Components are
looked up separately for each dimension.

## Structure

`TariffElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `price_components` | [`List[PriceComponent]`](../../doc/models/price-component.md) | Required | List of Price Components that each describe how a certain dimension is priced.<br><br>**Constraints**: *Minimum Items*: `1` |
| `restrictions` | [`TariffRestrictions`](../../doc/models/tariff-restrictions.md) | Optional | A TariffRestrictions object describes if and when a Tariff Element becomes active or<br>inactive during a Charging Session. These restrictions are not to be interpreted as making<br>the Tariff Element applicable or not applicable for the entire Charging Session. When more<br>than one restriction is set, they are to be treated as a logical AND. |

## Example

```python
from emobilityvmspocpiapis.models.price_component import PriceComponent
from emobilityvmspocpiapis.models.tariff_dimension_type_enum import TariffDimensionTypeEnum
from emobilityvmspocpiapis.models.tariff_element import TariffElement
from emobilityvmspocpiapis.models.tariff_restrictions import TariffRestrictions

tariff_element = TariffElement(
    price_components=[
        PriceComponent(
            mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
            price=107.9,
            step_size=52,
            vat=186.46
        )
    ],
    restrictions=TariffRestrictions(
        start_time='start_time2',
        end_time='end_time6',
        start_date='start_date2',
        end_date='end_date4',
        min_kwh=49.54
    )
)
```

