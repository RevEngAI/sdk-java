

# CapabilityImplementation


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**capability** | **String** | Capability this summary describes |  |
|**code** | **String** | Lines of the listing that implement this capability. Absent when the run did not record a snippet. |  [optional] |
|**finishLine** | **Long** | Last line of the snippet in its listing, 1-based and inclusive. Absent when the run did not record a snippet. |  [optional] |
|**startingLine** | **Long** | First line of the snippet in its listing, 1-based. Absent when the run did not record a snippet. |  [optional] |
|**summary** | **String** | How the function implements this capability |  |
|**type** | [**TypeEnum**](#TypeEnum) | Listing the snippet was taken from. Absent when the run did not record a snippet. |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| DISASSEMBLY | &quot;disassembly&quot; |
| AI_DECOMP | &quot;ai-decomp&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



