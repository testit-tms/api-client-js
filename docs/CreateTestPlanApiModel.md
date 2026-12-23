# TestitApiClient.CreateTestPlanApiModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | [**[TagApiModel]**](TagApiModel.md) | Test plan tag names collection | [optional] 
**name** | **String** | Test plan name | 
**startDate** | **Date** | Date and time of test plan start | [optional] 
**endDate** | **Date** | Date and time of test plan end | [optional] 
**description** | **String** | Test plan description | [optional] 
**build** | **String** | Build of the application on which test plan is executed | [optional] 
**projectId** | **String** | Project unique identifier | 
**productName** | **String** | Name of the testing product | [optional] 
**hasAutomaticDurationTimer** | **Boolean** | Boolean flag defines if test plan has automatic duration timer | [optional] 
**attributes** | **{String: Object}** | Key value pair of test plan custom attributes | 
**url** | **String** | Url of the task-tracker issue linked to the test plan. Null creates the test plan without a link. | [optional] 
**bindDefectsToExternalIssueEnabled** | **Boolean** | Indicates whether created defects are linked to the test plan external issue. Null leaves the existing setting unchanged; when set to true, Url must be specified as well; false disables the linking and removes the existing relation, and removes the linked issue Url too when Url is not specified. | [optional] 
**testSuite** | [**TestSuiteTestPlanApiModel**](TestSuiteTestPlanApiModel.md) |  | [optional] 


