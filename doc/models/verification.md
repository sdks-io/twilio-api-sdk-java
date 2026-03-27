
# Verification

*This model accepts additional fields of type Object.*

## Structure

`Verification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sid` | `String` | Optional | The unique string that we created to identify the Verification resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VE[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `ServiceSid` | `String` | Optional | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) the resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` | String getServiceSid() | setServiceSid(String serviceSid) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Verification resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `To` | `String` | Optional | The phone number or [email](https://www.twilio.com/docs/verify/email) being verified. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). | String getTo() | setTo(String to) |
| `Channel` | [`VerificationEnumChannel`](../../doc/models/verification-enum-channel.md) | Optional | The verification method used. One of: [`email`](https://www.twilio.com/docs/verify/email), `sms`, `whatsapp`, `call`, `sna`, or `rcs`. | VerificationEnumChannel getChannel() | setChannel(VerificationEnumChannel channel) |
| `Status` | `String` | Optional | The status of the verification. Can be: `pending`, `approved`, `canceled`, `max_attempts_reached`, `deleted`, `failed` or `expired`. | String getStatus() | setStatus(String status) |
| `Valid` | `Boolean` | Optional | Use "status" instead. Legacy property indicating whether the verification was successful. | Boolean getValid() | setValid(Boolean valid) |
| `Lookup` | `Object` | Optional | Information about the phone number being verified. | Object getLookup() | setLookup(Object lookup) |
| `Amount` | `String` | Optional | The amount of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. | String getAmount() | setAmount(String amount) |
| `Payee` | `String` | Optional | The payee of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. | String getPayee() | setPayee(String payee) |
| `SendCodeAttempts` | `List<Object>` | Optional | An array of verification attempt objects containing the channel attempted and the channel-specific transaction SID. | List<Object> getSendCodeAttempts() | setSendCodeAttempts(List<Object> sendCodeAttempts) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Sna` | `Object` | Optional | The set of fields used for a silent network auth (`sna`) verification. Contains a single field with the URL to be invoked to verify the phone number. | Object getSna() | setSna(Object sna) |
| `Url` | `String` | Optional | The absolute URL of the Verification resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sid": "sid2",
  "service_sid": "service_sid2",
  "account_sid": "account_sid6",
  "to": "to6",
  "channel": "sna",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

