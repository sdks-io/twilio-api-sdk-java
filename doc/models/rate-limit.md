
# Rate Limit

*This model accepts additional fields of type Object.*

## Structure

`RateLimit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | A 34 character string that uniquely identifies this Rate Limit.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RK[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `ServiceSid` | `String` | Optional | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) the resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` | String getServiceSid() | setServiceSid(String serviceSid) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Rate Limit resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `UniqueName` | `String` | Optional | Provides a unique and addressable name to be assigned to this Rate Limit, assigned by the developer, to be optionally used in addition to SID. **This value should not contain PII.** | String getUniqueName() | setUniqueName(String uniqueName) |
| `Description` | `String` | Optional | Description of this Rate Limit | String getDescription() | setDescription(String description) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Url` | `String` | Optional | The URL of this resource. | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid8",
  "service_sid": "service_sid4",
  "account_sid": "account_sid2",
  "unique_name": "unique_name0",
  "description": "description6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

