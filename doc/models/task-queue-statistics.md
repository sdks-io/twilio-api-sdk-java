
# Task Queue Statistics

*This model accepts additional fields of type Object.*

## Structure

`TaskQueueStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the TaskQueue resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `Cumulative` | `Object` | Optional | An object that contains the cumulative statistics for the TaskQueue. | Object getCumulative() | setCumulative(Object cumulative) |
| `Realtime` | `Object` | Optional | An object that contains the real-time statistics for the TaskQueue. | Object getRealtime() | setRealtime(Object realtime) |
| `TaskQueueSid` | `String` | Optional | The SID of the TaskQueue from which these statistics were calculated.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` | String getTaskQueueSid() | setTaskQueueSid(String taskQueueSid) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the TaskQueue statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid4",
  "cumulative": {
    "key1": "val1",
    "key2": "val2"
  },
  "realtime": {
    "key1": "val1",
    "key2": "val2"
  },
  "task_queue_sid": "task_queue_sid2",
  "workspace_sid": "workspace_sid6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

