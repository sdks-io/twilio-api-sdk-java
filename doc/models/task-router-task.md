
# Task Router Task

*This model accepts additional fields of type Object.*

## Structure

`TaskRouterTask`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Task resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `Age` | `Integer` | Optional | The number of seconds since the Task was created.<br><br>**Default**: `0` | Integer getAge() | setAge(Integer age) |
| `AssignmentStatus` | [`TaskStatus`](../../doc/models/task-status.md) | Optional | The current status of the Task's assignment. Can be: `pending`, `reserved`, `assigned`, `canceled`, `wrapping`, or `completed`. | TaskStatus getAssignmentStatus() | setAssignmentStatus(TaskStatus assignmentStatus) |
| `Attributes` | `String` | Optional | The JSON string with custom attributes of the work. **Note** If this property has been assigned a value, it will only be displayed in FETCH action that returns a single resource. Otherwise, it will be null. | String getAttributes() | setAttributes(String attributes) |
| `Addons` | `String` | Optional | An object that contains the [Add-on](https://www.twilio.com/docs/add-ons) data for all installed Add-ons. | String getAddons() | setAddons(String addons) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `TaskQueueEnteredDate` | `LocalDateTime` | Optional | The date and time in GMT when the Task entered the TaskQueue, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getTaskQueueEnteredDate() | setTaskQueueEnteredDate(LocalDateTime taskQueueEnteredDate) |
| `Priority` | `Integer` | Optional | The current priority score of the Task as assigned to a Worker by the workflow. Tasks with higher priority values will be assigned before Tasks with lower values.<br><br>**Default**: `0` | Integer getPriority() | setPriority(Integer priority) |
| `Reason` | `String` | Optional | The reason the Task was canceled or completed, if applicable. | String getReason() | setReason(String reason) |
| `Sid` | `String` | Optional | The unique string that we created to identify the Task resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `TaskQueueSid` | `String` | Optional | The SID of the TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` | String getTaskQueueSid() | setTaskQueueSid(String taskQueueSid) |
| `TaskQueueFriendlyName` | `String` | Optional | The friendly name of the TaskQueue. | String getTaskQueueFriendlyName() | setTaskQueueFriendlyName(String taskQueueFriendlyName) |
| `TaskChannelSid` | `String` | Optional | The SID of the TaskChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^TC[0-9a-fA-F]{32}$` | String getTaskChannelSid() | setTaskChannelSid(String taskChannelSid) |
| `TaskChannelUniqueName` | `String` | Optional | The unique name of the TaskChannel. | String getTaskChannelUniqueName() | setTaskChannelUniqueName(String taskChannelUniqueName) |
| `Timeout` | `Integer` | Optional | The amount of time in seconds that the Task can live before being assigned.<br><br>**Default**: `0` | Integer getTimeout() | setTimeout(Integer timeout) |
| `WorkflowSid` | `String` | Optional | The SID of the Workflow that is controlling the Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` | String getWorkflowSid() | setWorkflowSid(String workflowSid) |
| `WorkflowFriendlyName` | `String` | Optional | The friendly name of the Workflow that is controlling the Task. | String getWorkflowFriendlyName() | setWorkflowFriendlyName(String workflowFriendlyName) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Task resource. | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `VirtualStartTime` | `LocalDateTime` | Optional | The date and time in GMT indicating the ordering for routing of the Task specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getVirtualStartTime() | setVirtualStartTime(LocalDateTime virtualStartTime) |
| `IgnoreCapacity` | `Boolean` | Optional | A boolean that indicates if the Task should respect a Worker's capacity and availability during assignment. This field can only be used when the `RoutingTarget` field is set to a Worker SID. By setting `IgnoreCapacity` to a value of `true`, `1`, or `yes`, the Task will be routed to the Worker without respecting their capacity and availability. Any other value will enforce the Worker's capacity and availability. The default value of `IgnoreCapacity` is `true` when the `RoutingTarget` is set to a Worker SID. | Boolean getIgnoreCapacity() | setIgnoreCapacity(Boolean ignoreCapacity) |
| `RoutingTarget` | `String` | Optional | A SID of a Worker, Queue, or Workflow to route a Task to | String getRoutingTarget() | setRoutingTarget(String routingTarget) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "age": 0,
  "priority": 0,
  "timeout": 0,
  "account_sid": "account_sid6",
  "assignment_status": "assigned",
  "attributes": "attributes4",
  "addons": "addons8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

