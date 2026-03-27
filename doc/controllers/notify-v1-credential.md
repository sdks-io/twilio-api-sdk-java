# Notify V1 Credential

```java
NotifyV1CredentialApi notifyV1CredentialApi = client.getNotifyV1CredentialApi();
```

## Class Name

`NotifyV1CredentialApi`

## Methods

* [List Credential](../../doc/controllers/notify-v1-credential.md#list-credential)
* [Create Credential](../../doc/controllers/notify-v1-credential.md#create-credential)
* [Fetch Credential](../../doc/controllers/notify-v1-credential.md#fetch-credential)
* [Update Credential](../../doc/controllers/notify-v1-credential.md#update-credential)
* [Delete Credential](../../doc/controllers/notify-v1-credential.md#delete-credential)


# List Credential

```java
CompletableFuture<ApiResponse<ListCredentialResponse>> listCredentialAsync(
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT3`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListCredentialResponse`](../../doc/models/list-credential-response.md).

## Example Usage

```java
notifyV1CredentialApi.listCredentialAsync(null, null, null).thenAccept(result -> {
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
  "credentials": [
    {
      "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "friendly_name": "Test slow create",
      "type": "apn",
      "sandbox": "False",
      "date_created": "2015-10-07T17:50:01Z",
      "date_updated": "2015-10-07T17:50:01Z",
      "url": "https://notify.twilio.com/v1/Credentials/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ],
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://notify.twilio.com/v1/Credentials?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://notify.twilio.com/v1/Credentials?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "credentials"
  }
}
```


# Create Credential

```java
CompletableFuture<ApiResponse<Credential1>> createCredentialAsync(
    final CredentialPushType type,
    final String friendlyName,
    final String certificate,
    final String privateKey,
    final Boolean sandbox,
    final String apiKey,
    final String secret)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`CredentialPushType`](../../doc/models/credential-push-type.md) | Form, Required | The Credential type. Can be: `gcm`, `fcm`, or `apn`. |
| `friendlyName` | `String` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |
| `certificate` | `String` | Form, Optional | [APN only] The URL-encoded representation of the certificate. Strip everything outside of the headers, e.g. `-----BEGIN CERTIFICATE-----MIIFnTCCBIWgAwIBAgIIAjy9H849+E8wDQYJKoZIhvcNAQEFBQAwgZYxCzAJBgNV.....A==-----END CERTIFICATE-----` |
| `privateKey` | `String` | Form, Optional | [APN only] The URL-encoded representation of the private key. Strip everything outside of the headers, e.g. `-----BEGIN RSA PRIVATE KEY-----MIIEpQIBAAKCAQEAuyf/lNrH9ck8DmNyo3fGgvCI1l9s+cmBY3WIz+cUDqmxiieR\n.-----END RSA PRIVATE KEY-----` |
| `sandbox` | `Boolean` | Form, Optional | [APN only] Whether to send the credential to sandbox APNs. Can be `true` to send to sandbox APNs or `false` to send to production. |
| `apiKey` | `String` | Form, Optional | [GCM only] The `Server key` of your project from Firebase console under Settings / Cloud messaging. |
| `secret` | `String` | Form, Optional | [FCM only] The `Server key` of your project from Firebase console under Settings / Cloud messaging. |

## Server

`Server.DEFAULT3`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Credential1`](../../doc/models/credential-1.md).

## Example Usage

```java
CredentialPushType type = CredentialPushType.APN;

notifyV1CredentialApi.createCredentialAsync(type, null, null, null, null, null, null).thenAccept(result -> {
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
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "Test slow create",
  "type": "apn",
  "sandbox": "False",
  "date_created": "2015-10-07T17:50:01Z",
  "date_updated": "2015-10-07T17:50:01Z",
  "url": "https://notify.twilio.com/v1/Credentials/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Fetch Credential

```java
CompletableFuture<ApiResponse<Credential1>> fetchCredentialAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the Credential resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT3`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Credential1`](../../doc/models/credential-1.md).

## Example Usage

```java
String sid = "Sid8";

notifyV1CredentialApi.fetchCredentialAsync(sid).thenAccept(result -> {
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
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "Test slow create",
  "type": "apn",
  "sandbox": "False",
  "date_created": "2015-10-07T17:50:01Z",
  "date_updated": "2015-10-07T17:50:01Z",
  "url": "https://notify.twilio.com/v1/Credentials/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Update Credential

```java
CompletableFuture<ApiResponse<Credential1>> updateCredentialAsync(
    final String sid,
    final String friendlyName,
    final String certificate,
    final String privateKey,
    final Boolean sandbox,
    final String apiKey,
    final String secret)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the Credential resource to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `friendlyName` | `String` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |
| `certificate` | `String` | Form, Optional | [APN only] The URL-encoded representation of the certificate. Strip everything outside of the headers, e.g. `-----BEGIN CERTIFICATE-----MIIFnTCCBIWgAwIBAgIIAjy9H849+E8wDQYJKoZIhvcNAQEFBQAwgZYxCzAJBgNV.....A==-----END CERTIFICATE-----` |
| `privateKey` | `String` | Form, Optional | [APN only] The URL-encoded representation of the private key. Strip everything outside of the headers, e.g. `-----BEGIN RSA PRIVATE KEY-----MIIEpQIBAAKCAQEAuyf/lNrH9ck8DmNyo3fGgvCI1l9s+cmBY3WIz+cUDqmxiieR\n.-----END RSA PRIVATE KEY-----` |
| `sandbox` | `Boolean` | Form, Optional | [APN only] Whether to send the credential to sandbox APNs. Can be `true` to send to sandbox APNs or `false` to send to production. |
| `apiKey` | `String` | Form, Optional | [GCM only] The `Server key` of your project from Firebase console under Settings / Cloud messaging. |
| `secret` | `String` | Form, Optional | [FCM only] The `Server key` of your project from Firebase console under Settings / Cloud messaging. |

## Server

`Server.DEFAULT3`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Credential1`](../../doc/models/credential-1.md).

## Example Usage

```java
String sid = "Sid8";
String friendlyName = "Test slow create";

notifyV1CredentialApi.updateCredentialAsync(sid, friendlyName, null, null, null, null, null).thenAccept(result -> {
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
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "Test slow create",
  "type": "apn",
  "sandbox": "False",
  "date_created": "2015-10-07T17:50:01Z",
  "date_updated": "2015-10-07T17:50:01Z",
  "url": "https://notify.twilio.com/v1/Credentials/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Delete Credential

```java
CompletableFuture<ApiResponse<Void>> deleteCredentialAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the Credential resource to delete.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT3`

## Response Type

`void`

## Example Usage

```java
String sid = "Sid8";

notifyV1CredentialApi.deleteCredentialAsync(sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

