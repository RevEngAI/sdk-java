

# GetTokensResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**aiDecomp** | **String** | Tokenised AI-decompilation. Includes generated comments. Empty until a run has succeeded. |  |
|**analysisId** | **Long** | Analysis the function belongs to. Scopes every data_type_id below. |  |
|**placeholderToRenderedToken** | **Map&lt;String, RenderedToken&gt;** | Each placeholder token mapped to the value the server would render in its place, and the record it refers to. Null until a run has succeeded. |  |
|**placeholderToUserOverride** | **Map&lt;String, Token&gt;** | The overrides on this function, keyed by token, each carrying who chose it. Null until a run has succeeded. |  |
|**source** | [**SourceEnum**](#SourceEnum) | What produced the decompilation: model, the decompiler model alone; model_repaired_by_llm, the model&#39;s output repaired by an LLM; llm_fallback and llm_repaired, an LLM in the model&#39;s place. Absent until a run has succeeded. |  [optional] |
|**truncation** | **TraceTruncationResult** | Set when the function was longer than the decompiler can read, so the decompilation covers only its first part. Absent when the decompiler saw the whole function, until a run has succeeded, and for runs that predate the check. |  [optional] |



## Enum: SourceEnum

| Name | Value |
|---- | -----|
| MODEL | &quot;model&quot; |
| LLM_FALLBACK | &quot;llm_fallback&quot; |
| MODEL_REPAIRED_BY_LLM | &quot;model_repaired_by_llm&quot; |
| LLM_REPAIRED | &quot;llm_repaired&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



