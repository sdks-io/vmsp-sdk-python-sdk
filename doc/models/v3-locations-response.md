
# V3 Locations Response

## Structure

`V3LocationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`List[Location]`](../../doc/models/location.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.geo_location import GeoLocation
from emobilityvmspocpiapis.models.location import Location
from emobilityvmspocpiapis.models.v_3_locations_response import V3LocationsResponse

v_3_locations_response = V3LocationsResponse(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message0',
    data=[
        Location(
            country_code='country_code0',
            party_id='party_id2',
            id='id0',
            publish=False,
            address='address6',
            city='city0',
            country='country4',
            coordinates=GeoLocation(
                latitude='latitude4',
                longitude='longitude4'
            ),
            time_zone='time_zone2',
            last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            charging_accessibility='charging_accessibility0',
            name='name0',
            postal_code='postal_code2',
            state='state6',
            province='province4'
        )
    ]
)
```

