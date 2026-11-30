

# TriageFunction


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**address** | **Long** | Virtual address of the function |  |
|**addressSpace** | **String** | The function&#39;s address space. Absent for the binary&#39;s primary address space. |  [optional] |
|**capabilities** | **List&lt;String&gt;** | Capability categories the function exhibits |  |
|**capabilityImplementations** | **List&lt;CapabilityImplementation&gt;** | How the function implements each assigned capability. Absent when the run did not record any. |  [optional] |
|**id** | **Long** | ID of the function |  |
|**score** | **Double** | Maliciousness score for the function, 0 to 1 |  |
|**summary** | **String** | What the function does |  |



