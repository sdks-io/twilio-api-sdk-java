
# Workers Real Time Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkersRealTimeStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Worker resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ActivityStatistics` | `List<Object>` | Optional | The number of current Workers by Activity. | List<Object> getActivityStatistics() | setActivityStatistics(List<Object> activityStatistics) |
| `TotalWorkers` | `Integer` | Optional | The total number of Workers.<br><br>**Default**: `0` | Integer getTotalWorkers() | setTotalWorkers(Integer totalWorkers) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Workers.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Workers statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "total_workers": 0,
  "account_sid": "account_sid8",
  "activity_statistics": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "workspace_sid": "workspace_sid0",
  "url": "url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

