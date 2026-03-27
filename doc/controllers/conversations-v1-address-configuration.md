# Conversations V1 Address Configuration

```java
ConversationsV1AddressConfigurationApi conversationsV1AddressConfigurationApi = client.getConversationsV1AddressConfigurationApi();
```

## Class Name

`ConversationsV1AddressConfigurationApi`

## Methods

* [List Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#list-configuration-address)
* [Create Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#create-configuration-address)
* [Fetch Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#fetch-configuration-address)
* [Update Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#update-configuration-address)
* [Delete Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#delete-configuration-address)


# List Configuration Address

Retrieve a list of address configurations for an account

```java
CompletableFuture<ApiResponse<ListConfigurationAddressResponse>> listConfigurationAddressAsync(
    final String type,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Query, Optional | Filter the address configurations by its type. This value can be one of: `whatsapp`, `sms`. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListConfigurationAddressResponse`](../../doc/models/list-configuration-address-response.md).

## Example Usage

```java
String type = "sms";

conversationsV1AddressConfigurationApi.listConfigurationAddressAsync(type, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Configuration Address

Create a new address configuration

```java
CompletableFuture<ApiResponse<ConfigurationAddress>> createConfigurationAddressAsync(
    final ConfigurationAddressType type,
    final String address,
    final String friendlyName,
    final Boolean autoCreationEnabled,
    final ConfigurationAddressAutoCreationType autoCreationType,
    final String autoCreationConversationServiceSid,
    final String autoCreationWebhookUrl,
    final ConfigurationAddressMethod autoCreationWebhookMethod,
    final List<String> autoCreationWebhookFilters,
    final String autoCreationStudioFlowSid,
    final Integer autoCreationStudioRetryCount,
    final String addressCountry)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`ConfigurationAddressType`](../../doc/models/configuration-address-type.md) | Form, Required | Type of Address, value can be `whatsapp` or `sms`. |
| `address` | `String` | Form, Required | The unique address to be configured. The address can be a whatsapp address or phone number |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this configuration, limited to 256 characters. Optional. |
| `autoCreationEnabled` | `Boolean` | Form, Optional | Enable/Disable auto-creating conversations for messages to this address |
| `autoCreationType` | [`ConfigurationAddressAutoCreationType`](../../doc/models/configuration-address-auto-creation-type.md) | Form, Optional | - |
| `autoCreationConversationServiceSid` | `String` | Form, Optional | Conversation Service for the auto-created conversation. If not set, the conversation is created in the default service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `autoCreationWebhookUrl` | `String` | Form, Optional | For type `webhook`, the url for the webhook request. |
| `autoCreationWebhookMethod` | [`ConfigurationAddressMethod`](../../doc/models/configuration-address-method.md) | Form, Optional | - |
| `autoCreationWebhookFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. Values can be any of the following: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onConversationUpdated`, `onConversationStateUpdated`, `onConversationRemoved`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onDeliveryUpdated` |
| `autoCreationStudioFlowSid` | `String` | Form, Optional | For type `studio`, the studio flow SID where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `autoCreationStudioRetryCount` | `Integer` | Form, Optional | For type `studio`, number of times to retry the webhook request |
| `addressCountry` | `String` | Form, Optional | An ISO 3166-1 alpha-2n country code which the address belongs to. This is currently only applicable to short code addresses. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```java
ConfigurationAddressType type = ConfigurationAddressType.SMS;
String address = "+37256123457";
String friendlyName = "My Test Configuration";
Boolean autoCreationEnabled = true;
ConfigurationAddressAutoCreationType autoCreationType = ConfigurationAddressAutoCreationType.WEBHOOK;
String autoCreationConversationServiceSid = "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String autoCreationWebhookUrl = "https://example.com";
ConfigurationAddressMethod autoCreationWebhookMethod = ConfigurationAddressMethod.POST;
List<String> autoCreationWebhookFilters = Arrays.asList(
    "onParticipantAdded",
    "onMessageAdded"
);

String addressCountry = "CA";

conversationsV1AddressConfigurationApi.createConfigurationAddressAsync(type, address, friendlyName, autoCreationEnabled, autoCreationType, autoCreationConversationServiceSid, autoCreationWebhookUrl, autoCreationWebhookMethod, autoCreationWebhookFilters, null, null, addressCountry).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Configuration Address

Fetch an address configuration

```java
CompletableFuture<ApiResponse<ConfigurationAddress>> fetchConfigurationAddressAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```java
String sid = "Sid8";

conversationsV1AddressConfigurationApi.fetchConfigurationAddressAsync(sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Configuration Address

Update an existing address configuration

```java
CompletableFuture<ApiResponse<ConfigurationAddress>> updateConfigurationAddressAsync(
    final String sid,
    final String friendlyName,
    final Boolean autoCreationEnabled,
    final ConfigurationAddressAutoCreationType autoCreationType,
    final String autoCreationConversationServiceSid,
    final String autoCreationWebhookUrl,
    final ConfigurationAddressMethod autoCreationWebhookMethod,
    final List<String> autoCreationWebhookFilters,
    final String autoCreationStudioFlowSid,
    final Integer autoCreationStudioRetryCount)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this configuration, limited to 256 characters. Optional. |
| `autoCreationEnabled` | `Boolean` | Form, Optional | Enable/Disable auto-creating conversations for messages to this address |
| `autoCreationType` | [`ConfigurationAddressAutoCreationType`](../../doc/models/configuration-address-auto-creation-type.md) | Form, Optional | - |
| `autoCreationConversationServiceSid` | `String` | Form, Optional | Conversation Service for the auto-created conversation. If not set, the conversation is created in the default service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `autoCreationWebhookUrl` | `String` | Form, Optional | For type `webhook`, the url for the webhook request. |
| `autoCreationWebhookMethod` | [`ConfigurationAddressMethod`](../../doc/models/configuration-address-method.md) | Form, Optional | - |
| `autoCreationWebhookFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. Values can be any of the following: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onConversationUpdated`, `onConversationStateUpdated`, `onConversationRemoved`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onDeliveryUpdated` |
| `autoCreationStudioFlowSid` | `String` | Form, Optional | For type `studio`, the studio flow SID where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `autoCreationStudioRetryCount` | `Integer` | Form, Optional | For type `studio`, number of times to retry the webhook request |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```java
String sid = "Sid8";
String friendlyName = "My Test Configuration Updated";
Boolean autoCreationEnabled = false;
ConfigurationAddressAutoCreationType autoCreationType = ConfigurationAddressAutoCreationType.STUDIO;
String autoCreationStudioFlowSid = "FWaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
Integer autoCreationStudioRetryCount = 3;

conversationsV1AddressConfigurationApi.updateConfigurationAddressAsync(sid, friendlyName, autoCreationEnabled, autoCreationType, null, null, null, null, autoCreationStudioFlowSid, autoCreationStudioRetryCount).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Configuration Address

Remove an existing address configuration

```java
CompletableFuture<ApiResponse<Void>> deleteConfigurationAddressAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String sid = "Sid8";

conversationsV1AddressConfigurationApi.deleteConfigurationAddressAsync(sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

