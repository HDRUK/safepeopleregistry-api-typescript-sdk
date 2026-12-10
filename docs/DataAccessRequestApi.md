# DataAccessRequestApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_2680f14c838b5bd3d22b7dda5ad01d57**](#_2680f14c838b5bd3d22b7dda5ad01d57) | **POST** /api/v1/data_access_module/session | A fresh Data Access Module session token for the signed-in user|
|[**_28557622d0c510a23def7cae211851d2**](#_28557622d0c510a23def7cae211851d2) | **POST** /api/v1/data_access_module/custodian_settings | A one-time link to the Data Access Module\&#39;s settings for a custodian admin|
|[**_4d6e8226561fe7294f259a77026c7787**](#_4d6e8226561fe7294f259a77026c7787) | **POST** /api/v1/data_access_module/custodian_session | A Data Access Module session token for a custodian user|
|[**a1a2829c6796371c6818a152d9344c0f**](#a1a2829c6796371c6818a152d9344c0f) | **POST** /api/v1/projects/{id}/data_access_request | Open the researcher\&#39;s data access requests for a project|
|[**b71e5dd2f76643e2f85afcba8d14afe0**](#b71e5dd2f76643e2f85afcba8d14afe0) | **POST** /api/v1/projects/{id}/data_access_request/applications | Start a new data access request for a project|

# **_2680f14c838b5bd3d22b7dda5ad01d57**
> Model2680f14c838b5bd3d22b7dda5ad01d57200Response _2680f14c838b5bd3d22b7dda5ad01d57()


### Example

```typescript
import {
    DataAccessRequestApi,
    Configuration
} from '@hdruk/safepeopleregistry-api-sdk';

const configuration = new Configuration();
const apiInstance = new DataAccessRequestApi(configuration);

const { status, data } = await apiInstance._2680f14c838b5bd3d22b7dda5ad01d57();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Model2680f14c838b5bd3d22b7dda5ad01d57200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success |  -  |
|**502** | The Data Access Module returned an error |  -  |
|**503** | The Data Access Module is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **_28557622d0c510a23def7cae211851d2**
> Model28557622d0c510a23def7cae211851d2200Response _28557622d0c510a23def7cae211851d2()

Signs the user in to the DAM web app at their custodian\'s application form templates. CUSTODIAN_ADMIN only.

### Example

```typescript
import {
    DataAccessRequestApi,
    Configuration
} from '@hdruk/safepeopleregistry-api-sdk';

const configuration = new Configuration();
const apiInstance = new DataAccessRequestApi(configuration);

const { status, data } = await apiInstance._28557622d0c510a23def7cae211851d2();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Model28557622d0c510a23def7cae211851d2200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success |  -  |
|**403** | Not a custodian admin |  -  |
|**502** | The Data Access Module returned an error |  -  |
|**503** | The Data Access Module is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **_4d6e8226561fe7294f259a77026c7787**
> Model4d6e8226561fe7294f259a77026c7787200Response _4d6e8226561fe7294f259a77026c7787()

For the embedded custodian screens. The DAM permissions follow the user\'s SPR permissions: every custodian user reviews; CUSTODIAN_APPROVER also decides and assigns reviewers; CUSTODIAN_ADMIN also sets up the custodian\'s form and notifications (settings: true).

### Example

```typescript
import {
    DataAccessRequestApi,
    Configuration
} from '@hdruk/safepeopleregistry-api-sdk';

const configuration = new Configuration();
const apiInstance = new DataAccessRequestApi(configuration);

const { status, data } = await apiInstance._4d6e8226561fe7294f259a77026c7787();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Model4d6e8226561fe7294f259a77026c7787200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success |  -  |
|**403** | Not a custodian user |  -  |
|**502** | The Data Access Module returned an error |  -  |
|**503** | The Data Access Module is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **a1a2829c6796371c6818a152d9344c0f**
> A1a2829c6796371c6818a152d9344c0f200Response a1a2829c6796371c6818a152d9344c0f()

Only researchers on the project. Returns a short-lived DAM session token, the project\'s dataset ids (to list its applications in the DAM) and the applications still in progress. Nothing is created.

### Example

```typescript
import {
    DataAccessRequestApi,
    Configuration
} from '@hdruk/safepeopleregistry-api-sdk';

const configuration = new Configuration();
const apiInstance = new DataAccessRequestApi(configuration);

let id: number; // (default to undefined)

const { status, data } = await apiInstance.a1a2829c6796371c6818a152d9344c0f(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**A1a2829c6796371c6818a152d9344c0f200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success |  -  |
|**400** | The project has no data custodians |  -  |
|**403** | Not a researcher on the project |  -  |
|**502** | The Data Access Module returned an error |  -  |
|**503** | The Data Access Module is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **b71e5dd2f76643e2f85afcba8d14afe0**
> B71e5dd2f76643e2f85afcba8d14afe0201Response b71e5dd2f76643e2f85afcba8d14afe0()

Only researchers on the project, and only when none of theirs for it is in progress (a draft, or being reviewed).

### Example

```typescript
import {
    DataAccessRequestApi,
    Configuration
} from '@hdruk/safepeopleregistry-api-sdk';

const configuration = new Configuration();
const apiInstance = new DataAccessRequestApi(configuration);

let id: number; // (default to undefined)

const { status, data } = await apiInstance.b71e5dd2f76643e2f85afcba8d14afe0(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**B71e5dd2f76643e2f85afcba8d14afe0201Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |
|**400** | The project has no data custodians |  -  |
|**403** | Not a researcher on the project |  -  |
|**409** | A request for the project is already in progress |  -  |
|**502** | The Data Access Module returned an error |  -  |
|**503** | The Data Access Module is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

