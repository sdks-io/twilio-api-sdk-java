
# Service 2

*This model accepts additional fields of type Object.*

## Structure

`Service2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | The unique string that we created to identify the Service resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Service resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `FriendlyName` | `String` | Optional | The name that appears in the body of your verification messages. It can be up to 30 characters long and can include letters, numbers, spaces, dashes, underscores. Phone numbers, special characters or links are NOT allowed. It cannot contain more than 4 (consecutive or non-consecutive) digits. **This value should not contain PII.** | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `CodeLength` | `Integer` | Optional | The length of the verification code to generate.<br><br>**Default**: `0` | Integer getCodeLength() | setCodeLength(Integer codeLength) |
| `LookupEnabled` | `Boolean` | Optional | Whether to perform a lookup with each verification started and return info about the phone number. | Boolean getLookupEnabled() | setLookupEnabled(Boolean lookupEnabled) |
| `Psd2Enabled` | `Boolean` | Optional | Whether to pass PSD2 transaction parameters when starting a verification. | Boolean getPsd2Enabled() | setPsd2Enabled(Boolean psd2Enabled) |
| `SkipSmsToLandlines` | `Boolean` | Optional | Whether to skip sending SMS verifications to landlines. Requires `lookup_enabled`. | Boolean getSkipSmsToLandlines() | setSkipSmsToLandlines(Boolean skipSmsToLandlines) |
| `DtmfInputRequired` | `Boolean` | Optional | Whether to ask the user to press a number before delivering the verify code in a phone call. | Boolean getDtmfInputRequired() | setDtmfInputRequired(Boolean dtmfInputRequired) |
| `TtsName` | `String` | Optional | The name of an alternative text-to-speech service to use in phone calls. Applies only to TTS languages. | String getTtsName() | setTtsName(String ttsName) |
| `DoNotShareWarningEnabled` | `Boolean` | Optional | Whether to add a security warning at the end of an SMS verification body. Disabled by default and applies only to SMS. Example SMS body: `Your AppName verification code is: 1234. Don’t share this code with anyone; our employees will never ask for the code` | Boolean getDoNotShareWarningEnabled() | setDoNotShareWarningEnabled(Boolean doNotShareWarningEnabled) |
| `CustomCodeEnabled` | `Boolean` | Optional | Whether to allow sending verifications with a custom code instead of a randomly generated one. | Boolean getCustomCodeEnabled() | setCustomCodeEnabled(Boolean customCodeEnabled) |
| `Push` | `Object` | Optional | Configurations for the Push factors (channel) created under this Service. | Object getPush() | setPush(Object push) |
| `Totp` | `Object` | Optional | Configurations for the TOTP factors (channel) created under this Service. | Object getTotp() | setTotp(Object totp) |
| `DefaultTemplateSid` | `String` | Optional | **Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HJ[0-9a-fA-F]{32}$` | String getDefaultTemplateSid() | setDefaultTemplateSid(String defaultTemplateSid) |
| `Whatsapp` | `Object` | Optional | - | Object getWhatsapp() | setWhatsapp(Object whatsapp) |
| `Passkeys` | `Object` | Optional | - | Object getPasskeys() | setPasskeys(Object passkeys) |
| `VerifyEventSubscriptionEnabled` | `Boolean` | Optional | Whether to allow verifications from the service to reach the stream-events sinks if configured | Boolean getVerifyEventSubscriptionEnabled() | setVerifyEventSubscriptionEnabled(Boolean verifyEventSubscriptionEnabled) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Url` | `String` | Optional | The absolute URL of the resource. | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code_length": 0,
  "sid": "sid6",
  "account_sid": "account_sid0",
  "friendly_name": "friendly_name0",
  "lookup_enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

