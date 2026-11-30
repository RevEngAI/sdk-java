

# RegistrationProfile


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**companySize** | [**CompanySizeEnum**](#CompanySizeEnum) | Company size |  [optional] |
|**country** | **String** | ISO 3166-1 alpha-2 country code |  |
|**currentTooling** | [**Set&lt;CurrentToolingEnum&gt;**](#Set&lt;CurrentToolingEnum&gt;) | Reverse engineering tools in use |  [optional] |
|**jobTitle** | **String** | Job title |  |
|**marketingConsent** | **Boolean** | Whether the user opted in to product updates and news |  |
|**organisation** | **String** | Organisation name, or Independent / not affiliated |  |
|**primaryUseCase** | [**PrimaryUseCaseEnum**](#PrimaryUseCaseEnum) | Primary use case |  |
|**referralSource** | [**ReferralSourceEnum**](#ReferralSourceEnum) | How the user heard about RevEng.AI |  |
|**sector** | [**SectorEnum**](#SectorEnum) | Sector |  [optional] |



## Enum: CompanySizeEnum

| Name | Value |
|---- | -----|
| _1_10 | &quot;1-10&quot; |
| _11_50 | &quot;11-50&quot; |
| _51_250 | &quot;51-250&quot; |
| _251_1000 | &quot;251-1000&quot; |
| _1000_ | &quot;1000+&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: Set&lt;CurrentToolingEnum&gt;

| Name | Value |
|---- | -----|
| IDA_PRO | &quot;ida_pro&quot; |
| GHIDRA | &quot;ghidra&quot; |
| BINARY_NINJA | &quot;binary_ninja&quot; |
| OTHER | &quot;other&quot; |
| NONE | &quot;none&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: PrimaryUseCaseEnum

| Name | Value |
|---- | -----|
| PERSONAL_LEARNING | &quot;personal_learning&quot; |
| ACADEMIC_RESEARCH | &quot;academic_research&quot; |
| MALWARE_ANALYSIS | &quot;malware_analysis&quot; |
| VULNERABILITY_RESEARCH | &quot;vulnerability_research&quot; |
| SUPPLY_CHAIN_SECURITY | &quot;supply_chain_security&quot; |
| ORGANISATION_EVALUATION | &quot;organisation_evaluation&quot; |
| OTHER | &quot;other&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: ReferralSourceEnum

| Name | Value |
|---- | -----|
| SEARCH_ENGINE | &quot;search_engine&quot; |
| LINKEDIN | &quot;linkedin&quot; |
| WORD_OF_MOUTH | &quot;word_of_mouth&quot; |
| EVENT | &quot;event&quot; |
| GITHUB | &quot;github&quot; |
| ONLINE_COMMUNITY | &quot;online_community&quot; |
| OTHER | &quot;other&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: SectorEnum

| Name | Value |
|---- | -----|
| DEFENCE | &quot;defence&quot; |
| GOVERNMENT | &quot;government&quot; |
| FINANCIAL_SERVICES | &quot;financial_services&quot; |
| TECHNOLOGY | &quot;technology&quot; |
| CRITICAL_INFRASTRUCTURE | &quot;critical_infrastructure&quot; |
| SECURITY_SERVICES | &quot;security_services&quot; |
| ACADEMIA | &quot;academia&quot; |
| OTHER | &quot;other&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



