

# CreditTransactionBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**agentType** | **String** | The agent an agent-run charge paid for, such as TRIAGE or SECRETS. Null for other kinds, and once the analysed binary has been purged |  |
|**amount** | **Long** | Units charged or refunded (1000 units &#x3D; 1 credit). Null for a set |  |
|**analysisDeleted** | **Boolean** | True when the analysis the charge paid for has been deleted, whether or not it has been purged yet |  |
|**analysisId** | **Long** | Analysis the charge paid for. Null for user-level charges and sets |  |
|**analysisName** | **String** | Name of the analysed binary. Still returned for a deleted analysis until it is purged; null when there is no analysis or it has been purged |  |
|**balanceAfter** | **Long** | Units after a set. Null for charges and refunds |  |
|**balanceBefore** | **Long** | Units before a set. Null for charges, refunds and a set with no earlier balance |  |
|**balanceChange** | **Long** | balance_after minus balance_before. Null unless both are set |  |
|**direction** | [**DirectionEnum**](#DirectionEnum) | charge takes credits, refund gives a charge&#39;s credits back, set replaces the balance |  |
|**kind** | [**KindEnum**](#KindEnum) | What the entry was for. A refund has the kind of the charge it refunds |  |
|**occurredAt** | **OffsetDateTime** | When the entry happened |  |
|**refunded** | **Boolean** | True when the charge has been refunded |  |
|**refundedAt** | **OffsetDateTime** | When the charge was refunded. Null unless refunded |  |
|**transactionId** | **Long** | Ledger entry ID. A refund carries the ID of the charge it refunds |  |



## Enum: DirectionEnum

| Name | Value |
|---- | -----|
| CHARGE | &quot;charge&quot; |
| REFUND | &quot;refund&quot; |
| SET | &quot;set&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| BINARY_ANALYSIS | &quot;binary-analysis&quot; |
| AI_DECOMP | &quot;ai-decomp&quot; |
| AGENT_RUN | &quot;agent-run&quot; |
| CHAT | &quot;chat&quot; |
| OPENING_BALANCE | &quot;opening-balance&quot; |
| SIGNUP_GRANT | &quot;signup-grant&quot; |
| ADMIN_SET | &quot;admin-set&quot; |
| TIER_RESET | &quot;tier-reset&quot; |
| STRIPE_INVOICE | &quot;stripe-invoice&quot; |
| STRIPE_SUBSCRIPTION | &quot;stripe-subscription&quot; |
| STRIPE_CANCELLATION | &quot;stripe-cancellation&quot; |
| TRIAL_GRANT | &quot;trial-grant&quot; |
| TRIAL_END | &quot;trial-end&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



