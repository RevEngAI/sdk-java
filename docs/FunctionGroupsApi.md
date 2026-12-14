# FunctionGroupsApi

All URIs are relative to *https://api.reveng.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**v3AddFunctionGroupFunctions**](FunctionGroupsApi.md#v3AddFunctionGroupFunctions) | **POST** /v3/function-groups/{function_group_id}/functions | Add functions to a function group. |
| [**v3CreateFunctionGroup**](FunctionGroupsApi.md#v3CreateFunctionGroup) | **POST** /v3/function-groups | Create a function group. |
| [**v3DeleteFunctionGroup**](FunctionGroupsApi.md#v3DeleteFunctionGroup) | **DELETE** /v3/function-groups/{function_group_id} | Delete a function group. |
| [**v3GetFunctionGroup**](FunctionGroupsApi.md#v3GetFunctionGroup) | **GET** /v3/function-groups/{function_group_id} | Get a function group. |
| [**v3ListFunctionGroups**](FunctionGroupsApi.md#v3ListFunctionGroups) | **GET** /v3/function-groups | List function groups. |
| [**v3RemoveFunctionGroupFunctions**](FunctionGroupsApi.md#v3RemoveFunctionGroupFunctions) | **DELETE** /v3/function-groups/{function_group_id}/functions | Remove functions from a function group. |


<a id="v3AddFunctionGroupFunctions"></a>
# **v3AddFunctionGroupFunctions**
> v3AddFunctionGroupFunctions(functionGroupId, functionGroupFunctionsInputBody)

Add functions to a function group.

Adds functions to one of the caller&#39;s function groups. Functions already in the group are ignored. If any function does not exist or the caller cannot read it, nothing is added.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    Long functionGroupId = 56L; // Long | 
    FunctionGroupFunctionsInputBody functionGroupFunctionsInputBody = new FunctionGroupFunctionsInputBody(); // FunctionGroupFunctionsInputBody | 
    try {
      apiInstance.v3AddFunctionGroupFunctions(functionGroupId, functionGroupFunctionsInputBody);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3AddFunctionGroupFunctions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **functionGroupId** | **Long**|  | |
| **functionGroupFunctionsInputBody** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md)|  | |

### Return type

null (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3CreateFunctionGroup"></a>
# **v3CreateFunctionGroup**
> FunctionGroupBody v3CreateFunctionGroup(createFunctionGroupInputBody)

Create a function group.

Creates an empty function group owned by the caller. Only the owner can read, change or delete it.  **Error codes:** - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    CreateFunctionGroupInputBody createFunctionGroupInputBody = new CreateFunctionGroupInputBody(); // CreateFunctionGroupInputBody | 
    try {
      FunctionGroupBody result = apiInstance.v3CreateFunctionGroup(createFunctionGroupInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3CreateFunctionGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createFunctionGroupInputBody** | [**CreateFunctionGroupInputBody**](CreateFunctionGroupInputBody.md)|  | |

### Return type

[**FunctionGroupBody**](FunctionGroupBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3DeleteFunctionGroup"></a>
# **v3DeleteFunctionGroup**
> v3DeleteFunctionGroup(functionGroupId)

Delete a function group.

Deletes one of the caller&#39;s function groups and its memberships. The functions themselves are not deleted.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    Long functionGroupId = 56L; // Long | 
    try {
      apiInstance.v3DeleteFunctionGroup(functionGroupId);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3DeleteFunctionGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **functionGroupId** | **Long**|  | |

### Return type

null (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3GetFunctionGroup"></a>
# **v3GetFunctionGroup**
> GetFunctionGroupOutputBody v3GetFunctionGroup(functionGroupId, page, pageSize)

Get a function group.

Gets one of the caller&#39;s function groups with a page of its members, each with when it was added.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    Long functionGroupId = 56L; // Long | 
    Long page = 1L; // Long | Page number of members (1-indexed).
    Long pageSize = 100L; // Long | Number of members per page.
    try {
      GetFunctionGroupOutputBody result = apiInstance.v3GetFunctionGroup(functionGroupId, page, pageSize);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3GetFunctionGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **functionGroupId** | **Long**|  | |
| **page** | **Long**| Page number of members (1-indexed). | [optional] [default to 1] |
| **pageSize** | **Long**| Number of members per page. | [optional] [default to 100] |

### Return type

[**GetFunctionGroupOutputBody**](GetFunctionGroupOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3ListFunctionGroups"></a>
# **v3ListFunctionGroups**
> ListFunctionGroupsOutputBody v3ListFunctionGroups(page, pageSize)

List function groups.

Lists the caller&#39;s function groups, paged.  **Error codes:** - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    Long page = 1L; // Long | Page number (1-indexed).
    Long pageSize = 20L; // Long | 
    try {
      ListFunctionGroupsOutputBody result = apiInstance.v3ListFunctionGroups(page, pageSize);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3ListFunctionGroups");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **page** | **Long**| Page number (1-indexed). | [optional] [default to 1] |
| **pageSize** | **Long**|  | [optional] [default to 20] |

### Return type

[**ListFunctionGroupsOutputBody**](ListFunctionGroupsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3RemoveFunctionGroupFunctions"></a>
# **v3RemoveFunctionGroupFunctions**
> v3RemoveFunctionGroupFunctions(functionGroupId, functionGroupFunctionsInputBody)

Remove functions from a function group.

Removes functions from one of the caller&#39;s function groups. Functions not in the group are ignored.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.FunctionGroupsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.reveng.ai");
    
    // Configure API key authorization: APIKey
    ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
    APIKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //APIKey.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    FunctionGroupsApi apiInstance = new FunctionGroupsApi(defaultClient);
    Long functionGroupId = 56L; // Long | 
    FunctionGroupFunctionsInputBody functionGroupFunctionsInputBody = new FunctionGroupFunctionsInputBody(); // FunctionGroupFunctionsInputBody | 
    try {
      apiInstance.v3RemoveFunctionGroupFunctions(functionGroupId, functionGroupFunctionsInputBody);
    } catch (ApiException e) {
      System.err.println("Exception when calling FunctionGroupsApi#v3RemoveFunctionGroupFunctions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **functionGroupId** | **Long**|  | |
| **functionGroupFunctionsInputBody** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md)|  | |

### Return type

null (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

