
# V3 Locations Response 1

## Structure

`V3LocationsResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`Location1`](../../doc/models/location-1.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.geo_location import GeoLocation
from emobilityvmspocpiapis.models.location_1 import Location1
from emobilityvmspocpiapis.models.v_3_locations_response_1 import V3LocationsResponse1

v_3_locations_response_1 = V3LocationsResponse1(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message2',
    data=Location1(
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
)
```

