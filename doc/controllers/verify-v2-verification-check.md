# Verify V2 Verification Check

```java
VerifyV2VerificationCheckApi verifyV2VerificationCheckApi = client.getVerifyV2VerificationCheckApi();
```

## Class Name

`VerifyV2VerificationCheckApi`


# Create Verification Check

challenge a specific Verification Check.

```java
CompletableFuture<ApiResponse<VerificationCheck>> createVerificationCheckAsync(
    final String serviceSid,
    final String code,
    final String to,
    final String verificationSid,
    final String amount,
    final String payee,
    final String snaClientToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceSid` | `String` | Template, Required | The SID of the verification [Service](https://www.twilio.com/docs/verify/api/service) to create the resource under.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `code` | `String` | Form, Optional | The 4-10 character string being verified. |
| `to` | `String` | Form, Optional | The phone number or [email](https://www.twilio.com/docs/verify/email) to verify. Either this parameter or the `verification_sid` must be specified. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `verificationSid` | `String` | Form, Optional | A SID that uniquely identifies the Verification Check. Either this parameter or the `to` phone number/[email](https://www.twilio.com/docs/verify/email) must be specified.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VE[0-9a-fA-F]{32}$` |
| `amount` | `String` | Form, Optional | The amount of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `payee` | `String` | Form, Optional | The payee of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `snaClientToken` | `String` | Form, Optional | A sna client token received in sna url invocation response needs to be passed in Verification Check request and should match to get successful response. |

## Server

`Server.DEFAULT5`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`VerificationCheck`](../../doc/models/verification-check.md).

## Example Usage

```java
String serviceSid = "ServiceSid8";
String code = "1234";
String to = "+15017122661";
String verificationSid = "VEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String amount = "€39.99";
String payee = "Acme Inc.";

verifyV2VerificationCheckApi.createVerificationCheckAsync(serviceSid, code, to, verificationSid, amount, payee, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "sid": "VEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "service_sid": "VAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "to": "+15017122661",
  "channel": "sms",
  "status": "approved",
  "valid": true,
  "amount": null,
  "payee": null,
  "sna_attempts_error_codes": [],
  "date_created": "2015-07-30T20:00:00Z",
  "date_updated": "2015-07-30T20:00:00Z"
}
```

