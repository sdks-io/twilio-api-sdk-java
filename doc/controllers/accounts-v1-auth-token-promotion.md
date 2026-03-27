# Accounts V1 Auth Token Promotion

```java
AccountsV1AuthTokenPromotionApi accountsV1AuthTokenPromotionApi = client.getAccountsV1AuthTokenPromotionApi();
```

## Class Name

`AccountsV1AuthTokenPromotionApi`


# Update Auth Token Promotion

Promote the secondary Auth Token to primary. After promoting the new token, all requests to Twilio using your old primary Auth Token will result in an error.

```java
CompletableFuture<ApiResponse<AuthTokenPromotion>> updateAuthTokenPromotionAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AuthTokenPromotion`](../../doc/models/auth-token-promotion.md).

## Example Usage

```java
accountsV1AuthTokenPromotionApi.updateAuthTokenPromotionAsync().thenAccept(result -> {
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
  "auth_token": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "date_created": "2015-07-31T04:00:00Z",
  "date_updated": "2015-07-31T04:00:00Z",
  "url": "https://accounts.twilio.com/v1/AuthTokens/Promote"
}
```

