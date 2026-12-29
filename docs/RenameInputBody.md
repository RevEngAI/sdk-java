

# RenameInputBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**newMangledName** | **String** | New mangled function name |  [optional] |
|**newName** | **String** | New function name |  |
|**sourceFunctionId** | **Long** | ID of the function this name was transferred from. The caller must be able to read it. |  [optional] |
|**sourceType** | [**SourceTypeEnum**](#SourceTypeEnum) | Source that triggered the rename |  [optional] |



## Enum: SourceTypeEnum

| Name | Value |
|---- | -----|
| SYSTEM | &quot;SYSTEM&quot; |
| USER | &quot;USER&quot; |
| EXTERNAL | &quot;EXTERNAL&quot; |
| AUTO_UNSTRIP | &quot;AUTO_UNSTRIP&quot; |
| AI_UNSTRIP | &quot;AI_UNSTRIP&quot; |
| AI_AGENT | &quot;AI_AGENT&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



