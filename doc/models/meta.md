
# Meta

*This model accepts additional fields of type Object.*

## Structure

`Meta`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FirstPageUrl` | `String` | Optional | - | String getFirstPageUrl() | setFirstPageUrl(String firstPageUrl) |
| `Key` | `String` | Optional | - | String getKey() | setKey(String key) |
| `NextPageUrl` | `String` | Optional | - | String getNextPageUrl() | setNextPageUrl(String nextPageUrl) |
| `Page` | `Integer` | Optional | - | Integer getPage() | setPage(Integer page) |
| `PageSize` | `Integer` | Optional | - | Integer getPageSize() | setPageSize(Integer pageSize) |
| `PreviousPageUrl` | `String` | Optional | - | String getPreviousPageUrl() | setPreviousPageUrl(String previousPageUrl) |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "first_page_url": "first_page_url6",
  "key": "key8",
  "next_page_url": "next_page_url0",
  "page": 178,
  "page_size": 118,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

