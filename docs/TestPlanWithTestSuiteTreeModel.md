# TestitApiClient.TestPlanWithTestSuiteTreeModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**testSuites** | [**[TestSuiteWithChildrenModel]**](TestSuiteWithChildrenModel.md) |  | 
**status** | [**TestPlanStatusModel**](TestPlanStatusModel.md) |  | 
**startedOn** | **Date** | Set when test plan is starter (status changed to: In Progress) | [optional] 
**completedOn** | **Date** | set when test plan status is completed (status changed to: Completed) | [optional] 
**createdDate** | **Date** |  | [optional] 
**modifiedDate** | **Date** |  | [optional] 
**createdById** | **String** |  | 
**modifiedById** | **String** |  | [optional] 
**globalId** | **Number** | Used for search Test plan | 
**isDeleted** | **Boolean** |  | 
**lockedDate** | **Date** |  | [optional] 
**id** | **String** |  | 
**lockedById** | **String** |  | [optional] 
**tags** | [**[TagModel]**](TagModel.md) |  | [optional] 
**url** | **String** |  | [optional] 
**bindDefectsToExternalIssueEnabled** | **Boolean** | Null does not change the setting, false disables the linking | [optional] 
**name** | **String** |  | 
**startDate** | **Date** | Used for analytics | [optional] 
**endDate** | **Date** | Used for analytics | [optional] 
**description** | **String** |  | [optional] 
**build** | **String** |  | [optional] 
**projectId** | **String** |  | 
**productName** | **String** |  | [optional] 
**hasAutomaticDurationTimer** | **Boolean** |  | [optional] 
**attributes** | **{String: Object}** |  | 


