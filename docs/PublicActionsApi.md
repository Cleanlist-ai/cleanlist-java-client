# PublicActionsApi

All URIs are relative to *https://api.cleanlist.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**callAction**](PublicActionsApi.md#callAction) | **POST** /api/v2/actions/{name} | Call an action |
| [**confirmCard**](PublicActionsApi.md#confirmCard) | **POST** /api/v2/actions/confirm | Confirm a card |
| [**listActions**](PublicActionsApi.md#listActions) | **GET** /api/v2/actions | List actions |


<a id="callAction"></a>
# **callAction**
> ActionResult callAction(name, actionCall)

Call an action

Run one action by name. A read or write answers with its result; an action that sends, writes to a CRM, deletes or spends answers with an approval card, which POST /actions/confirm runs once (or send &#x60;commit: true&#x60; to confirm in the same call, under the same rules).

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicActionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicActionsApi apiInstance = new PublicActionsApi(defaultClient);
    String name = "name_example"; // String | The action's name, from GET /actions.
    ActionCall actionCall = new ActionCall(); // ActionCall | 
    try {
      ActionResult result = apiInstance.callAction(name, actionCall);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicActionsApi#callAction");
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
| **name** | **String**| The action&#39;s name, from GET /actions. | |
| **actionCall** | [**ActionCall**](ActionCall.md)|  | |

### Return type

[**ActionResult**](ActionResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="confirmCard"></a>
# **confirmCard**
> ConfirmResult confirmCard(confirmCall)

Confirm a card

Run a card&#39;s held arguments once, after the person said yes.

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicActionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicActionsApi apiInstance = new PublicActionsApi(defaultClient);
    ConfirmCall confirmCall = new ConfirmCall(); // ConfirmCall | 
    try {
      ConfirmResult result = apiInstance.confirmCard(confirmCall);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicActionsApi#confirmCard");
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
| **confirmCall** | [**ConfirmCall**](ConfirmCall.md)|  | |

### Return type

[**ConfirmResult**](ConfirmResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="listActions"></a>
# **listActions**
> Manifest listActions()

List actions

The actions this credential can call, after its scope and plan checks, each with its description and input schema, and the groups they fall in.

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicActionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicActionsApi apiInstance = new PublicActionsApi(defaultClient);
    try {
      Manifest result = apiInstance.listActions();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicActionsApi#listActions");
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

[**Manifest**](Manifest.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |
| **422** | Request failed validation. |  -  |

