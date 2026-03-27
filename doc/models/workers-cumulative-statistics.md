
# Workers Cumulative Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkersCumulativeStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Worker resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `StartTime` | `LocalDateTime` | Optional | The beginning of the interval during which these statistics were calculated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getStartTime() | setStartTime(LocalDateTime startTime) |
| `EndTime` | `LocalDateTime` | Optional | The end of the interval during which these statistics were calculated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getEndTime() | setEndTime(LocalDateTime endTime) |
| `ActivityDurations` | `List<Object>` | Optional | The minimum, average, maximum, and total time (in seconds) that Workers spent in each Activity. | List<Object> getActivityDurations() | setActivityDurations(List<Object> activityDurations) |
| `ReservationsCreated` | `Integer` | Optional | The total number of Reservations that were created.<br><br>**Default**: `0` | Integer getReservationsCreated() | setReservationsCreated(Integer reservationsCreated) |
| `ReservationsAccepted` | `Integer` | Optional | The total number of Reservations that were accepted.<br><br>**Default**: `0` | Integer getReservationsAccepted() | setReservationsAccepted(Integer reservationsAccepted) |
| `ReservationsRejected` | `Integer` | Optional | The total number of Reservations that were rejected.<br><br>**Default**: `0` | Integer getReservationsRejected() | setReservationsRejected(Integer reservationsRejected) |
| `ReservationsTimedOut` | `Integer` | Optional | The total number of Reservations that were timed out.<br><br>**Default**: `0` | Integer getReservationsTimedOut() | setReservationsTimedOut(Integer reservationsTimedOut) |
| `ReservationsCanceled` | `Integer` | Optional | The total number of Reservations that were canceled.<br><br>**Default**: `0` | Integer getReservationsCanceled() | setReservationsCanceled(Integer reservationsCanceled) |
| `ReservationsRescinded` | `Integer` | Optional | The total number of Reservations that were rescinded.<br><br>**Default**: `0` | Integer getReservationsRescinded() | setReservationsRescinded(Integer reservationsRescinded) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Workers.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Workers statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "reservations_created": 0,
  "reservations_accepted": 0,
  "reservations_rejected": 0,
  "reservations_timed_out": 0,
  "reservations_canceled": 0,
  "reservations_rescinded": 0,
  "account_sid": "account_sid2",
  "start_time": "2016-03-13T12:52:32.123Z",
  "end_time": "2016-03-13T12:52:32.123Z",
  "activity_durations": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

