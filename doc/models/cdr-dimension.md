
# Cdr Dimension

A dimension value for a charging period.

## Structure

`CdrDimension`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`CdrDimensionTypeEnum`](../../doc/models/cdr-dimension-type-enum.md) | Required | Defines the type of a CDR dimension. Some of these values are not useful for CDRs,<br>and SHALL therefore only be used in Sessions (marked as Session Only). |
| `volume` | `float` | Required | Volume of the dimension consumed, measured according to the dimension type. |

## Example

```python
from emobilityvmspocpiapis.models.cdr_dimension import CdrDimension
from emobilityvmspocpiapis.models.cdr_dimension_type_enum import CdrDimensionTypeEnum

cdr_dimension = CdrDimension(
    mtype=CdrDimensionTypeEnum.RESERVATION_EXPIRES,
    volume=164.92
)
```

