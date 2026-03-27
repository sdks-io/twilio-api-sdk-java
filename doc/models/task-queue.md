
# Task Queue

*This model accepts additional fields of type Object.*

## Structure

`TaskQueue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the TaskQueue resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `AssignmentActivitySid` | `String` | Optional | The SID of the Activity to assign Workers when a task is assigned for them.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` | String getAssignmentActivitySid() | setAssignmentActivitySid(String assignmentActivitySid) |
| `AssignmentActivityName` | `String` | Optional | The name of the Activity to assign Workers when a task is assigned for them. | String getAssignmentActivityName() | setAssignmentActivityName(String assignmentActivityName) |
| `DateCreated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `FriendlyName` | `String` | Optional | The string that you assigned to describe the resource. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `MaxReservedWorkers` | `Integer` | Optional | The maximum number of Workers to reserve for the assignment of a task in the queue. Can be an integer between 1 and 50, inclusive and defaults to 1.<br><br>**Default**: `0` | Integer getMaxReservedWorkers() | setMaxReservedWorkers(Integer maxReservedWorkers) |
| `ReservationActivitySid` | `String` | Optional | The SID of the Activity to assign Workers once a task is reserved for them.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` | String getReservationActivitySid() | setReservationActivitySid(String reservationActivitySid) |
| `ReservationActivityName` | `String` | Optional | The name of the Activity to assign Workers once a task is reserved for them. | String getReservationActivityName() | setReservationActivityName(String reservationActivityName) |
| `Sid` | `String` | Optional | The unique string that we created to identify the TaskQueue resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `TargetWorkers` | `String` | Optional | A string describing the Worker selection criteria for any Tasks that enter the TaskQueue. For example `'"language" == "spanish"'` If no TargetWorkers parameter is provided, Tasks will wait in the TaskQueue until they are either deleted or moved to another TaskQueue. Additional examples on how to describing Worker selection criteria below. Defaults to 1==1. | String getTargetWorkers() | setTargetWorkers(String targetWorkers) |
| `TaskOrder` | [`TaskQueueTaskOrder`](../../doc/models/task-queue-task-order.md) | Optional | How Tasks will be assigned to Workers. Set this parameter to `LIFO` to assign most recently created Task first or `FIFO` to assign the oldest Task. Default is FIFO. [Click here](https://www.twilio.com/docs/taskrouter/queue-ordering-last-first-out-lifo) to learn more. | TaskQueueTaskOrder getTaskOrder() | setTaskOrder(TaskQueueTaskOrder taskOrder) |
| `Url` | `String` | Optional | The absolute URL of the TaskQueue resource. | String getUrl() | setUrl(String url) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Links` | `Object` | Optional | The URLs of related resources. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "max_reserved_workers": 0,
  "account_sid": "account_sid0",
  "assignment_activity_sid": "assignment_activity_sid8",
  "assignment_activity_name": "assignment_activity_name2",
  "date_created": "2016-03-13T12:52:32.123Z",
  "date_updated": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

