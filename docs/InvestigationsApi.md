# InvestigationsApi

All URIs are relative to *https://api.reveng.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**v3AnalyseInvestigationEvidence**](InvestigationsApi.md#v3AnalyseInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/analyse | Analyse a file held as evidence of an investigation. |
| [**v3CreateInvestigation**](InvestigationsApi.md#v3CreateInvestigation) | **POST** /v3/investigations | Create an investigation. |
| [**v3CreateInvestigationConversation**](InvestigationsApi.md#v3CreateInvestigationConversation) | **POST** /v3/investigations/{investigation_id}/conversations | Get or start the conversation of an investigation. |
| [**v3DeleteInvestigation**](InvestigationsApi.md#v3DeleteInvestigation) | **DELETE** /v3/investigations/{investigation_id} | Delete an investigation. |
| [**v3DeleteInvestigationEvidence**](InvestigationsApi.md#v3DeleteInvestigationEvidence) | **DELETE** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Remove a piece of evidence from an investigation. |
| [**v3DownloadInvestigationEvidence**](InvestigationsApi.md#v3DownloadInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id}/download | Download a piece of evidence of an investigation. |
| [**v3DownloadInvestigationExport**](InvestigationsApi.md#v3DownloadInvestigationExport) | **GET** /v3/investigations/{investigation_id}/export/{task_id} | Download an investigation export. |
| [**v3ExtractInvestigationEvidence**](InvestigationsApi.md#v3ExtractInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract | Extract an archive held as evidence of an investigation. |
| [**v3GetInvestigation**](InvestigationsApi.md#v3GetInvestigation) | **GET** /v3/investigations/{investigation_id} | Get an investigation. |
| [**v3GetInvestigationEvidence**](InvestigationsApi.md#v3GetInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Get one piece of evidence of an investigation. |
| [**v3GetInvestigationExportOperation**](InvestigationsApi.md#v3GetInvestigationExportOperation) | **GET** /v3/operations/investigation-export/{task_id} | Get an investigation export operation. |
| [**v3GetInvestigationFinding**](InvestigationsApi.md#v3GetInvestigationFinding) | **GET** /v3/investigations/{investigation_id}/findings/{finding_id} | Get a finding of an investigation. |
| [**v3ListInvestigationAgentRuns**](InvestigationsApi.md#v3ListInvestigationAgentRuns) | **GET** /v3/investigations/agent-runs | List agent runs on investigations. |
| [**v3ListInvestigationConversations**](InvestigationsApi.md#v3ListInvestigationConversations) | **GET** /v3/investigations/{investigation_id}/conversations | List the conversations of an investigation. |
| [**v3ListInvestigationEvents**](InvestigationsApi.md#v3ListInvestigationEvents) | **GET** /v3/investigations/{investigation_id}/events | List an investigation&#39;s events. |
| [**v3ListInvestigationEvidence**](InvestigationsApi.md#v3ListInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence | List the evidence of an investigation. |
| [**v3ListInvestigationFindings**](InvestigationsApi.md#v3ListInvestigationFindings) | **GET** /v3/investigations/{investigation_id}/findings | List the findings of an investigation. |
| [**v3ListInvestigationSpend**](InvestigationsApi.md#v3ListInvestigationSpend) | **GET** /v3/investigations/{investigation_id}/spend | List what an investigation spent. |
| [**v3ListInvestigations**](InvestigationsApi.md#v3ListInvestigations) | **GET** /v3/investigations | List investigations. |
| [**v3PatchInvestigation**](InvestigationsApi.md#v3PatchInvestigation) | **PATCH** /v3/investigations/{investigation_id} | Update an investigation. |
| [**v3PatchInvestigationEvidence**](InvestigationsApi.md#v3PatchInvestigationEvidence) | **PATCH** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Rename a piece of evidence of an investigation. |
| [**v3QueueInvestigationExport**](InvestigationsApi.md#v3QueueInvestigationExport) | **POST** /v3/investigations/{investigation_id}:export | Start exporting an investigation. |
| [**v3SetInvestigationBudget**](InvestigationsApi.md#v3SetInvestigationBudget) | **PUT** /v3/investigations/{investigation_id}/budget | Set the budget of an investigation. |
| [**v3UploadInvestigationEvidence**](InvestigationsApi.md#v3UploadInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence | Upload a file as evidence of an investigation. |
| [**v3Websocket**](InvestigationsApi.md#v3Websocket) | **GET** /v3/ws | Open the WebSocket. |


<a id="v3AnalyseInvestigationEvidence"></a>
# **v3AnalyseInvestigationEvidence**
> EvidenceBody v3AnalyseInvestigationEvidence(investigationId, evidenceId, analyseEvidenceRequest)

Analyse a file held as evidence of an investigation.

Creates a new analysis of a file held as evidence and records it on the same evidence, which keeps its ID, name, file and added time. Findings that cite the evidence keep citing it, and it is listed as the analysis while the analysis is active, and as the file again once the analysis is deleted. An unpack is always run too, and anything it unpacks is added as evidence under this one. The current model is used. The analysis is TEAM-scoped for an investigation shared with a team and PRIVATE otherwise, unless &#x60;analysis_scope&#x60; says otherwise. Credits and tier rules apply as on POST /v3/analyses. Only the owner can analyse evidence, and only evidence that is not already read as an analysis.  **Error codes:** - &#x60;400&#x60; [&#x60;BAD_REQUEST&#x60;](/errors/BAD_REQUEST) — Bad Request - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;402&#x60; [&#x60;INSUFFICIENT_CREDITS&#x60;](/errors/INSUFFICIENT_CREDITS) — Insufficient Credits - &#x60;409&#x60; [&#x60;CONFLICT&#x60;](/errors/CONFLICT) — Conflict - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;413&#x60; [&#x60;REQUEST_ENTITY_TOO_LARGE&#x60;](/errors/REQUEST_ENTITY_TOO_LARGE) — Request Entity Too Large

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    AnalyseEvidenceRequest analyseEvidenceRequest = new AnalyseEvidenceRequest(); // AnalyseEvidenceRequest | 
    try {
      EvidenceBody result = apiInstance.v3AnalyseInvestigationEvidence(investigationId, evidenceId, analyseEvidenceRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3AnalyseInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |
| **analyseEvidenceRequest** | [**AnalyseEvidenceRequest**](AnalyseEvidenceRequest.md)|  | |

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad Request |  -  |
| **402** | Payment Required |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **409** | Conflict |  -  |
| **413** | Request Entity Too Large |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3CreateInvestigation"></a>
# **v3CreateInvestigation**
> InvestigationBody v3CreateInvestigation(createInvestigationInputBody)

Create an investigation.

Creates an investigation owned by the caller, initially open and empty.  **Error codes:** - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    CreateInvestigationInputBody createInvestigationInputBody = new CreateInvestigationInputBody(); // CreateInvestigationInputBody | 
    try {
      InvestigationBody result = apiInstance.v3CreateInvestigation(createInvestigationInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3CreateInvestigation");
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
| **createInvestigationInputBody** | [**CreateInvestigationInputBody**](CreateInvestigationInputBody.md)|  | |

### Return type

[**InvestigationBody**](InvestigationBody.md)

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

<a id="v3CreateInvestigationConversation"></a>
# **v3CreateInvestigationConversation**
> ConversationBody v3CreateInvestigationConversation(investigationId, createConversationInputBody)

Get or start the conversation of an investigation.

Returns the investigation&#39;s chat conversation, starting it on the first call. An investigation has one conversation. Anyone who can see the investigation can call this. Send messages in it with the /v2/conversations endpoints; only users who can edit the investigation can send messages in it or control its runs, and each run acts as the user who sent its message. Deleting the investigation deletes its conversation.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    CreateConversationInputBody createConversationInputBody = new CreateConversationInputBody(); // CreateConversationInputBody | 
    try {
      ConversationBody result = apiInstance.v3CreateInvestigationConversation(investigationId, createConversationInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3CreateInvestigationConversation");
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
| **investigationId** | **Long**|  | |
| **createConversationInputBody** | [**CreateConversationInputBody**](CreateConversationInputBody.md)|  | |

### Return type

[**ConversationBody**](ConversationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3DeleteInvestigation"></a>
# **v3DeleteInvestigation**
> v3DeleteInvestigation(investigationId)

Delete an investigation.

Deletes an investigation with its evidence, findings and conversations. The analyses it held are not deleted. Only the owner can delete an investigation.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    try {
      apiInstance.v3DeleteInvestigation(investigationId);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3DeleteInvestigation");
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
| **investigationId** | **Long**|  | |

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
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3DeleteInvestigationEvidence"></a>
# **v3DeleteInvestigationEvidence**
> v3DeleteInvestigationEvidence(investigationId, evidenceId)

Remove a piece of evidence from an investigation.

Takes an analysis or file out of the investigation, together with any evidence derived from it, such as the files extracted from an archive. Analyses are not deleted. Findings that cite removed evidence are kept and no longer refer to it. Only the owner can remove evidence.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    try {
      apiInstance.v3DeleteInvestigationEvidence(investigationId, evidenceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3DeleteInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |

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
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3DownloadInvestigationEvidence"></a>
# **v3DownloadInvestigationEvidence**
> v3DownloadInvestigationEvidence(investigationId, evidenceId)

Download a piece of evidence of an investigation.

Streams the evidence&#39;s content as a zip protected with the password &#x60;infected&#x60;, holding one entry named after the file or the analysis&#39;s binary. Evidence that holds a file, analysed or not, can be downloaded by anyone who can see the investigation. Any other analysis&#39;s binary can only be downloaded by those who may download it from /v3/binaries/{binary_id}/download-zipped: its owner or an admin.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    try {
      apiInstance.v3DownloadInvestigationEvidence(investigationId, evidenceId);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3DownloadInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |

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
| **200** | OK |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3DownloadInvestigationExport"></a>
# **v3DownloadInvestigationExport**
> v3DownloadInvestigationExport(investigationId, taskId)

Download an investigation export.

Downloads a finished export as &#x60;investigation-{investigation_id}.zip&#x60;, protected with the password &#x60;infected&#x60;. Returns 404 if the export isn&#39;t finished, isn&#39;t yours or is no longer available; start the export again if it is gone.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    String taskId = "taskId_example"; // String | Task ID returned by starting the export
    try {
      apiInstance.v3DownloadInvestigationExport(investigationId, taskId);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3DownloadInvestigationExport");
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
| **investigationId** | **Long**|  | |
| **taskId** | **String**| Task ID returned by starting the export | |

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
| **200** | OK |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3ExtractInvestigationEvidence"></a>
# **v3ExtractInvestigationEvidence**
> v3ExtractInvestigationEvidence(investigationId, evidenceId, extractEvidenceInputBody)

Extract an archive held as evidence of an investigation.

Starts extracting a .zip, .7z, .rar, .tar, .tgz, .tar.gz, .tar.xz or .tar.bz2 archive held as evidence and returns at once, setting the evidence&#39;s &#x60;extraction_status&#x60; to EXTRACTING. Each file inside, including those in nested archives, is added as file evidence under the archive; files it already has are not added again. An archive with over 500 files, or a file over the evidence size limit, adds nothing and ends TOO_LARGE. Give &#x60;password&#x60; for an archive that needs one; without it, the archive is tried with no password and then with the password &#x60;infected&#x60;. When it ends, &#x60;extraction_status&#x60; says how it went and you receive an INVESTIGATION.EVIDENCE_UPDATED notification. An archive can be extracted again whatever its status, except while it is being extracted. Only the owner can extract evidence, and only evidence with &#x60;can_extract&#x60; set.  **Error codes:** - &#x60;400&#x60; [&#x60;BAD_REQUEST&#x60;](/errors/BAD_REQUEST) — Bad Request - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;409&#x60; [&#x60;CONFLICT&#x60;](/errors/CONFLICT) — Conflict

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    ExtractEvidenceInputBody extractEvidenceInputBody = new ExtractEvidenceInputBody(); // ExtractEvidenceInputBody | 
    try {
      apiInstance.v3ExtractInvestigationEvidence(investigationId, evidenceId, extractEvidenceInputBody);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ExtractInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |
| **extractEvidenceInputBody** | [**ExtractEvidenceInputBody**](ExtractEvidenceInputBody.md)|  | [optional] |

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
| **202** | Accepted |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **409** | Conflict |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3GetInvestigation"></a>
# **v3GetInvestigation**
> GetInvestigationOutputBody v3GetInvestigation(investigationId)

Get an investigation.

Gets a single investigation, including the IDs of the analyses in it that the caller may see.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    try {
      GetInvestigationOutputBody result = apiInstance.v3GetInvestigation(investigationId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3GetInvestigation");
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
| **investigationId** | **Long**|  | |

### Return type

[**GetInvestigationOutputBody**](GetInvestigationOutputBody.md)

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

<a id="v3GetInvestigationEvidence"></a>
# **v3GetInvestigationEvidence**
> EvidenceBody v3GetInvestigationEvidence(investigationId, evidenceId)

Get one piece of evidence of an investigation.

Returns one analysis or file held as evidence by the investigation, as the evidence list shows it. Visible to anyone who can see the investigation. Evidence that holds only a deleted analysis is not found.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    try {
      EvidenceBody result = apiInstance.v3GetInvestigationEvidence(investigationId, evidenceId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3GetInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |

### Return type

[**EvidenceBody**](EvidenceBody.md)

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

<a id="v3GetInvestigationExportOperation"></a>
# **v3GetInvestigationExportOperation**
> OperationInvestigationExportMetadataInvestigationExportResult v3GetInvestigationExportOperation(taskId)

Get an investigation export operation.

Returns the state of an export you started. &#x60;done&#x60; is the only readiness signal: while false, poll again; once true, exactly one of &#x60;response&#x60; or &#x60;error&#x60; is set. Returns 404 for an export that isn&#39;t yours or is no longer available; start the export again in that case.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    String taskId = "taskId_example"; // String | Task ID returned by starting the export
    try {
      OperationInvestigationExportMetadataInvestigationExportResult result = apiInstance.v3GetInvestigationExportOperation(taskId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3GetInvestigationExportOperation");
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
| **taskId** | **String**| Task ID returned by starting the export | |

### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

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

<a id="v3GetInvestigationFinding"></a>
# **v3GetInvestigationFinding**
> GetFindingOutputBody v3GetInvestigationFinding(investigationId, findingId)

Get a finding of an investigation.

Gets a single finding, including the IDs of the evidence it cites and of the analyses it was derived from. Both include analyses the caller could not see on their own; opening such an analysis still requires access to it.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long findingId = 56L; // Long | 
    try {
      GetFindingOutputBody result = apiInstance.v3GetInvestigationFinding(investigationId, findingId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3GetInvestigationFinding");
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
| **investigationId** | **Long**|  | |
| **findingId** | **Long**|  | |

### Return type

[**GetFindingOutputBody**](GetFindingOutputBody.md)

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

<a id="v3ListInvestigationAgentRuns"></a>
# **v3ListInvestigationAgentRuns**
> ListAgentRunsOutputBody v3ListInvestigationAgentRuns(investigationId, ownerId, status, severity, search, limit, offset)

List agent runs on investigations.

Lists the runs of agents on the files of the investigations you can see, most recently updated first, each with a summary of its result once it is done. A run on a file held by several investigations is listed once for each. Only files you may see are included. Supports narrowing to one investigation, filtering by the investigations&#39; owner, status, severity and name, and pagination.  **Error codes:** - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 0L; // Long | Only return runs on the files of this investigation. 0 returns runs across every investigation you can see.
    List<Long> ownerId = Arrays.asList(); // List<Long> | Only return runs in investigations owned by one of these user IDs.
    List<String> status = Arrays.asList(); // List<String> | Only return runs in investigations in one of these statuses.
    List<String> severity = Arrays.asList(); // List<String> | Only return runs in investigations with one of these severities.
    String search = "search_example"; // String | Only return runs in investigations whose name contains this text, ignoring case.
    Long limit = 20L; // Long | 
    Long offset = 0L; // Long | 
    try {
      ListAgentRunsOutputBody result = apiInstance.v3ListInvestigationAgentRuns(investigationId, ownerId, status, severity, search, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationAgentRuns");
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
| **investigationId** | **Long**| Only return runs on the files of this investigation. 0 returns runs across every investigation you can see. | [optional] [default to 0] |
| **ownerId** | [**List&lt;Long&gt;**](Long.md)| Only return runs in investigations owned by one of these user IDs. | [optional] |
| **status** | [**List&lt;String&gt;**](String.md)| Only return runs in investigations in one of these statuses. | [optional] [enum: OPEN, IN_PROGRESS, ON_HOLD, CLOSED] |
| **severity** | [**List&lt;String&gt;**](String.md)| Only return runs in investigations with one of these severities. | [optional] [enum: CRITICAL, HIGH, MEDIUM, LOW] |
| **search** | **String**| Only return runs in investigations whose name contains this text, ignoring case. | [optional] |
| **limit** | **Long**|  | [optional] [default to 20] |
| **offset** | **Long**|  | [optional] [default to 0] |

### Return type

[**ListAgentRunsOutputBody**](ListAgentRunsOutputBody.md)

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

<a id="v3ListInvestigationConversations"></a>
# **v3ListInvestigationConversations**
> ListConversationsOutputBody v3ListInvestigationConversations(investigationId, limit, offset)

List the conversations of an investigation.

Lists the chat conversations held by the investigation, whoever started them, most recently active first. Visible to anyone who can see the investigation. Supports pagination.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long limit = 20L; // Long | 
    Long offset = 0L; // Long | 
    try {
      ListConversationsOutputBody result = apiInstance.v3ListInvestigationConversations(investigationId, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationConversations");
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
| **investigationId** | **Long**|  | |
| **limit** | **Long**|  | [optional] [default to 20] |
| **offset** | **Long**|  | [optional] [default to 0] |

### Return type

[**ListConversationsOutputBody**](ListConversationsOutputBody.md)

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

<a id="v3ListInvestigationEvents"></a>
# **v3ListInvestigationEvents**
> ListEventsOutputBody v3ListInvestigationEvents(investigationId, after, limit)

List an investigation&#39;s events.

Lists the events of an investigation with a seq greater than after, in ascending seq. Events about analyses you can&#39;t see are left out, so seq can have gaps. Follow next_after to page through the rest; it is absent on the last page.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long after = 0L; // Long | Return events with a seq greater than this. Pass the previous page's next_after; 0 starts at the first event.
    Long limit = 100L; // Long | Most events to return.
    try {
      ListEventsOutputBody result = apiInstance.v3ListInvestigationEvents(investigationId, after, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationEvents");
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
| **investigationId** | **Long**|  | |
| **after** | **Long**| Return events with a seq greater than this. Pass the previous page&#39;s next_after; 0 starts at the first event. | [optional] [default to 0] |
| **limit** | **Long**| Most events to return. | [optional] [default to 100] |

### Return type

[**ListEventsOutputBody**](ListEventsOutputBody.md)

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

<a id="v3ListInvestigationEvidence"></a>
# **v3ListInvestigationEvidence**
> ListEvidenceOutputBody v3ListInvestigationEvidence(investigationId)

List the evidence of an investigation.

Lists every analysis and file held as evidence by the investigation, in the order they were added. Visible to anyone who can see the investigation, including analyses they could not see on their own; opening such an analysis still requires access to it. Deleted analyses are left out. Not paginated.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    try {
      ListEvidenceOutputBody result = apiInstance.v3ListInvestigationEvidence(investigationId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationEvidence");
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
| **investigationId** | **Long**|  | |

### Return type

[**ListEvidenceOutputBody**](ListEvidenceOutputBody.md)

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

<a id="v3ListInvestigationFindings"></a>
# **v3ListInvestigationFindings**
> ListFindingsOutputBody v3ListInvestigationFindings(investigationId, findingType, severity, limit, offset)

List the findings of an investigation.

Lists what the investigation has found, most severe first and then most recent first. Visible to anyone who can see the investigation. Supports filtering by finding type and severity, and pagination.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    List<String> findingType = Arrays.asList(); // List<String> | Only return findings of one of these types.
    List<String> severity = Arrays.asList(); // List<String> | Only return findings with one of these severities.
    Long limit = 20L; // Long | 
    Long offset = 0L; // Long | 
    try {
      ListFindingsOutputBody result = apiInstance.v3ListInvestigationFindings(investigationId, findingType, severity, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationFindings");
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
| **investigationId** | **Long**|  | |
| **findingType** | [**List&lt;String&gt;**](String.md)| Only return findings of one of these types. | [optional] [enum: IOC, CAPABILITY, VULNERABILITY, CROSS_FILE_FLOW] |
| **severity** | [**List&lt;String&gt;**](String.md)| Only return findings with one of these severities. | [optional] [enum: CRITICAL, HIGH, MEDIUM, LOW] |
| **limit** | **Long**|  | [optional] [default to 20] |
| **offset** | **Long**|  | [optional] [default to 0] |

### Return type

[**ListFindingsOutputBody**](ListFindingsOutputBody.md)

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

<a id="v3ListInvestigationSpend"></a>
# **v3ListInvestigationSpend**
> ListSpendOutputBody v3ListInvestigationSpend(investigationId, limit, offset)

List what an investigation spent.

Lists the credits charged for the investigation&#39;s conversation turns and the agents run from it, newest first. Visible to anyone who can see the investigation. Supports pagination.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long limit = 20L; // Long | 
    Long offset = 0L; // Long | 
    try {
      ListSpendOutputBody result = apiInstance.v3ListInvestigationSpend(investigationId, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigationSpend");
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
| **investigationId** | **Long**|  | |
| **limit** | **Long**|  | [optional] [default to 20] |
| **offset** | **Long**|  | [optional] [default to 0] |

### Return type

[**ListSpendOutputBody**](ListSpendOutputBody.md)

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

<a id="v3ListInvestigations"></a>
# **v3ListInvestigations**
> ListInvestigationsOutputBody v3ListInvestigations(status, severity, caseType, ownerId, search, orderBy, order, limit, offset)

List investigations.

Lists the investigations the caller owns or that are shared with the caller&#39;s team, most recently updated first by default. Supports filtering by status, severity, case type and owner, a name search, and pagination.  **Error codes:** - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    List<String> status = Arrays.asList(); // List<String> | Only return investigations in one of these statuses.
    List<String> severity = Arrays.asList(); // List<String> | Only return investigations with one of these severities.
    List<String> caseType = Arrays.asList(); // List<String> | Only return investigations of one of these case types.
    List<Long> ownerId = Arrays.asList(); // List<Long> | Only return investigations owned by one of these user IDs.
    String search = "search_example"; // String | Only return investigations whose name contains this text, ignoring case.
    String orderBy = "updated"; // String | 
    String order = "ASC"; // String | 
    Long limit = 20L; // Long | 
    Long offset = 0L; // Long | 
    try {
      ListInvestigationsOutputBody result = apiInstance.v3ListInvestigations(status, severity, caseType, ownerId, search, orderBy, order, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3ListInvestigations");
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
| **status** | [**List&lt;String&gt;**](String.md)| Only return investigations in one of these statuses. | [optional] [enum: OPEN, IN_PROGRESS, ON_HOLD, CLOSED] |
| **severity** | [**List&lt;String&gt;**](String.md)| Only return investigations with one of these severities. | [optional] [enum: CRITICAL, HIGH, MEDIUM, LOW] |
| **caseType** | [**List&lt;String&gt;**](String.md)| Only return investigations of one of these case types. | [optional] [enum: REVERSE_ENGINEERING, MALWARE_ANALYSIS, VULNERABILITY_DISCOVERY] |
| **ownerId** | [**List&lt;Long&gt;**](Long.md)| Only return investigations owned by one of these user IDs. | [optional] |
| **search** | **String**| Only return investigations whose name contains this text, ignoring case. | [optional] |
| **orderBy** | **String**|  | [optional] [default to updated] [enum: updated, created, name] |
| **order** | **String**|  | [optional] [default to DESC] [enum: ASC, DESC] |
| **limit** | **Long**|  | [optional] [default to 20] |
| **offset** | **Long**|  | [optional] [default to 0] |

### Return type

[**ListInvestigationsOutputBody**](ListInvestigationsOutputBody.md)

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

<a id="v3PatchInvestigation"></a>
# **v3PatchInvestigation**
> InvestigationBody v3PatchInvestigation(investigationId, patchInvestigationInputBody)

Update an investigation.

Updates an investigation&#39;s name, case type, severity, status and/or scope. Omitted fields keep their existing values. Only the owner can update an investigation.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    PatchInvestigationInputBody patchInvestigationInputBody = new PatchInvestigationInputBody(); // PatchInvestigationInputBody | 
    try {
      InvestigationBody result = apiInstance.v3PatchInvestigation(investigationId, patchInvestigationInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3PatchInvestigation");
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
| **investigationId** | **Long**|  | |
| **patchInvestigationInputBody** | [**PatchInvestigationInputBody**](PatchInvestigationInputBody.md)|  | |

### Return type

[**InvestigationBody**](InvestigationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3PatchInvestigationEvidence"></a>
# **v3PatchInvestigationEvidence**
> EvidenceBody v3PatchInvestigationEvidence(investigationId, evidenceId, patchEvidenceInputBody)

Rename a piece of evidence of an investigation.

Renames evidence that holds a file, analysed or not, and returns it as the evidence list shows it. The name belongs to the evidence in this investigation: the file&#39;s analysis and the same file held elsewhere keep their names. Evidence that holds only an analysis can&#39;t be renamed. Only the owner can rename evidence.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;400&#x60; [&#x60;BAD_REQUEST&#x60;](/errors/BAD_REQUEST) — Bad Request - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    Long evidenceId = 56L; // Long | 
    PatchEvidenceInputBody patchEvidenceInputBody = new PatchEvidenceInputBody(); // PatchEvidenceInputBody | 
    try {
      EvidenceBody result = apiInstance.v3PatchInvestigationEvidence(investigationId, evidenceId, patchEvidenceInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3PatchInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **evidenceId** | **Long**|  | |
| **patchEvidenceInputBody** | [**PatchEvidenceInputBody**](PatchEvidenceInputBody.md)|  | |

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3QueueInvestigationExport"></a>
# **v3QueueInvestigationExport**
> OperationInvestigationExportMetadataInvestigationExportResult v3QueueInvestigationExport(investigationId)

Start exporting an investigation.

Starts preparing the investigation&#39;s export in the background and returns the operation to poll for it. The export is one zip protected with the password &#x60;infected&#x60;. It holds the evidence you can download, a PDF report for each analysis when your plan includes PDF reports, a transcript of each of the investigation&#39;s chats and a summary of them. Poll &#x60;GET /v3/{name}&#x60; with the returned operation&#39;s &#x60;name&#x60; until &#x60;done&#x60; is true, then download the zip from &#x60;GET /v3/investigations/{investigation_id}/export/{task_id}&#x60;. Starting again while your export of the investigation is still being prepared returns the same operation.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    try {
      OperationInvestigationExportMetadataInvestigationExportResult result = apiInstance.v3QueueInvestigationExport(investigationId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3QueueInvestigationExport");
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
| **investigationId** | **Long**|  | |

### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Accepted |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3SetInvestigationBudget"></a>
# **v3SetInvestigationBudget**
> BudgetBody v3SetInvestigationBudget(investigationId, setBudgetInputBody)

Set the budget of an investigation.

Sets the most credits the investigation may spend on its conversations and the agents run from it, or removes the limit with null. Once the budget is spent, no new message or agent run is started from the investigation; work already under way finishes, so spend can go a little past the budget. Only the owner can set the budget.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    SetBudgetInputBody setBudgetInputBody = new SetBudgetInputBody(); // SetBudgetInputBody | 
    try {
      BudgetBody result = apiInstance.v3SetInvestigationBudget(investigationId, setBudgetInputBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3SetInvestigationBudget");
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
| **investigationId** | **Long**|  | |
| **setBudgetInputBody** | [**SetBudgetInputBody**](SetBudgetInputBody.md)|  | |

### Return type

[**BudgetBody**](BudgetBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3UploadInvestigationEvidence"></a>
# **v3UploadInvestigationEvidence**
> EvidenceBody v3UploadInvestigationEvidence(investigationId, _file)

Upload a file as evidence of an investigation.

Adds one file of any type, up to 4 GiB, to the investigation as evidence named after the uploaded filename. The response gives the file&#39;s SHA-256 and media type. The same content can be added again, each time as new evidence. An archive with &#x60;can_extract&#x60; set starts extracting straight away, as with POST /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract, and is returned with &#x60;extraction_status&#x60; EXTRACTING, or FAILED if its extraction could not start. Only the owner can upload evidence.  **Error codes:** - &#x60;404&#x60; [&#x60;NOT_FOUND&#x60;](/errors/NOT_FOUND) — Not Found - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;400&#x60; [&#x60;BAD_REQUEST&#x60;](/errors/BAD_REQUEST) — Bad Request - &#x60;413&#x60; [&#x60;REQUEST_ENTITY_TOO_LARGE&#x60;](/errors/REQUEST_ENTITY_TOO_LARGE) — Request Entity Too Large - &#x60;422&#x60; [&#x60;VALIDATION_FAILED&#x60;](/errors/VALIDATION_FAILED) — Validation Failed

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    Long investigationId = 56L; // Long | 
    File _file = new File("/path/to/file"); // File | The file's raw bytes. Its filename becomes the evidence's name.
    try {
      EvidenceBody result = apiInstance.v3UploadInvestigationEvidence(investigationId, _file);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3UploadInvestigationEvidence");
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
| **investigationId** | **Long**|  | |
| **_file** | **File**| The file&#39;s raw bytes. Its filename becomes the evidence&#39;s name. | |

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **413** | Request Entity Too Large |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3Websocket"></a>
# **v3Websocket**
> v3Websocket(wsClientMessage)

Open the WebSocket.

Opens the caller&#39;s WebSocket. This operation only documents the frames: the endpoint is a WebSocket upgrade, so the request body is the set of frames a client sends and the 101 response the set of frames the server sends about investigation subscriptions.  On connect the server sends &#x60;{\&quot;type\&quot;:\&quot;auth_success\&quot;}&#x60;, then forwards the caller&#39;s notifications as they happen (&#x60;uuid&#x60;, &#x60;timestamp&#x60;, &#x60;event&#x60;, &#x60;data&#x60;). Neither is part of the documented unions.  &#x60;subscribe&#x60; sends every event of the investigation after &#x60;after_seq&#x60; in ascending seq, then &#x60;subscribed&#x60;, then each new event once as it happens. A connection holds at most 10 subscriptions. On reconnect, subscribe again with the last seq received.

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.InvestigationsApi;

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

    InvestigationsApi apiInstance = new InvestigationsApi(defaultClient);
    WSClientMessage wsClientMessage = new WSClientMessage(); // WSClientMessage | 
    try {
      apiInstance.v3Websocket(wsClientMessage);
    } catch (ApiException e) {
      System.err.println("Exception when calling InvestigationsApi#v3Websocket");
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
| **wsClientMessage** | [**WSClientMessage**](WSClientMessage.md)|  | [optional] |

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
| **101** | Switching Protocols |  -  |

