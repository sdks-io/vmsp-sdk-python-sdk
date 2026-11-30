
# Cdr Token

Token information used to start a charging session, containing all relevant information to identify the unique token.

## Structure

`CdrToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_code` | `str` | Required | ISO-3166 alpha-2 country code of the eMSP that 'owns' this Token.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `party_id` | `str` | Required | ID of the eMSP that 'owns' this Token (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `mtype` | [`TokenTypeEnum`](../../doc/models/token-type-enum.md) | Required | The type of token. |
| `contract_id` | `str` | Required | Uniquely identifies the EV Driver contract token within the eMSP's platform (and suboperator platforms). Recommended to follow the specification for eMA ID from "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```python
from emobilityvmspocpiapis.models.cdr_token import CdrToken
from emobilityvmspocpiapis.models.token_type_enum import TokenTypeEnum

cdr_token = CdrToken(
    country_code='country_code8',
    party_id='party_id4',
    mtype=TokenTypeEnum.OTHER,
    contract_id='contract_id0'
)
```

