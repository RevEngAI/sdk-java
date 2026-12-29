

# WSServerMessage

A frame the server sends on /v3/ws about an investigation subscription. `type` selects the variant.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**event** | [**InvestigationEventItem**](InvestigationEventItem.md) |  |  |
|**investigationId** | **Long** | The investigation the failed frame was about. Absent when the frame could not be read. |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**data** | **ChatDelta** | Part of a chat reply as it is written. Never stored: a client that misses one waits for the reply&#39;s chat.message event. |  |
|**reason** | [**ReasonEnum**](#ReasonEnum) | access_revoked: the caller can no longer see the investigation. |  |
|**code** | [**CodeEnum**](#CodeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EVENT | &quot;event&quot; |
| SUBSCRIBED | &quot;subscribed&quot; |
| LIVE | &quot;live&quot; |
| UNSUBSCRIBED | &quot;unsubscribed&quot; |
| ERROR | &quot;error&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: ReasonEnum

| Name | Value |
|---- | -----|
| ACCESS_REVOKED | &quot;access_revoked&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: CodeEnum

| Name | Value |
|---- | -----|
| INVALID_MESSAGE | &quot;invalid_message&quot; |
| NOT_FOUND | &quot;not_found&quot; |
| TOO_MANY_SUBSCRIPTIONS | &quot;too_many_subscriptions&quot; |
| INTERNAL_ERROR | &quot;internal_error&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



