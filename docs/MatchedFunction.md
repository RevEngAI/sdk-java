

# MatchedFunction


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**analysisId** | **Long** | Analysis the candidate&#39;s binary belongs to |  |
|**binaryId** | **Long** | Binary the candidate belongs to |  |
|**binaryName** | **String** | Binary name |  |
|**confidence** | **Double** | Softmax-normalised confidence over the candidate pool |  |
|**debug** | **Boolean** | Whether the candidate&#39;s name came from debug info |  |
|**functionAddressSpace** | **String** | The candidate&#39;s address space. Absent for its binary&#39;s primary address space. |  [optional] |
|**functionId** | **Long** | Candidate function ID |  |
|**functionName** | **String** | Candidate function name |  |
|**functionVaddr** | **Long** | Candidate&#39;s virtual address inside its binary |  |
|**mangledName** | **String** | Mangled name when available |  |
|**sha256Hash** | **String** | SHA-256 of the candidate&#39;s binary |  |
|**similarity** | **Double** | Cosine similarity scaled to a percentage |  |



