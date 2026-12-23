# TestitApiClient.AutoTestsProjectApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**apiV2ProjectsProjectIdAutoTestsImportPost**](AutoTestsProjectApi.md#apiV2ProjectsProjectIdAutoTestsImportPost) | **POST** /api/v2/projects/{projectId}/auto-tests/import | Schedules import of auto tests JUnit XML report.



## apiV2ProjectsProjectIdAutoTestsImportPost

> apiV2ProjectsProjectIdAutoTestsImportPost(projectId, opts)

Schedules import of auto tests JUnit XML report.

### Example

```javascript
import TestitApiClient from 'testit-api-client';
let defaultClient = TestitApiClient.ApiClient.instance;
// Configure API key authorization: PrivateToken
let PrivateToken = defaultClient.authentications['PrivateToken'];
PrivateToken.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//PrivateToken.apiKeyPrefix = 'Token';
// Configure API key authorization: Identity.Application
let Identity.Application = defaultClient.authentications['Identity.Application'];
Identity.Application.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Identity.Application.apiKeyPrefix = 'Token';

let apiInstance = new TestitApiClient.AutoTestsProjectApi();
let projectId = "projectId_example"; // String | Project ID
let opts = {
  'scheduleAutoTestsReportImportsApiModel': new TestitApiClient.ScheduleAutoTestsReportImportsApiModel() // ScheduleAutoTestsReportImportsApiModel | The request model with collection of reports to import.
};
apiInstance.apiV2ProjectsProjectIdAutoTestsImportPost(projectId, opts).then(() => {
  console.log('API called successfully.');
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **String**| Project ID | 
 **scheduleAutoTestsReportImportsApiModel** | [**ScheduleAutoTestsReportImportsApiModel**](ScheduleAutoTestsReportImportsApiModel.md)| The request model with collection of reports to import. | [optional] 

### Return type

null (empty response body)

### Authorization

[PrivateToken](../README.md#PrivateToken), [Identity.Application](../README.md#Identity.Application)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

