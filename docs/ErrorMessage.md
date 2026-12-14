

# ErrorMessage


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**code** | [**CodeEnum**](#CodeEnum) |  |  |
|**investigationId** | **Long** | The investigation the failed frame was about. Absent when the frame could not be read. |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: CodeEnum

| Name | Value |
|---- | -----|
| INVALID_MESSAGE | &quot;invalid_message&quot; |
| NOT_FOUND | &quot;not_found&quot; |
| TOO_MANY_SUBSCRIPTIONS | &quot;too_many_subscriptions&quot; |
| INTERNAL_ERROR | &quot;internal_error&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| ERROR | &quot;error&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



