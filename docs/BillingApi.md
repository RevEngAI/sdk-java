# BillingApi

All URIs are relative to *https://api.reveng.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**v3GetCreditEstimates**](BillingApi.md#v3GetCreditEstimates) | **GET** /v3/credit-estimates | Get credit estimates. |
| [**v3ListUserCreditTransactions**](BillingApi.md#v3ListUserCreditTransactions) | **GET** /v3/users/{user_id}/credit-transactions | List a user&#39;s credit transactions |


<a id="v3GetCreditEstimates"></a>
# **v3GetCreditEstimates**
> GetCreditEstimatesOutputBody v3GetCreditEstimates()

Get credit estimates.

Returns the table for estimating, before a binary is analysed, the credits creating an analysis of it will use. Find the size bucket the binary&#39;s size in bytes falls in; each requested operation, plus &#x60;binary-analysis&#x60;, is estimated to cost &#x60;base_credits + credits_per_function × functions&#x60;. The estimate is calibrated to come in at or above most real runs, but it is not a quote: what is charged depends on the binary.

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.BillingApi;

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

    BillingApi apiInstance = new BillingApi(defaultClient);
    try {
      GetCreditEstimatesOutputBody result = apiInstance.v3GetCreditEstimates();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BillingApi#v3GetCreditEstimates");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**GetCreditEstimatesOutputBody**](GetCreditEstimatesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **500** | Internal Server Error |  -  |

<a id="v3ListUserCreditTransactions"></a>
# **v3ListUserCreditTransactions**
> ListUserCreditTransactionsOutputBody v3ListUserCreditTransactions(userId, pageSize, nextPageToken, analysisId, withoutAnalysis, direction, kind, refundStatus, from, to)

List a user&#39;s credit transactions

Returns every movement of the user&#39;s credits, newest first: charges, refunds of charges, and balance sets such as sign-up grants, subscription payments, monthly resets and admin adjustments. Amounts and balances are in units; 1000 units are 1 credit. Only the user themself, or a superadmin, may call it.  **Error codes:** - &#x60;403&#x60; [&#x60;ACCESS_DENIED&#x60;](/errors/ACCESS_DENIED) — Access Denied - &#x60;400&#x60; [&#x60;BAD_REQUEST&#x60;](/errors/BAD_REQUEST) — Bad Request

### Example
```java
// Import classes:
import ai.reveng.invoker.ApiClient;
import ai.reveng.invoker.ApiException;
import ai.reveng.invoker.Configuration;
import ai.reveng.invoker.auth.*;
import ai.reveng.invoker.models.*;
import ai.reveng.api.BillingApi;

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

    BillingApi apiInstance = new BillingApi(defaultClient);
    Long userId = 56L; // Long | User whose credit history to list
    Long pageSize = 100L; // Long | Maximum number of entries in the page
    String nextPageToken = "nextPageToken_example"; // String | Opaque cursor from a previous response's next_page_token. Send the same filters with it
    Long analysisId = 56L; // Long | Only entries for this analysis. Cannot be combined with without_analysis
    Boolean withoutAnalysis = true; // Boolean | Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id
    List<String> direction = Arrays.asList(); // List<String> | Only entries in one of these directions. Leave empty for all
    List<String> kind = Arrays.asList(); // List<String> | Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all
    String refundStatus = "any"; // String | refunded keeps only refunded charges and their refunds; not_refunded drops them
    OffsetDateTime from = OffsetDateTime.now(); // OffsetDateTime | Only entries at or after this time, in RFC 3339
    OffsetDateTime to = OffsetDateTime.now(); // OffsetDateTime | Only entries before this time, in RFC 3339. Must be after from
    try {
      ListUserCreditTransactionsOutputBody result = apiInstance.v3ListUserCreditTransactions(userId, pageSize, nextPageToken, analysisId, withoutAnalysis, direction, kind, refundStatus, from, to);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BillingApi#v3ListUserCreditTransactions");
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
| **userId** | **Long**| User whose credit history to list | |
| **pageSize** | **Long**| Maximum number of entries in the page | [optional] [default to 100] |
| **nextPageToken** | **String**| Opaque cursor from a previous response&#39;s next_page_token. Send the same filters with it | [optional] |
| **analysisId** | **Long**| Only entries for this analysis. Cannot be combined with without_analysis | [optional] |
| **withoutAnalysis** | **Boolean**| Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id | [optional] |
| **direction** | [**List&lt;String&gt;**](String.md)| Only entries in one of these directions. Leave empty for all | [optional] [enum: charge, refund, set] |
| **kind** | [**List&lt;String&gt;**](String.md)| Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all | [optional] [enum: binary-analysis, ai-decomp, agent-run, chat, opening-balance, signup-grant, admin-set, tier-reset, stripe-invoice, stripe-subscription, stripe-cancellation, trial-grant, trial-end] |
| **refundStatus** | **String**| refunded keeps only refunded charges and their refunds; not_refunded drops them | [optional] [default to any] [enum: any, refunded, not_refunded] |
| **from** | **OffsetDateTime**| Only entries at or after this time, in RFC 3339 | [optional] |
| **to** | **OffsetDateTime**| Only entries before this time, in RFC 3339. Must be after from | [optional] |

### Return type

[**ListUserCreditTransactionsOutputBody**](ListUserCreditTransactionsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad Request |  -  |
| **403** | Forbidden |  -  |
| **422** | Unprocessable Entity |  -  |
| **500** | Internal Server Error |  -  |

