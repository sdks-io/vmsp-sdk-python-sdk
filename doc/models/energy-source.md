
# Energy Source

Key-value pairs (enum + percentage) of energy sources. All given values of all categories should add up to 100 percent.

## Structure

`EnergySource`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source` | [`EnergySourceCategoryEnum`](../../doc/models/energy-source-category-enum.md) | Required | Categories of energy sources. |
| `percentage` | `float` | Required | Percentage of this source (0-100) in the mix. |

## Example

```python
from emobilityvmspocpiapis.models.energy_source import EnergySource
from emobilityvmspocpiapis.models.energy_source_category_enum import EnergySourceCategoryEnum

energy_source = EnergySource(
    source=EnergySourceCategoryEnum.NUCLEAR,
    percentage=230.94
)
```

