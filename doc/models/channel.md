
# Channel

*This model accepts additional fields of type Object.*

## Structure

`Channel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | The unique string that we created to identify the Channel resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Channel resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ServiceSid` | `String` | Optional | The SID of the [Service](https://www.twilio.com/docs/chat/rest/service-resource) the Channel resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getServiceSid() | setServiceSid(String serviceSid) |
| `FriendlyName` | `String` | Optional | The string that you assigned to describe the resource. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `UniqueName` | `String` | Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. | String getUniqueName() | setUniqueName(String uniqueName) |
| `Attributes` | `String` | Optional | The JSON string that stores application-specific data. If attributes have not been set, `{}` is returned. | String getAttributes() | setAttributes(String attributes) |
| `Type` | [`ChannelChannelType`](../../doc/models/channel-channel-type.md) | Optional | The visibility of the channel. Can be: `public` or `private`. | ChannelChannelType getType() | setType(ChannelChannelType type) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `CreatedBy` | `String` | Optional | The `identity` of the User that created the channel. If the Channel was created by using the API, the value is `system`. | String getCreatedBy() | setCreatedBy(String createdBy) |
| `MembersCount` | `Integer` | Optional | The number of Members in the Channel.<br><br>**Default**: `0` | Integer getMembersCount() | setMembersCount(Integer membersCount) |
| `MessagesCount` | `Integer` | Optional | The number of Messages that have been passed in the Channel.<br><br>**Default**: `0` | Integer getMessagesCount() | setMessagesCount(Integer messagesCount) |
| `MessagingServiceSid` | `String` | Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this channel belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` | String getMessagingServiceSid() | setMessagingServiceSid(String messagingServiceSid) |
| `Url` | `String` | Optional | The absolute URL of the Channel resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "members_count": 0,
  "messages_count": 0,
  "sid": "sid0",
  "account_sid": "account_sid4",
  "service_sid": "service_sid4",
  "friendly_name": "friendly_name4",
  "unique_name": "unique_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

