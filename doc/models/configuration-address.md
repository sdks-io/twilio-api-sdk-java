
# Configuration Address

*This model accepts additional fields of type Object.*

## Structure

`ConfigurationAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IG[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) the address belongs to<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `Type` | `String` | Optional | Type of Address, value can be `whatsapp` or `sms`. | String getType() | setType(String type) |
| `Address` | `String` | Optional | The unique address to be configured. The address can be a whatsapp address or phone number | String getAddress() | setAddress(String address) |
| `FriendlyName` | `String` | Optional | The human-readable name of this configuration, limited to 256 characters. Optional. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `AutoCreation` | `Object` | Optional | Auto Creation configuration for the address. | Object getAutoCreation() | setAutoCreation(Object autoCreation) |
| `DateCreated` | `LocalDateTime` | Optional | The date that this resource was created. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date that this resource was last updated. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Url` | `String` | Optional | An absolute API resource URL for this address configuration. | String getUrl() | setUrl(String url) |
| `AddressCountry` | `String` | Optional | An ISO 3166-1 alpha-2n country code which the address belongs to. This is currently only applicable to short code addresses. | String getAddressCountry() | setAddressCountry(String addressCountry) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid4",
  "account_sid": "account_sid8",
  "type": "type8",
  "address": "address8",
  "friendly_name": "friendly_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

