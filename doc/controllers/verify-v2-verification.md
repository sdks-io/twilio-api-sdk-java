# Verify V2 Verification

```java
VerifyV2VerificationApi verifyV2VerificationApi = client.getVerifyV2VerificationApi();
```

## Class Name

`VerifyV2VerificationApi`


# Create Verification

Create a new Verification using a Service

```java
CompletableFuture<ApiResponse<Verification>> createVerificationAsync(
    final String serviceSid,
    final String to,
    final String channel,
    final String customFriendlyName,
    final String customMessage,
    final String sendDigits,
    final String locale,
    final String customCode,
    final String amount,
    final String payee,
    final Object rateLimits,
    final Object channelConfiguration,
    final String appHash,
    final String templateSid,
    final String templateCustomSubstitutions,
    final String deviceIp,
    final Boolean enableSnaClientToken,
    final VerificationEnumRiskCheck riskCheck,
    final String tags)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceSid` | `String` | Template, Required | The SID of the verification [Service](https://www.twilio.com/docs/verify/api/service) to create the resource under.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `to` | `String` | Form, Required | The phone number or [email](https://www.twilio.com/docs/verify/email) to verify. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `channel` | `String` | Form, Required | The verification method to use. One of: [`email`](https://www.twilio.com/docs/verify/email), `sms`, `whatsapp`, `call`, `sna` or `auto`. |
| `customFriendlyName` | `String` | Form, Optional | A custom user defined friendly name that overwrites the existing one in the verification message |
| `customMessage` | `String` | Form, Optional | The text of a custom message to use for the verification. |
| `sendDigits` | `String` | Form, Optional | The digits to send after a phone call is answered, for example, to dial an extension. For more information, see the Programmable Voice documentation of [sendDigits](https://www.twilio.com/docs/voice/twiml/number#attributes-sendDigits). |
| `locale` | `String` | Form, Optional | Locale will automatically resolve based on phone number country code for SMS, WhatsApp, and call channel verifications. It will fallback to English or the template’s default translation if the selected translation is not available. This parameter will override the automatic locale resolution. [See supported languages and more information here](https://www.twilio.com/docs/verify/supported-languages). |
| `customCode` | `String` | Form, Optional | A pre-generated code to use for verification. The code can be between 4 and 10 characters, inclusive. |
| `amount` | `String` | Form, Optional | The amount of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `payee` | `String` | Form, Optional | The payee of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `rateLimits` | `Object` | Form, Optional | The custom key-value pairs of Programmable Rate Limits. Keys correspond to `unique_name` fields defined when [creating your Rate Limit](https://www.twilio.com/docs/verify/api/service-rate-limits). Associated value pairs represent values in the request that you are rate limiting on. You may include multiple Rate Limit values in each request. |
| `channelConfiguration` | `Object` | Form, Optional | [`email`](https://www.twilio.com/docs/verify/email) channel configuration in json format. The fields 'from' and 'from_name' are optional but if included the 'from' field must have a valid email address. |
| `appHash` | `String` | Form, Optional | Your [App Hash](https://developers.google.com/identity/sms-retriever/verify#computing_your_apps_hash_string) to be appended at the end of your verification SMS body. Applies only to SMS. Example SMS body: `<#> Your AppName verification code is: 1234 He42w354ol9`. |
| `templateSid` | `String` | Form, Optional | The message [template](https://www.twilio.com/docs/verify/api/templates). If provided, will override the default template for the Service. SMS and Voice channels only.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HJ[0-9a-fA-F]{32}$` |
| `templateCustomSubstitutions` | `String` | Form, Optional | A stringified JSON object in which the keys are the template's special variables and the values are the variables substitutions. |
| `deviceIp` | `String` | Form, Optional | Strongly encouraged if using the auto channel. The IP address of the client's device. If provided, it has to be a valid IPv4 or IPv6 address. |
| `enableSnaClientToken` | `Boolean` | Form, Optional | An optional Boolean value to indicate the requirement of sna client token in the SNA URL invocation response for added security. This token must match in the Verification Check request to confirm phone number verification. |
| `riskCheck` | [`VerificationEnumRiskCheck`](../../doc/models/verification-enum-risk-check.md) | Form, Optional | Risk_check overrides Fraud Prevention measures like Fraud Guard, Geo Permissions etc per verification attempt basis, allowing Verify to block traffic considered fraudulent if enabled or bypass active protections if disabled. Can be: `enable`(default) or `disable`. For SMS channel only. |
| `tags` | `String` | Form, Optional | A string containing a JSON map of key value pairs of tags to be recorded as metadata for the message. The object may contain up to 10 tags. Keys and values can each be up to 128 characters in length. |

## Server

`Server.DEFAULT5`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Verification`](../../doc/models/verification.md).

## Example Usage

```java
String serviceSid = "ServiceSid8";
String to = "+15017122661";
String channel = "sms";
String customFriendlyName = "custom_friendly_name";
String customMessage = "custom_message";
String sendDigits = "ww1";
String locale = "en";
String customCode = "custom_code";
String amount = "€39.99";
String payee = "Acme Inc.";
Object rateLimits = ApiHelper.deserialize("{\"my_rate_limit_key\":\"abc\"}");
Object channelConfiguration = ApiHelper.deserialize("{\"from\":\"foo@bar.com\",\"from_name\":\"Bar Inc.\",\"substitutions\":{\"username\":\"ms. baz\"},\"template_id\":\"Dxxxxxxxxxx\"}");
String appHash = "AAAAAAAAAAA";
String templateSid = "HJaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String templateCustomSubstitutions = "{\"AppName\": \"MyApp\", \"Contact\":\"12345689\"}";
String deviceIp = "0.000.00.000";
VerificationEnumRiskCheck riskCheck = VerificationEnumRiskCheck.ENABLE;
String tags = "{\"tenant_id\": \"12345\"}";

verifyV2VerificationApi.createVerificationAsync(serviceSid, to, channel, customFriendlyName, customMessage, sendDigits, locale, customCode, amount, payee, rateLimits, channelConfiguration, appHash, templateSid, templateCustomSubstitutions, deviceIp, null, riskCheck, tags).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof V2ServicesVerifications429ErrorException) {
        V2ServicesVerifications429ErrorException v2ServicesVerifications429ErrorException = (V2ServicesVerifications429ErrorException) cause;
        v2ServicesVerifications429ErrorException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 429 | Too Many Requests | [`V2ServicesVerifications429ErrorException`](../../doc/models/v2-services-verifications-429-error-exception.md) |

