
# Additional Geo Location

This class defines an additional geo location that is relevant for the Charge Point. The geodetic system to be used is WGS 84.

## Structure

`AdditionalGeoLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `latitude` | `str` | Required | Latitude of the point in decimal degree. Example 50.770774. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `-?[0-9]{1,2}\.[0-9]{5,7}` |
| `longitude` | `str` | Required | Longitude of the point in decimal degree. Example -126.104965. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `11`, *Pattern*: `-?[0-9]{1,3}\.[0-9]{5,7}` |
| `name` | [`DisplayText`](../../doc/models/display-text.md) | Optional | Multi-language text with a language code and text value. |

## Example

```python
from emobilityvmspocpiapis.models.additional_geo_location import AdditionalGeoLocation
from emobilityvmspocpiapis.models.display_text import DisplayText

additional_geo_location = AdditionalGeoLocation(
    latitude='latitude0',
    longitude='longitude0',
    name=DisplayText(
        language='language2',
        text='text0'
    )
)
```

