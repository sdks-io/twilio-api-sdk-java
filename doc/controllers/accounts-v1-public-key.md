# Accounts V1 Public Key

```java
AccountsV1PublicKeyApi accountsV1PublicKeyApi = client.getAccountsV1PublicKeyApi();
```

## Class Name

`AccountsV1PublicKeyApi`

## Methods

* [List Credential Public Key](../../doc/controllers/accounts-v1-public-key.md#list-credential-public-key)
* [Create Credential Public Key](../../doc/controllers/accounts-v1-public-key.md#create-credential-public-key)
* [Fetch Credential Public Key](../../doc/controllers/accounts-v1-public-key.md#fetch-credential-public-key)
* [Update Credential Public Key](../../doc/controllers/accounts-v1-public-key.md#update-credential-public-key)
* [Delete Credential Public Key](../../doc/controllers/accounts-v1-public-key.md#delete-credential-public-key)


# List Credential Public Key

Retrieves a collection of Public Key Credentials belonging to the account used to make the request

```java
CompletableFuture<ApiResponse<ListCredentialPublicKeyResponse>> listCredentialPublicKeyAsync(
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

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListCredentialPublicKeyResponse`](../../doc/models/list-credential-public-key-response.md).

## Example Usage

```java
accountsV1PublicKeyApi.listCredentialPublicKeyAsync(null, null, null).thenAccept(result -> {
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
  "credentials": [],
  "meta": {
    "first_page_url": "https://accounts.twilio.com/v1/Credentials/PublicKeys?PageSize=50&Page=0",
    "key": "credentials",
    "next_page_url": null,
    "page": 0,
    "page_size": 50,
    "previous_page_url": null,
    "url": "https://accounts.twilio.com/v1/Credentials/PublicKeys?PageSize=50&Page=0"
  }
}
```


# Create Credential Public Key

Create a new Public Key Credential

```java
CompletableFuture<ApiResponse<CredentialPublicKey>> createCredentialPublicKeyAsync(
    final String publicKey,
    final String friendlyName,
    final String accountSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `publicKey` | `String` | Form, Required | A URL encoded representation of the public key. For example, `-----BEGIN PUBLIC KEY-----MIIBIjANB.pa9xQIDAQAB-----END PUBLIC KEY-----` |
| `friendlyName` | `String` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |
| `accountSid` | `String` | Form, Optional | The SID of the Subaccount that this Credential should be associated with. Must be a valid Subaccount of the account issuing the request<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CredentialPublicKey`](../../doc/models/credential-public-key.md).

## Example Usage

```java
String publicKey = "public_key";
String friendlyName = "friendly_name";
String accountSid = "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

accountsV1PublicKeyApi.createCredentialPublicKeyAsync(publicKey, friendlyName, accountSid).thenAccept(result -> {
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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "date_created": "2015-07-31T04:00:00Z",
  "date_updated": "2015-07-31T04:00:00Z",
  "friendly_name": "friendly_name",
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://accounts.twilio.com/v1/Credentials/PublicKeys/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Fetch Credential Public Key

Fetch the public key specified by the provided Credential Sid

```java
CompletableFuture<ApiResponse<CredentialPublicKey>> fetchCredentialPublicKeyAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the PublicKey resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CredentialPublicKey`](../../doc/models/credential-public-key.md).

## Example Usage

```java
String sid = "Sid8";

accountsV1PublicKeyApi.fetchCredentialPublicKeyAsync(sid).thenAccept(result -> {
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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "date_created": "2015-07-31T04:00:00Z",
  "date_updated": "2015-07-31T04:00:00Z",
  "friendly_name": "friendly_name",
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://accounts.twilio.com/v1/Credentials/PublicKeys/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Update Credential Public Key

Modify the properties of a given Account

```java
CompletableFuture<ApiResponse<CredentialPublicKey>> updateCredentialPublicKeyAsync(
    final String sid,
    final String friendlyName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the PublicKey resource to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `friendlyName` | `String` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CredentialPublicKey`](../../doc/models/credential-public-key.md).

## Example Usage

```java
String sid = "Sid8";
String friendlyName = "friendly_name";

accountsV1PublicKeyApi.updateCredentialPublicKeyAsync(sid, friendlyName).thenAccept(result -> {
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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "date_created": "2015-07-31T04:00:00Z",
  "date_updated": "2015-07-31T04:00:00Z",
  "friendly_name": "friendly_name",
  "sid": "CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://accounts.twilio.com/v1/Credentials/PublicKeys/CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Delete Credential Public Key

Delete a Credential from your account

```java
CompletableFuture<ApiResponse<Void>> deleteCredentialPublicKeyAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The Twilio-provided string that uniquely identifies the PublicKey resource to delete.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |

## Response Type

`void`

## Example Usage

```java
String sid = "Sid8";

accountsV1PublicKeyApi.deleteCredentialPublicKeyAsync(sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

