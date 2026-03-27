
# Worker Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkerStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Realtime` | `Object` | Optional | An object that contains the real-time statistics for the Worker. | Object getRealtime() | setRealtime(Object realtime) |
| `Cumulative` | `Object` | Optional | An object that contains the cumulative statistics for the Worker. | Object getCumulative() | setCumulative(Object cumulative) |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Worker resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Worker.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Worker statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "realtime": {
    "key1": "val1",
    "key2": "val2"
  },
  "cumulative": {
    "key1": "val1",
    "key2": "val2"
  },
  "account_sid": "account_sid2",
  "workspace_sid": "workspace_sid6",
  "url": "url0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

