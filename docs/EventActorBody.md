

# EventActorBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**kind** | [**KindEnum**](#KindEnum) |  |  |
|**taskId** | **String** |  |  [optional] |
|**userId** | **Long** |  |  [optional] |
|**username** | **String** | The username of the user in user_id. Absent when there is no user, or the user no longer exists. |  [optional] |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| USER | &quot;user&quot; |
| AGENT | &quot;agent&quot; |
| SYSTEM | &quot;system&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



