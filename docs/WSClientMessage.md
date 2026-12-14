

# WSClientMessage

A frame a client sends on /v3/ws. `type` selects the variant.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**afterSeq** | **Long** | Send events with a seq greater than this. Pass the last seq the client has, or the investigation&#39;s head_seq to receive only new events. |  |
|**investigationId** | **Long** |  |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| SUBSCRIBE | &quot;subscribe&quot; |
| UNSUBSCRIBE | &quot;unsubscribe&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



