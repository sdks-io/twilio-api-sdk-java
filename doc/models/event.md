
# Event

*This model accepts additional fields of type Object.*

## Structure

`Event`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Event resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ActorSid` | `String` | Optional | The SID of the resource that triggered the event.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^[a-zA-Z]{2}[0-9a-fA-F]{32}$` | String getActorSid() | setActorSid(String actorSid) |
| `ActorType` | `String` | Optional | The type of resource that triggered the event. | String getActorType() | setActorType(String actorType) |
| `ActorUrl` | `String` | Optional | The absolute URL of the resource that triggered the event. | String getActorUrl() | setActorUrl(String actorUrl) |
| `Description` | `String` | Optional | A description of the event. | String getDescription() | setDescription(String description) |
| `EventData` | `Object` | Optional | Data about the event. For more information, see [Event types](https://www.twilio.com/docs/taskrouter/api/event#event-types). | Object getEventData() | setEventData(Object eventData) |
| `EventDate` | `LocalDateTime` | Optional | The time the event was sent, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. | LocalDateTime getEventDate() | setEventDate(LocalDateTime eventDate) |
| `EventDateMs` | `Long` | Optional | The time the event was sent in milliseconds. | Long getEventDateMs() | setEventDateMs(Long eventDateMs) |
| `EventType` | `String` | Optional | The identifier for the event. | String getEventType() | setEventType(String eventType) |
| `ResourceSid` | `String` | Optional | The SID of the object the event is most relevant to, such as a TaskSid, ReservationSid, or a  WorkerSid.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^[a-zA-Z]{2}[0-9a-fA-F]{32}$` | String getResourceSid() | setResourceSid(String resourceSid) |
| `ResourceType` | `String` | Optional | The type of object the event is most relevant to, such as a Task, Reservation, or a Worker). | String getResourceType() | setResourceType(String resourceType) |
| `ResourceUrl` | `String` | Optional | The URL of the resource the event is most relevant to. | String getResourceUrl() | setResourceUrl(String resourceUrl) |
| `Sid` | `String` | Optional | The unique string that we created to identify the Event resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `Source` | `String` | Optional | Where the Event originated. | String getSource() | setSource(String source) |
| `SourceIpAddress` | `String` | Optional | The IP from which the Event originated. | String getSourceIpAddress() | setSourceIpAddress(String sourceIpAddress) |
| `Url` | `String` | Optional | The absolute URL of the Event resource. | String getUrl() | setUrl(String url) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Event.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid8",
  "actor_sid": "actor_sid4",
  "actor_type": "actor_type8",
  "actor_url": "actor_url6",
  "description": "description8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

