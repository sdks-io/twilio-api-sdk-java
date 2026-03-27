# Accounts V1 Messaging Geopermissions

```java
AccountsV1MessagingGeopermissionsApi accountsV1MessagingGeopermissionsApi = client.getAccountsV1MessagingGeopermissionsApi();
```

## Class Name

`AccountsV1MessagingGeopermissionsApi`

## Methods

* [Update Messaging Geopermissions](../../doc/controllers/accounts-v1-messaging-geopermissions.md#update-messaging-geopermissions)
* [Fetch Messaging Geopermissions](../../doc/controllers/accounts-v1-messaging-geopermissions.md#fetch-messaging-geopermissions)


# Update Messaging Geopermissions

Manage Geo Permissions for each country.

```java
CompletableFuture<ApiResponse<MsgGeopermissions>> updateMessagingGeopermissionsAsync(
    final List<Object> permissions)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `permissions` | `List<Object>` | Form, Required | A list of objects where each object represents the Geo Permission to be updated. Each object contains the following fields: `country_code`, unique code for each country of Geo Permission; `type`, permission type of the Geo Permission i.e. country; `enabled`, configure true for enabling the Geo Permission, false for disabling the Geo Permission. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MsgGeopermissions`](../../doc/models/msg-geopermissions.md).

## Example Usage

```java
List<Object> permissions = Arrays.asList(
    ApiHelper.deserialize("\"{\\\"country_code\\\": \\\"IN\\\",\\\"type\\\": \\\"country\\\", \\\"enabled\\\": false}\""),
    ApiHelper.deserialize("\"{\\\"country_code\\\": \\\"PK\\\",\\\"type\\\": \\\"country\\\", \\\"enabled\\\": true}\"")
);

accountsV1MessagingGeopermissionsApi.updateMessagingGeopermissionsAsync(permissions).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Messaging Geopermissions

Manage Geo Permissions for each country.

```java
CompletableFuture<ApiResponse<MsgGeopermissions>> fetchMessagingGeopermissionsAsync(
    final String countryCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `String` | Query, Optional | The country code to filter the geo permissions. If provided, only the geo permission for the specified country will be returned. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MsgGeopermissions`](../../doc/models/msg-geopermissions.md).

## Example Usage

```java
String countryCode = "IN,PK,US";

accountsV1MessagingGeopermissionsApi.fetchMessagingGeopermissionsAsync(countryCode).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

