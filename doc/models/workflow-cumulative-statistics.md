
# Workflow Cumulative Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkflowCumulativeStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Workflow resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `AvgTaskAcceptanceTime` | `Integer` | Optional | The average time in seconds between Task creation and acceptance.<br><br>**Default**: `0` | Integer getAvgTaskAcceptanceTime() | setAvgTaskAcceptanceTime(Integer avgTaskAcceptanceTime) |
| `StartTime` | `LocalDateTime` | Optional | The beginning of the interval during which these statistics were calculated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getStartTime() | setStartTime(LocalDateTime startTime) |
| `EndTime` | `LocalDateTime` | Optional | The end of the interval during which these statistics were calculated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getEndTime() | setEndTime(LocalDateTime endTime) |
| `ReservationsCreated` | `Integer` | Optional | The total number of Reservations that were created for Workers.<br><br>**Default**: `0` | Integer getReservationsCreated() | setReservationsCreated(Integer reservationsCreated) |
| `ReservationsAccepted` | `Integer` | Optional | The total number of Reservations accepted by Workers.<br><br>**Default**: `0` | Integer getReservationsAccepted() | setReservationsAccepted(Integer reservationsAccepted) |
| `ReservationsRejected` | `Integer` | Optional | The total number of Reservations that were rejected.<br><br>**Default**: `0` | Integer getReservationsRejected() | setReservationsRejected(Integer reservationsRejected) |
| `ReservationsTimedOut` | `Integer` | Optional | The total number of Reservations that were timed out.<br><br>**Default**: `0` | Integer getReservationsTimedOut() | setReservationsTimedOut(Integer reservationsTimedOut) |
| `ReservationsCanceled` | `Integer` | Optional | The total number of Reservations that were canceled.<br><br>**Default**: `0` | Integer getReservationsCanceled() | setReservationsCanceled(Integer reservationsCanceled) |
| `ReservationsRescinded` | `Integer` | Optional | The total number of Reservations that were rescinded.<br><br>**Default**: `0` | Integer getReservationsRescinded() | setReservationsRescinded(Integer reservationsRescinded) |
| `SplitByWaitTime` | `Object` | Optional | A list of objects that describe the number of Tasks canceled and reservations accepted above and below the thresholds specified in seconds. | Object getSplitByWaitTime() | setSplitByWaitTime(Object splitByWaitTime) |
| `WaitDurationUntilAccepted` | `Object` | Optional | The wait duration statistics (`avg`, `min`, `max`, `total`) for Tasks that were accepted. | Object getWaitDurationUntilAccepted() | setWaitDurationUntilAccepted(Object waitDurationUntilAccepted) |
| `WaitDurationUntilCanceled` | `Object` | Optional | The wait duration statistics (`avg`, `min`, `max`, `total`) for Tasks that were canceled. | Object getWaitDurationUntilCanceled() | setWaitDurationUntilCanceled(Object waitDurationUntilCanceled) |
| `TasksCanceled` | `Integer` | Optional | The total number of Tasks that were canceled.<br><br>**Default**: `0` | Integer getTasksCanceled() | setTasksCanceled(Integer tasksCanceled) |
| `TasksCompleted` | `Integer` | Optional | The total number of Tasks that were completed.<br><br>**Default**: `0` | Integer getTasksCompleted() | setTasksCompleted(Integer tasksCompleted) |
| `TasksEntered` | `Integer` | Optional | The total number of Tasks that entered the Workflow.<br><br>**Default**: `0` | Integer getTasksEntered() | setTasksEntered(Integer tasksEntered) |
| `TasksDeleted` | `Integer` | Optional | The total number of Tasks that were deleted.<br><br>**Default**: `0` | Integer getTasksDeleted() | setTasksDeleted(Integer tasksDeleted) |
| `TasksMoved` | `Integer` | Optional | The total number of Tasks that were moved from one queue to another.<br><br>**Default**: `0` | Integer getTasksMoved() | setTasksMoved(Integer tasksMoved) |
| `TasksTimedOutInWorkflow` | `Integer` | Optional | The total number of Tasks that were timed out of their Workflows (and deleted).<br><br>**Default**: `0` | Integer getTasksTimedOutInWorkflow() | setTasksTimedOutInWorkflow(Integer tasksTimedOutInWorkflow) |
| `WorkflowSid` | `String` | Optional | Returns the list of Tasks that are being controlled by the Workflow with the specified Sid value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` | String getWorkflowSid() | setWorkflowSid(String workflowSid) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Workflow.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Workflow statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "avg_task_acceptance_time": 0,
  "reservations_created": 0,
  "reservations_accepted": 0,
  "reservations_rejected": 0,
  "reservations_timed_out": 0,
  "reservations_canceled": 0,
  "reservations_rescinded": 0,
  "tasks_canceled": 0,
  "tasks_completed": 0,
  "tasks_entered": 0,
  "tasks_deleted": 0,
  "tasks_moved": 0,
  "tasks_timed_out_in_workflow": 0,
  "account_sid": "account_sid0",
  "start_time": "2016-03-13T12:52:32.123Z",
  "end_time": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

