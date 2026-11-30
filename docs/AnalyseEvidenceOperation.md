

# AnalyseEvidenceOperation


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**config** | **EvidenceSandboxConfig** | How to run the file in the sandbox. Only accepted on dynamic-execution. |  [optional] |
|**operation** | [**OperationEnum**](#OperationEnum) |  |  |



## Enum: OperationEnum

| Name | Value |
|---- | -----|
| STATIC_ANALYSIS | &quot;static-analysis&quot; |
| DYNAMIC_EXECUTION | &quot;dynamic-execution&quot; |
| THIRD_PARTY_SCRAPE | &quot;third-party-scrape&quot; |
| TRIAGE | &quot;triage&quot; |
| CAPABILITIES | &quot;capabilities&quot; |
| REPORT_ANALYSIS | &quot;report-analysis&quot; |
| REMEDIATION | &quot;remediation&quot; |
| PROTOCOLS | &quot;protocols&quot; |
| SECRETS | &quot;secrets&quot; |
| CRYPTOGRAPHY | &quot;cryptography&quot; |
| RENAME_UNNAMED_FUNCTIONS | &quot;rename-unnamed-functions&quot; |
| SECURITY_SCAN | &quot;security-scan&quot; |
| CRYPTO_SCAN | &quot;crypto-scan&quot; |
| NETWORKING_SCAN | &quot;networking-scan&quot; |
| FILESYSTEM_SCAN | &quot;filesystem-scan&quot; |
| EXECUTION_SCAN | &quot;execution-scan&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



