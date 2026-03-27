
# Credential

*This model accepts additional fields of type Object.*

## Structure

`Credential`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this credential.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `FriendlyName` | `String` | Optional | The human-readable name of this credential, limited to 64 characters. Optional. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `Type` | [`CredentialPushType`](../../doc/models/credential-push-type.md) | Optional | The type of push-notification service the credential is for. Can be: `fcm`, `gcm`, or `apn`. | CredentialPushType getType() | setType(CredentialPushType type) |
| `Sandbox` | `String` | Optional | [APN only] Whether to send the credential to sandbox APNs. Can be `true` to send to sandbox APNs or `false` to send to production. | String getSandbox() | setSandbox(String sandbox) |
| `DateCreated` | `LocalDateTime` | Optional | The date that this resource was created. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date that this resource was last updated. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Url` | `String` | Optional | An absolute API resource URL for this credential. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid2",
  "account_sid": "account_sid6",
  "friendly_name": "friendly_name6",
  "type": "gcm",
  "sandbox": "sandbox8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

