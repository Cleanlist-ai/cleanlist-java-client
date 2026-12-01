# PublicFoldersApi

All URIs are relative to *https://api.cleanlist.ai*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createFolder**](PublicFoldersApi.md#createFolder) | **POST** /api/v2/folders | Create a folder |
| [**deleteFolder**](PublicFoldersApi.md#deleteFolder) | **DELETE** /api/v2/folders/{folder_id} | Delete a folder |
| [**listFolders**](PublicFoldersApi.md#listFolders) | **GET** /api/v2/folders | List folders |
| [**updateFolder**](PublicFoldersApi.md#updateFolder) | **PATCH** /api/v2/folders/{folder_id} | Rename a folder |


<a id="createFolder"></a>
# **createFolder**
> FolderDetailResponse createFolder(createFolderRequest)

Create a folder

Create a root-level folder for filing lead lists (see &#x60;folder_id&#x60; on create_list / rename_list). Idempotent on name: an exact same-name folder you already own (case-insensitive) is returned with &#x60;reused: true&#x60; instead of a duplicate — MCP agents commonly fire the same create twice. Free; requires the &#x60;lists:write&#x60; scope.  **📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists  **Required scope:** &#x60;lists:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicFoldersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicFoldersApi apiInstance = new PublicFoldersApi(defaultClient);
    CreateFolderRequest createFolderRequest = new CreateFolderRequest(); // CreateFolderRequest | 
    try {
      FolderDetailResponse result = apiInstance.createFolder(createFolderRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicFoldersApi#createFolder");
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
| **createFolderRequest** | [**CreateFolderRequest**](CreateFolderRequest.md)|  | |

### Return type

[**FolderDetailResponse**](FolderDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Request failed validation. |  -  |
| **400** | Bad request. |  -  |
| **401** | Authentication required or invalid. |  -  |
| **403** | Permission denied or feature not enabled. |  -  |
| **404** | Resource not found. |  -  |
| **409** | Resource conflict. |  -  |
| **429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Internal error. |  -  |
| **502** | Upstream provider error. |  -  |

<a id="deleteFolder"></a>
# **deleteFolder**
> DeleteFolderResponse deleteFolder(folderId, force)

Delete a folder

Delete a folder. Lists inside are unfiled (their &#x60;folder_id&#x60; becomes null), never deleted; child folders are removed with it. A non-empty folder returns 409 &#x60;folder_not_empty&#x60; with the list count unless &#x60;force&#x3D;true&#x60;, because unfiling affects every member&#39;s lists in it. Organization members share folder access. Free; requires &#x60;lists:write&#x60;.  **📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists  **Required scope:** &#x60;lists:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicFoldersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicFoldersApi apiInstance = new PublicFoldersApi(defaultClient);
    String folderId = "folderId_example"; // String | The folder's id.
    Boolean force = false; // Boolean | Delete even when the folder still holds lists. The lists are unfiled (moved to the root), never deleted.
    try {
      DeleteFolderResponse result = apiInstance.deleteFolder(folderId, force);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicFoldersApi#deleteFolder");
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
| **folderId** | **String**| The folder&#39;s id. | |
| **force** | **Boolean**| Delete even when the folder still holds lists. The lists are unfiled (moved to the root), never deleted. | [optional] [default to false] |

### Return type

[**DeleteFolderResponse**](DeleteFolderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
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

<a id="listFolders"></a>
# **listFolders**
> FoldersPageResponse listFolders()

List folders

Return every folder in the credential&#39;s organization as a flat list with a live per-folder list count. Folders are few, so there is no paging; build the tree from &#x60;parent_id&#x60; if you need one. Free; requires the &#x60;lists:read&#x60; scope.  **📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists  **Required scope:** &#x60;lists:read&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicFoldersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicFoldersApi apiInstance = new PublicFoldersApi(defaultClient);
    try {
      FoldersPageResponse result = apiInstance.listFolders();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicFoldersApi#listFolders");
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

[**FoldersPageResponse**](FoldersPageResponse.md)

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

<a id="updateFolder"></a>
# **updateFolder**
> FolderDetailResponse updateFolder(folderId, updateFolderRequest)

Rename a folder

Rename a folder. PATCH semantics: only the fields present change; an empty body is a 422. Renaming to the current name is an idempotent 200 no-op. Organization members share folder access. Free; requires &#x60;lists:write&#x60;.  **📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists  **Required scope:** &#x60;lists:write&#x60;

### Example
```java
// Import classes:
import ai.cleanlist.client.ApiClient;
import ai.cleanlist.client.ApiException;
import ai.cleanlist.client.Configuration;
import ai.cleanlist.client.auth.*;
import ai.cleanlist.client.models.*;
import ai.cleanlist.client.api.PublicFoldersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.cleanlist.ai");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    PublicFoldersApi apiInstance = new PublicFoldersApi(defaultClient);
    String folderId = "folderId_example"; // String | The folder's id.
    UpdateFolderRequest updateFolderRequest = new UpdateFolderRequest(); // UpdateFolderRequest | 
    try {
      FolderDetailResponse result = apiInstance.updateFolder(folderId, updateFolderRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PublicFoldersApi#updateFolder");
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
| **folderId** | **String**| The folder&#39;s id. | |
| **updateFolderRequest** | [**UpdateFolderRequest**](UpdateFolderRequest.md)|  | |

### Return type

[**FolderDetailResponse**](FolderDetailResponse.md)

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

