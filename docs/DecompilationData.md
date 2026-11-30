

# DecompilationData


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**decompilation** | **String** | Source code with placeholders replaced |  [optional] |
|**source** | [**SourceEnum**](#SourceEnum) | What produced the decompilation: model, the decompiler model alone; model_repaired_by_llm, the model&#39;s output repaired by an LLM; llm_fallback and llm_repaired, an LLM in the model&#39;s place. Absent until a run has succeeded. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Task status |  |
|**truncation** | **TraceTruncationResult** | Set when the function was longer than the decompiler can read, so the decompilation covers only its first part. Absent when the decompiler saw the whole function, until a run has succeeded, and for runs that predate the check. |  [optional] |



## Enum: SourceEnum

| Name | Value |
|---- | -----|
| MODEL | &quot;model&quot; |
| LLM_FALLBACK | &quot;llm_fallback&quot; |
| MODEL_REPAIRED_BY_LLM | &quot;model_repaired_by_llm&quot; |
| LLM_REPAIRED | &quot;llm_repaired&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| UNINITIALISED | &quot;UNINITIALISED&quot; |
| PENDING | &quot;PENDING&quot; |
| RUNNING | &quot;RUNNING&quot; |
| COMPLETED | &quot;COMPLETED&quot; |
| FAILED | &quot;FAILED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



