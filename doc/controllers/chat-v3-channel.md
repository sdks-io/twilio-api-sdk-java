# Chat V3 Channel

```java
ChatV3ChannelApi chatV3ChannelApi = client.getChatV3ChannelApi();
```

## Class Name

`ChatV3ChannelApi`


# Update Channel

Update a specific Channel.

```java
CompletableFuture<ApiResponse<Channel>> updateChannelAsync(
    final String serviceSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final ChannelChannelType type,
    final String messagingServiceSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceSid` | `String` | Template, Required | The unique SID identifier of the Service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this Channel. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `type` | [`ChannelChannelType`](../../doc/models/channel-channel-type.md) | Form, Optional | The visibility of the channel. Can be: `public` or `private`. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this channel belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT1`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Channel`](../../doc/models/channel.md).

## Example Usage

```java
String serviceSid = "ServiceSid8";
String sid = "Sid8";
ChannelChannelType type = ChannelChannelType.ENUM_PRIVATE;
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

chatV3ChannelApi.updateChannelAsync(serviceSid, sid, null, type, messagingServiceSid).thenAccept(result -> {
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
  "sid": "CHaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "service_sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "messaging_service_sid": "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "friendly_name",
  "unique_name": "unique_name",
  "attributes": "{ \"foo\": \"bar\" }",
  "type": "public",
  "date_created": "2015-12-16T22:18:37Z",
  "date_updated": "2015-12-16T22:18:38Z",
  "created_by": "username",
  "members_count": 0,
  "messages_count": 0,
  "url": "https://chat.twilio.com/v3/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels/CHaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

