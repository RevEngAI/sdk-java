

# ProgressPass


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**endedAt** | **OffsetDateTime** | When the pass reached a final state |  [optional] |
|**kind** | **String** | What the pass does. Known: repair, quick_repair, refine, fallback. New kinds may appear; show unknown ones generically. |  |
|**outcome** | **String** | For done passes. accepted: the pass rewrote the result and it was stored. declined: it left it unchanged. pending_save: it rewrote the result, which is not stored yet. New values may appear. |  [optional] |
|**reason** | **String** | Stable code saying why a pass was skipped, failed or stopped. Known: not_requested, no_call_sites, nothing_to_fix, not_needed, not_applicable, no_time_left, earlier_failed, stopped, error, not_saved, cancelled, fallback_unavailable. New codes may appear. |  [optional] |
|**startedAt** | **OffsetDateTime** | When the pass started running |  [optional] |
|**state** | **String** | pending, running, done, skipped, failed, stopped. New states may appear; show unknown ones generically. |  |
|**step** | **String** | Workflow step the pass belongs to |  |



