# Verify V2 Service

```java
VerifyV2ServiceApi verifyV2ServiceApi = client.getVerifyV2ServiceApi();
```

## Class Name

`VerifyV2ServiceApi`


# Create Service

Create a new Verification Service.

```java
CompletableFuture<ApiResponse<Service2>> createServiceAsync(
    final String friendlyName,
    final Integer codeLength,
    final Boolean lookupEnabled,
    final Boolean skipSmsToLandlines,
    final Boolean dtmfInputRequired,
    final String ttsName,
    final Boolean psd2Enabled,
    final Boolean doNotShareWarningEnabled,
    final Boolean customCodeEnabled,
    final Boolean pushIncludeDate,
    final String pushApnCredentialSid,
    final String pushFcmCredentialSid,
    final String totpIssuer,
    final Integer totpTimeStep,
    final Integer totpCodeLength,
    final Integer totpSkew,
    final String defaultTemplateSid,
    final String whatsappMsgServiceSid,
    final String whatsappFrom,
    final String passkeysRelyingPartyId,
    final String passkeysRelyingPartyName,
    final String passkeysRelyingPartyOrigins,
    final String passkeysAuthenticatorAttachment,
    final String passkeysDiscoverableCredentials,
    final String passkeysUserVerification,
    final Boolean verifyEventSubscriptionEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `friendlyName` | `String` | Form, Required | A descriptive string that you create to describe the verification service. It can be up to 32 characters long. **This value should not contain PII.** |
| `codeLength` | `Integer` | Form, Optional | The length of the verification code to generate. Must be an integer value between 4 and 10, inclusive. |
| `lookupEnabled` | `Boolean` | Form, Optional | Whether to perform a lookup with each verification started and return info about the phone number. |
| `skipSmsToLandlines` | `Boolean` | Form, Optional | Whether to skip sending SMS verifications to landlines. Requires `lookup_enabled`. |
| `dtmfInputRequired` | `Boolean` | Form, Optional | Whether to ask the user to press a number before delivering the verify code in a phone call. |
| `ttsName` | `String` | Form, Optional | The name of an alternative text-to-speech service to use in phone calls. Applies only to TTS languages. |
| `psd2Enabled` | `Boolean` | Form, Optional | Whether to pass PSD2 transaction parameters when starting a verification. |
| `doNotShareWarningEnabled` | `Boolean` | Form, Optional | Whether to add a security warning at the end of an SMS verification body. Disabled by default and applies only to SMS. Example SMS body: `Your AppName verification code is: 1234. Don’t share this code with anyone; our employees will never ask for the code` |
| `customCodeEnabled` | `Boolean` | Form, Optional | Whether to allow sending verifications with a custom code instead of a randomly generated one. |
| `pushIncludeDate` | `Boolean` | Form, Optional | Optional configuration for the Push factors. If true, include the date in the Challenge's response. Otherwise, the date is omitted from the response. See [Challenge](https://www.twilio.com/docs/verify/api/challenge) resource’s details parameter for more info. Default: false. **Deprecated** do not use this parameter. This timestamp value is the same one as the one found in `date_created`, please use that one instead. |
| `pushApnCredentialSid` | `String` | Form, Optional | Optional configuration for the Push factors. Set the APN Credential for this service. This will allow to send push notifications to iOS devices. See [Credential Resource](https://www.twilio.com/docs/notify/api/credential-resource)<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `pushFcmCredentialSid` | `String` | Form, Optional | Optional configuration for the Push factors. Set the FCM Credential for this service. This will allow to send push notifications to Android devices. See [Credential Resource](https://www.twilio.com/docs/notify/api/credential-resource)<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `totpIssuer` | `String` | Form, Optional | Optional configuration for the TOTP factors. Set TOTP Issuer for this service. This will allow to configure the issuer of the TOTP URI. Defaults to the service friendly name if not provided. |
| `totpTimeStep` | `Integer` | Form, Optional | Optional configuration for the TOTP factors. Defines how often, in seconds, are TOTP codes generated. i.e, a new TOTP code is generated every time_step seconds. Must be between 20 and 60 seconds, inclusive. Defaults to 30 seconds |
| `totpCodeLength` | `Integer` | Form, Optional | Optional configuration for the TOTP factors. Number of digits for generated TOTP codes. Must be between 3 and 8, inclusive. Defaults to 6 |
| `totpSkew` | `Integer` | Form, Optional | Optional configuration for the TOTP factors. The number of time-steps, past and future, that are valid for validation of TOTP codes. Must be between 0 and 2, inclusive. Defaults to 1 |
| `defaultTemplateSid` | `String` | Form, Optional | The default message [template](https://www.twilio.com/docs/verify/api/templates). Will be used for all SMS verifications unless explicitly overriden. SMS channel only.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HJ[0-9a-fA-F]{32}$` |
| `whatsappMsgServiceSid` | `String` | Form, Optional | The SID of the Messaging Service containing WhatsApp Sender(s) that Verify will use to send WhatsApp messages to your users.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `whatsappFrom` | `String` | Form, Optional | The number to use as the WhatsApp Sender that Verify will use to send WhatsApp messages to your users.This WhatsApp Sender must be associated with a Messaging Service SID. |
| `passkeysRelyingPartyId` | `String` | Form, Optional | The Relying Party ID for Passkeys. This is the domain of your application, e.g. `example.com`. It is used to identify your application when creating Passkeys. |
| `passkeysRelyingPartyName` | `String` | Form, Optional | The Relying Party Name for Passkeys. This is the name of your application, e.g. `Example App`. It is used to identify your application when creating Passkeys. |
| `passkeysRelyingPartyOrigins` | `String` | Form, Optional | The Relying Party Origins for Passkeys. This is the origin of your application, e.g. `login.example.com,www.example.com`. It is used to identify your application when creating Passkeys, it can have multiple origins split by `,`. |
| `passkeysAuthenticatorAttachment` | `String` | Form, Optional | The Authenticator Attachment for Passkeys. This is the type of authenticator that will be used to create Passkeys. It can be empty or it can have the values `platform`, `cross-platform` or `any`. |
| `passkeysDiscoverableCredentials` | `String` | Form, Optional | Indicates whether credentials must be discoverable by the authenticator. It can be empty or it can have the values `required`, `preferred` or `discouraged`. |
| `passkeysUserVerification` | `String` | Form, Optional | The User Verification for Passkeys. This is the type of user verification that will be used to create Passkeys. It can be empty or it can have the values `required`, `preferred` or `discouraged`. |
| `verifyEventSubscriptionEnabled` | `Boolean` | Form, Optional | Whether to allow verifications from the service to reach the stream-events sinks if configured |

## Server

`Server.DEFAULT5`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Service2`](../../doc/models/service-2.md).

## Example Usage

```java
String friendlyName = "name";
Integer codeLength = 4;
Boolean lookupEnabled = false;
Boolean skipSmsToLandlines = false;
Boolean dtmfInputRequired = false;
String ttsName = "name";
Boolean psd2Enabled = false;
Boolean doNotShareWarningEnabled = false;
Boolean customCodeEnabled = true;
String pushApnCredentialSid = "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String totpIssuer = "test-issuer";
Integer totpTimeStep = 30;
Integer totpCodeLength = 3;
Integer totpSkew = 2;
String defaultTemplateSid = "HJaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
Boolean verifyEventSubscriptionEnabled = false;

verifyV2ServiceApi.createServiceAsync(friendlyName, codeLength, lookupEnabled, skipSmsToLandlines, dtmfInputRequired, ttsName, psd2Enabled, doNotShareWarningEnabled, customCodeEnabled, null, pushApnCredentialSid, null, totpIssuer, totpTimeStep, totpCodeLength, totpSkew, defaultTemplateSid, null, null, null, null, null, null, null, null, verifyEventSubscriptionEnabled).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

