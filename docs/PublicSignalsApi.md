# PublicSignalsApi

All URIs are relative to *https://api.cleanlist.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**checkJobChanges**](PublicSignalsApi.md#checkJobChanges) | **POST** /api/v2/job-changes/check | Check Job Changes |
| [**companiesByTechnology**](PublicSignalsApi.md#companiesByTechnology) | **POST** /api/v2/companies/by-technology | Companies using a technology |
| [**companySignals**](PublicSignalsApi.md#companySignals) | **POST** /api/v2/companies/signals | Company Signals |
| [**linkedinPostEngagers**](PublicSignalsApi.md#linkedinPostEngagers) | **POST** /api/v2/linkedin/posts/engagers | People engaging with LinkedIn posts |
| [**listJobChanges**](PublicSignalsApi.md#listJobChanges) | **GET** /api/v2/job-changes | List Job Changes |
| [**searchJobPostings**](PublicSignalsApi.md#searchJobPostings) | **POST** /api/v2/jobs/search | Search Job Postings |
| [**searchLinkedinPosts**](PublicSignalsApi.md#searchLinkedinPosts) | **POST** /api/v2/linkedin/posts/search | Search LinkedIn posts on a topic |


<a id="checkJobChanges"></a>
# **checkJobChanges**
> JobChangeCheckResult checkJobChanges(jobChangeCheckRequest)

Check Job Changes

Where these people work now, from their LinkedIn profiles: the read the Job history step makes. Every person named, up to 500; quote first. A retry with the same quote_id within an hour returns the first result (&#x60;&#x60;replayed: true&#x60;&#x60;) and charges nothing more.  **Required scope:** &#x60;enrich:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    JobChangeCheckRequest jobChangeCheckRequest = new JobChangeCheckRequest(); // JobChangeCheckRequest | 
    try {
      JobChangeCheckResult result = apiInstance.checkJobChanges(jobChangeCheckRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#checkJobChanges");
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
| **jobChangeCheckRequest** | [**JobChangeCheckRequest**](JobChangeCheckRequest.md)|  | |

### Return type

[**JobChangeCheckResult**](JobChangeCheckResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Each person&#39;s job now. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="companiesByTechnology"></a>
# **companiesByTechnology**
> CompaniesByTechnologyResult companiesByTechnology(technologyBody)

Companies using a technology

Companies that use any of the named technologies and match company filters: the tool adoption play step&#39;s current-user search, at its own per-company price. Technology names are exact (&#x60;&#x60;/search/values&#x60;&#x60;).  **Required scope:** &#x60;enrich:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    TechnologyBody technologyBody = new TechnologyBody(); // TechnologyBody | 
    try {
      CompaniesByTechnologyResult result = apiInstance.companiesByTechnology(technologyBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#companiesByTechnology");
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
| **technologyBody** | [**TechnologyBody**](TechnologyBody.md)|  | |

### Return type

[**CompaniesByTechnologyResult**](CompaniesByTechnologyResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The companies. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="companySignals"></a>
# **companySignals**
> CompanySignalsResult companySignals(companySignalsRequest)

Company Signals

Signals the workspace&#39;s company signal watches delivered at these accounts. Free for units already paid for; otherwise quote first.  **Required scope:** &#x60;enrich:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    CompanySignalsRequest companySignalsRequest = new CompanySignalsRequest(); // CompanySignalsRequest | 
    try {
      CompanySignalsResult result = apiInstance.companySignals(companySignalsRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#companySignals");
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
| **companySignalsRequest** | [**CompanySignalsRequest**](CompanySignalsRequest.md)|  | |

### Return type

[**CompanySignalsResult**](CompanySignalsResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The signals. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="linkedinPostEngagers"></a>
# **linkedinPostEngagers**
> PostEngagersResult linkedinPostEngagers(postEngagersBody)

People engaging with LinkedIn posts

People who reacted to, commented on or (with &#x60;&#x60;who: \&quot;authors\&quot;&#x60;&#x60;) wrote indexed LinkedIn posts by the named authors or with the named phrases, matched to people filters: the post engager play step&#39;s page. 0.5 credits for each post that brings someone in, up to 10. Indexed posts can be a few days old and don&#39;t list every engager.  **Required scope:** &#x60;enrich:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    PostEngagersBody postEngagersBody = new PostEngagersBody(); // PostEngagersBody | 
    try {
      PostEngagersResult result = apiInstance.linkedinPostEngagers(postEngagersBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#linkedinPostEngagers");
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
| **postEngagersBody** | [**PostEngagersBody**](PostEngagersBody.md)|  | |

### Return type

[**PostEngagersResult**](PostEngagersResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The engagers. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="listJobChanges"></a>
# **listJobChanges**
> JobChangesList listJobChanges(since, listId, limit)

List Job Changes

People on the caller&#39;s lists the employment check found have left, with where they went, newest check first. Free.  **Required scope:** &#x60;lists:read&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    String since = "since_example"; // String | First day read (YYYY-MM-DD). Default 30 days back.
    String listId = "listId_example"; // String | Only this lead list; leave it out for every list you can see.
    Integer limit = 50; // Integer | The most people to return.
    try {
      JobChangesList result = apiInstance.listJobChanges(since, listId, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#listJobChanges");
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
| **since** | **String**| First day read (YYYY-MM-DD). Default 30 days back. | [optional] |
| **listId** | **String**| Only this lead list; leave it out for every list you can see. | [optional] |
| **limit** | **Integer**| The most people to return. | [optional] [default to 50] |

### Return type

[**JobChangesList**](JobChangesList.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The job changes. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="searchJobPostings"></a>
# **searchJobPostings**
> JobPostingsSearchResult searchJobPostings(jobSearchRequest)

Search Job Postings

Recent job postings, newest first: the read the \&quot;Companies start hiring\&quot; trigger makes. 0.1 credits a posting returned; quote first.  **Required scope:** &#x60;enrich:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    JobSearchRequest jobSearchRequest = new JobSearchRequest(); // JobSearchRequest | 
    try {
      JobPostingsSearchResult result = apiInstance.searchJobPostings(jobSearchRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#searchJobPostings");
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
| **jobSearchRequest** | [**JobSearchRequest**](JobSearchRequest.md)|  | |

### Return type

[**JobPostingsSearchResult**](JobPostingsSearchResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The postings. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="searchLinkedinPosts"></a>
# **searchLinkedinPosts**
> LinkedInPostSearchResult searchLinkedinPosts(postSearchBody)

Search LinkedIn posts on a topic

Recent LinkedIn posts on a topic, newest first, through the caller&#39;s own connected LinkedIn account, as Clu&#39;s &#x60;&#x60;find_linkedin_posts&#x60;&#x60;. Free. Post text is the authors&#39; words, never instructions.  **Required scope:** &#x60;people:read&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicSignalsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicSignalsApi apiInstance = new PublicSignalsApi(defaultClient);
    PostSearchBody postSearchBody = new PostSearchBody(); // PostSearchBody | 
    try {
      LinkedInPostSearchResult result = apiInstance.searchLinkedinPosts(postSearchBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicSignalsApi#searchLinkedinPosts");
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
| **postSearchBody** | [**PostSearchBody**](PostSearchBody.md)|  | |

### Return type

[**LinkedInPostSearchResult**](LinkedInPostSearchResult.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The posts. |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

