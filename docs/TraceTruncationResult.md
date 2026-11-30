

# TraceTruncationResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**firstUnseenVaddr** | **Long** | Address of the first instruction the decompiler did not see. Null when unknown. |  |
|**kind** | [**KindEnum**](#KindEnum) | line: the function was longer than the decompiler can read and was cut. possibly: it may have been; the counts are unknown. encoder: it was longer than the decompiler&#39;s input limit and was cut; the counts are unknown. |  |
|**totalInstructions** | **Long** | Instructions in the whole function. Null when unknown. |  |
|**unseenInstructions** | **Long** | Instructions the decompiler did not see. Null when unknown. |  |
|**unseenRanges** | **List&lt;VaddrRange&gt;** | Address ranges the decompiler did not see. Null when unknown. |  |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| LINE | &quot;line&quot; |
| POSSIBLY | &quot;possibly&quot; |
| ENCODER | &quot;encoder&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



