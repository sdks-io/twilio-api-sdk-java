
# Worker Channel

*This model accepts additional fields of type Object.*

## Structure

`WorkerChannel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Worker resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `AssignedTasks` | `Integer` | Optional | The total number of Tasks assigned to Worker for the TaskChannel type.<br><br>**Default**: `0` | Integer getAssignedTasks() | setAssignedTasks(Integer assignedTasks) |
| `Available` | `Boolean` | Optional | Whether the Worker should receive Tasks of the TaskChannel type. | Boolean getAvailable() | setAvailable(Boolean available) |
| `AvailableCapacityPercentage` | `Integer` | Optional | The current percentage of capacity the TaskChannel has available. Can be a number between `0` and `100`. A value of `0` indicates that TaskChannel has no capacity available and a value of `100` means the  Worker is available to receive any Tasks of this TaskChannel type.<br><br>**Default**: `0` | Integer getAvailableCapacityPercentage() | setAvailableCapacityPercentage(Integer availableCapacityPercentage) |
| `ConfiguredCapacity` | `Integer` | Optional | The current configured capacity for the WorkerChannel. TaskRouter will not create any reservations after the assigned Tasks for the Worker reaches the value.<br><br>**Default**: `0` | Integer getConfiguredCapacity() | setConfiguredCapacity(Integer configuredCapacity) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Sid` | `String` | Optional | The unique string that we created to identify the WorkerChannel resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WC[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `TaskChannelSid` | `String` | Optional | The SID of the TaskChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^TC[0-9a-fA-F]{32}$` | String getTaskChannelSid() | setTaskChannelSid(String taskChannelSid) |
| `TaskChannelUniqueName` | `String` | Optional | The unique name of the TaskChannel, such as `voice` or `sms`. | String getTaskChannelUniqueName() | setTaskChannelUniqueName(String taskChannelUniqueName) |
| `WorkerSid` | `String` | Optional | The SID of the Worker that contains the WorkerChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` | String getWorkerSid() | setWorkerSid(String workerSid) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the WorkerChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the WorkerChannel resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "assigned_tasks": 0,
  "available_capacity_percentage": 0,
  "configured_capacity": 0,
  "account_sid": "account_sid6",
  "available": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

