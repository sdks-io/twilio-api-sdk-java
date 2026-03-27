
# Workspace

*This model accepts additional fields of type Object.*

## Structure

`Workspace`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Workspace resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `DefaultActivityName` | `String` | Optional | The name of the default activity. | String getDefaultActivityName() | setDefaultActivityName(String defaultActivityName) |
| `DefaultActivitySid` | `String` | Optional | The SID of the Activity that will be used when new Workers are created in the Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` | String getDefaultActivitySid() | setDefaultActivitySid(String defaultActivitySid) |
| `EventCallbackUrl` | `String` | Optional | The URL we call when an event occurs. If provided, the Workspace will publish events to this URL, for example, to collect data for reporting. See [Workspace Events](https://www.twilio.com/docs/taskrouter/api/event) for more information. This parameter supports Twilio's [Webhooks (HTTP callbacks) Connection Overrides](https://www.twilio.com/docs/usage/webhooks/webhooks-connection-overrides). | String getEventCallbackUrl() | setEventCallbackUrl(String eventCallbackUrl) |
| `EventsFilter` | `String` | Optional | The list of Workspace events for which to call `event_callback_url`. For example, if `EventsFilter=task.created, task.canceled, worker.activity.update`, then TaskRouter will call event_callback_url only when a task is created, canceled, or a Worker activity is updated. | String getEventsFilter() | setEventsFilter(String eventsFilter) |
| `FriendlyName` | `String` | Optional | The string that you assigned to describe the Workspace resource. For example `Customer Support` or `2014 Election Campaign`. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `MultiTaskEnabled` | `Boolean` | Optional | Whether multi-tasking is enabled. The default is `true`, which enables multi-tasking. Multi-tasking allows Workers to handle multiple Tasks simultaneously. When enabled (`true`), each Worker can receive parallel reservations up to the per-channel maximums defined in the Workers section. In single-tasking each Worker would only receive a new reservation when the previous task is completed. Learn more at [Multitasking](https://www.twilio.com/docs/taskrouter/multitasking). | Boolean getMultiTaskEnabled() | setMultiTaskEnabled(Boolean multiTaskEnabled) |
| `Sid` | `String` | Optional | The unique string that we created to identify the Workspace resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `TimeoutActivityName` | `String` | Optional | The name of the timeout activity. | String getTimeoutActivityName() | setTimeoutActivityName(String timeoutActivityName) |
| `TimeoutActivitySid` | `String` | Optional | The SID of the Activity that will be assigned to a Worker when a Task reservation times out without a response.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` | String getTimeoutActivitySid() | setTimeoutActivitySid(String timeoutActivitySid) |
| `PrioritizeQueueOrder` | [`WorkspaceQueueOrder`](../../doc/models/workspace-queue-order.md) | Optional | The type of TaskQueue to prioritize when Workers are receiving Tasks from both types of TaskQueues. Can be: `LIFO` or `FIFO` and the default is `FIFO`. For more information, see [Queue Ordering](https://www.twilio.com/docs/taskrouter/queue-ordering-last-first-out-lifo). | WorkspaceQueueOrder getPrioritizeQueueOrder() | setPrioritizeQueueOrder(WorkspaceQueueOrder prioritizeQueueOrder) |
| `Url` | `String` | Optional | The absolute URL of the Workspace resource. | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid8",
  "date_created": "2016-03-13T12:52:32.123Z",
  "date_updated": "2016-03-13T12:52:32.123Z",
  "default_activity_name": "default_activity_name4",
  "default_activity_sid": "default_activity_sid4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

