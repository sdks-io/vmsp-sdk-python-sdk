
# Parking Restriction Enum

This value, if provided, represents the restriction to the parking spot for different purposes.

## Enumeration

`ParkingRestrictionEnum`

## Fields

| Name |
|  --- |
| `EV_ONLY` |
| `PLUGGED` |
| `DISABLED` |
| `CUSTOMERS` |
| `MOTORCYCLES` |
| `EMPLOYEES` |
| `TAXIS` |
| `TENANTS` |

## Example

```python
from emobilityvmspocpiapis.models.parking_restriction_enum import ParkingRestrictionEnum

parking_restriction = ParkingRestrictionEnum.TAXIS
```

