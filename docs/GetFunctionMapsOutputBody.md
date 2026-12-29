

# GetFunctionMapsOutputBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addressSpaceMap** | **Map&lt;String, String&gt;** | Function ID (as a string key) to address space, for functions outside the primary space only. Omitted when every function is in the primary space. |  [optional] |
|**functionMap** | **Map&lt;String, Long&gt;** | Function ID (as a string key) to virtual address, for every function in the analysis&#39;s binary. |  |
|**inverseFunctionMap** | **Map&lt;String, Long&gt;** | Virtual address (as a string key) to function ID. Where functions in several address spaces share an address, it maps to the primary-space one, or is left out if none is. |  |
|**nameMap** | **Map&lt;String, String&gt;** | Virtual address (as a string key) to function name: the mangled name, or the function name for a function with no mangled name. |  |



