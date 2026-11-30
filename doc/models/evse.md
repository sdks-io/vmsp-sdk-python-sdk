
# EVSE

The EVSE object describes the part that controls the power supply to a single EV in a single session.
It always belongs to a Location object. The object only contains directions to get from the location
itself to the EVSE (i.e. floor, physical_reference or directions).
An EVSE object has a list of Connectors which can not be used simultaneously: only one connector
per EVSE can be used at the time.

## Structure

`EVSE`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uid` | `str` | Required | Uniquely identifies the EVSE within the CPOs platform (and suboperator platforms).<br>This field can never be changed, modified or renamed. This is the 'technical' identification<br>of the EVSE, not to be used as 'human readable' identification, use the field evse_id for that.<br><br>**Constraints**: *Maximum Length*: `36` |
| `evse_id` | `str` | Optional | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br>Optional because: if an evse_id is to be re-used in the real world, the evse_id can be removed<br>from an EVSE object if the status is set to REMOVED.<br><br>**Constraints**: *Maximum Length*: `48` |
| `status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |
| `status_schedule` | [`List[StatusSchedule]`](../../doc/models/status-schedule.md) | Optional | Indicates a planned status update of the EVSE. |
| `capabilities` | [`List[CapabilityEnum]`](../../doc/models/capability-enum.md) | Optional | List of functionalities that the EVSE is capable of. |
| `connectors` | [`List[Connector]`](../../doc/models/connector.md) | Required | List of available connectors on the EVSE.<br><br>**Constraints**: *Minimum Items*: `1` |
| `floor_level` | `str` | Optional | Level on which the Charge Point is located (in garage buildings) in the locally displayed numbering scheme.<br><br>**Constraints**: *Maximum Length*: `4` |
| `coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Optional | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `physical_reference` | `str` | Optional | A number/string printed on the outside of the EVSE for visual identification.<br><br>**Constraints**: *Maximum Length*: `100` |
| `directions` | [`List[DisplayText]`](../../doc/models/display-text.md) | Optional | Multi-language human-readable directions when more detailed information on how to reach the EVSE from the Location is required. |
| `parking_restrictions` | [`List[ParkingRestrictionEnum]`](../../doc/models/parking-restriction-enum.md) | Optional | All applicable restrictions on who can charge at the EVSE, apart from those related to the vehicle type. |
| `images` | [`List[Image]`](../../doc/models/image.md) | Optional | Links to images related to the EVSE such as photos or logos. |
| `last_updated` | `datetime` | Required | Timestamp when this EVSE or one of its Connectors was last updated (or created). |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.capability_enum import CapabilityEnum
from emobilityvmspocpiapis.models.connector import Connector
from emobilityvmspocpiapis.models.connector_format_enum import ConnectorFormatEnum
from emobilityvmspocpiapis.models.connector_type_enum import ConnectorTypeEnum
from emobilityvmspocpiapis.models.evse import EVSE
from emobilityvmspocpiapis.models.geo_location import GeoLocation
from emobilityvmspocpiapis.models.power_type_enum import PowerTypeEnum
from emobilityvmspocpiapis.models.status_enum import StatusEnum
from emobilityvmspocpiapis.models.status_schedule import StatusSchedule

evse = EVSE(
    uid='uid2',
    status=StatusEnum.AVAILABLE,
    connectors=[
        Connector(
            id='id8',
            standard=ConnectorTypeEnum.DOMESTIC_C,
            format=ConnectorFormatEnum.SOCKET,
            power_type=PowerTypeEnum.AC_2_PHASE,
            max_voltage=152,
            max_amperage=18,
            last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            max_electric_power=34,
            tariff_ids=[
                'tariff_ids7',
                'tariff_ids8',
                'tariff_ids9'
            ],
            tariff_id='tariff_id2',
            terms_and_conditions='terms_and_conditions2'
        )
    ],
    last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    evse_id='evse_id4',
    status_schedule=[
        StatusSchedule(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            status=StatusEnum.RESERVED,
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        ),
        StatusSchedule(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            status=StatusEnum.RESERVED,
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        ),
        StatusSchedule(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            status=StatusEnum.RESERVED,
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        )
    ],
    capabilities=[
        CapabilityEnum.CREDIT_CARD_PAYABLE,
        CapabilityEnum.CONTACTLESS_CARD_SUPPORT,
        CapabilityEnum.CHIP_CARD_SUPPORT
    ],
    floor_level='floor_level6',
    coordinates=GeoLocation(
        latitude='latitude4',
        longitude='longitude4'
    )
)
```

