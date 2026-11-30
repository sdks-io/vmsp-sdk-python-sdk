
# Business Details

Business details of an operator, suboperator, or owner.

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the operator.<br><br>**Constraints**: *Maximum Length*: `100` |
| `website` | `str` | Optional | Link to the operator's website. |
| `logo` | [`Image`](../../doc/models/image.md) | Optional | This class references an image related to an EVSE in terms of a file name or url.<br>Per charge point an unlimited number of images of each type is allowed.<br>Recommended are at least two images where one is a network or provider logo and the second is a station photo. |

## Example

```python
from emobilityvmspocpiapis.models.business_details import BusinessDetails
from emobilityvmspocpiapis.models.image import Image
from emobilityvmspocpiapis.models.image_category_enum import ImageCategoryEnum

business_details = BusinessDetails(
    name='name8',
    website='website6',
    logo=Image(
        url='url8',
        category=ImageCategoryEnum.OTHER,
        mtype='type6',
        thumbnail='thumbnail0',
        width=88,
        height=60
    )
)
```

