

# ChatRunEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**actor** | **EventActorBody** |  |  |
|**analysisId** | **Long** | Analysis the event is about. |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**data** | **ChatRunData** |  |  |
|**evidenceId** | **Long** | Evidence the event is about. |  [optional] |
|**seq** | **Long** | Position in the investigation&#39;s event stream. |  |
|**taskId** | **String** | Task the event is about. |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| CHAT_RUN | &quot;chat.run&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



