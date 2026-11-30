
# Environmental Impact

Amount of waste produced/emitted per kWh.

## Structure

`EnvironmentalImpact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | [`EnvironmentalImpactCategoryEnum`](../../doc/models/environmental-impact-category-enum.md) | Required | Categories of environmental impact values. |
| `amount` | `float` | Required | Amount of this portion in g/kWh. |

## Example

```python
from emobilityvmspocpiapis.models.environmental_impact import EnvironmentalImpact
from emobilityvmspocpiapis.models.environmental_impact_category_enum import EnvironmentalImpactCategoryEnum

environmental_impact = EnvironmentalImpact(
    category=EnvironmentalImpactCategoryEnum.NUCLEAR_WASTE,
    amount=248.52
)
```

