
# Safelist 1

*This model accepts additional fields of type Object.*

## Structure

`Safelist1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | The unique string that we created to identify the SafeList resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^GN[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `PhoneNumber` | `String` | Optional | The phone number in SafeList. | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `Url` | `String` | Optional | The absolute URL of the SafeList resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid4",
  "phone_number": "phone_number8",
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

