
# Binding

*This model accepts additional fields of type Object.*

## Structure

`Binding`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | The unique string that we created to identify the Binding resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^BS[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Binding resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ServiceSid` | `String` | Optional | The SID of the [Service](https://www.twilio.com/docs/notify/api/service-resource) the resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getServiceSid() | setServiceSid(String serviceSid) |
| `CredentialSid` | `String` | Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) resource to be used to send notifications to this Binding. If present, this overrides the Credential specified in the Service resource. Applicable only to `apn`, `fcm`, and `gcm` type Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` | String getCredentialSid() | setCredentialSid(String credentialSid) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `NotificationProtocolVersion` | `String` | Optional | The protocol version to use to send the notification. This defaults to the value of `default_xxxx_notification_protocol_version` in the [Service](https://www.twilio.com/docs/notify/api/service-resource) for the protocol. The current version is `"3"` for `apn`, `fcm`, and `gcm` type Bindings. The parameter is not applicable to `sms` and `facebook-messenger` type Bindings as the data format is fixed. | String getNotificationProtocolVersion() | setNotificationProtocolVersion(String notificationProtocolVersion) |
| `Endpoint` | `String` | Optional | Deprecated. | String getEndpoint() | setEndpoint(String endpoint) |
| `Identity` | `String` | Optional | The `identity` value that uniquely identifies the resource's [User](https://www.twilio.com/docs/chat/rest/user-resource) within the [Service](https://www.twilio.com/docs/notify/api/service-resource). Up to 20 Bindings can be created for the same Identity in a given Service. | String getIdentity() | setIdentity(String identity) |
| `BindingType` | `String` | Optional | The transport technology to use for the Binding. Can be: `apn`, `fcm`, `gcm`, `sms`, or `facebook-messenger`. | String getBindingType() | setBindingType(String bindingType) |
| `Address` | `String` | Optional | The channel-specific address. For APNS, the device token. For FCM and GCM, the registration token. For SMS, a phone number in E.164 format. For Facebook Messenger, the Messenger ID of the user or a phone number in E.164 format. | String getAddress() | setAddress(String address) |
| `Tags` | `List<String>` | Optional | The list of tags associated with this Binding. Tags can be used to select the Bindings to use when sending a notification. Maximum 20 tags are allowed. | List<String> getTags() | setTags(List<String> tags) |
| `Url` | `String` | Optional | The absolute URL of the Binding resource. | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid0",
  "account_sid": "account_sid4",
  "service_sid": "service_sid4",
  "credential_sid": "credential_sid8",
  "date_created": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

