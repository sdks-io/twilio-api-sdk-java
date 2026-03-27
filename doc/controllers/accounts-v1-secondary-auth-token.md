# Accounts V1 Secondary Auth Token

```java
AccountsV1SecondaryAuthTokenApi accountsV1SecondaryAuthTokenApi = client.getAccountsV1SecondaryAuthTokenApi();
```

## Class Name

`AccountsV1SecondaryAuthTokenApi`

## Methods

* [Create Secondary Auth Token](../../doc/controllers/accounts-v1-secondary-auth-token.md#create-secondary-auth-token)
* [Delete Secondary Auth Token](../../doc/controllers/accounts-v1-secondary-auth-token.md#delete-secondary-auth-token)


# Create Secondary Auth Token

Create a new secondary Auth Token

```java
CompletableFuture<ApiResponse<SecondaryAuthToken>> createSecondaryAuthTokenAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SecondaryAuthToken`](../../doc/models/secondary-auth-token.md).

## Example Usage

```java
accountsV1SecondaryAuthTokenApi.createSecondaryAuthTokenAsync().thenAccept(result -> {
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
  "secondary_auth_token": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "url": "https://accounts.twilio.com/v1/AuthTokens/Secondary"
}
```


# Delete Secondary Auth Token

Delete the secondary Auth Token from your account

```java
CompletableFuture<ApiResponse<Void>> deleteSecondaryAuthTokenAsync()
```

## Response Type

`void`

## Example Usage

```java
accountsV1SecondaryAuthTokenApi.deleteSecondaryAuthTokenAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

