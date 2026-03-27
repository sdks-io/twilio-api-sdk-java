
# Workspace Real Time Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkspaceRealTimeStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Workspace resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ActivityStatistics` | `List<Object>` | Optional | The number of current Workers by Activity. | List<Object> getActivityStatistics() | setActivityStatistics(List<Object> activityStatistics) |
| `LongestTaskWaitingAge` | `Integer` | Optional | The age of the longest waiting Task.<br><br>**Default**: `0` | Integer getLongestTaskWaitingAge() | setLongestTaskWaitingAge(Integer longestTaskWaitingAge) |
| `LongestTaskWaitingSid` | `String` | Optional | The SID of the longest waiting Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` | String getLongestTaskWaitingSid() | setLongestTaskWaitingSid(String longestTaskWaitingSid) |
| `TasksByPriority` | `Object` | Optional | The number of Tasks by priority. For example: `{"0": "10", "99": "5"}` shows 10 Tasks at priority 0 and 5 at priority 99. | Object getTasksByPriority() | setTasksByPriority(Object tasksByPriority) |
| `TasksByStatus` | `Object` | Optional | The number of Tasks by their current status. For example: `{"pending": "1", "reserved": "3", "assigned": "2", "completed": "5"}`. | Object getTasksByStatus() | setTasksByStatus(Object tasksByStatus) |
| `TotalTasks` | `Integer` | Optional | The total number of Tasks.<br><br>**Default**: `0` | Integer getTotalTasks() | setTotalTasks(Integer totalTasks) |
| `TotalWorkers` | `Integer` | Optional | The total number of Workers in the Workspace.<br><br>**Default**: `0` | Integer getTotalWorkers() | setTotalWorkers(Integer totalWorkers) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Workspace statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "longest_task_waiting_age": 0,
  "total_tasks": 0,
  "total_workers": 0,
  "account_sid": "account_sid0",
  "activity_statistics": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "longest_task_waiting_sid": "longest_task_waiting_sid8",
  "tasks_by_priority": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

