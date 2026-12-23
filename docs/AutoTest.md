# TestitApiClient.AutoTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**externalId** | **String** | External ID of the autotest | 
**links** | [**[LinkApiResult]**](LinkApiResult.md) | Collection of the autotest links | [optional] 
**projectId** | **String** | Unique ID of the autotest project | 
**name** | **String** | Name of the autotest | 
**namespace** | **String** | Name of the autotest namespace | [optional] 
**classname** | **String** | Name of the autotest class | [optional] 
**steps** | [**[AutoTestStep]**](AutoTestStep.md) | Collection of the autotest steps | [optional] 
**setup** | [**[AutoTestStep]**](AutoTestStep.md) | Collection of the autotest setup steps | [optional] 
**teardown** | [**[AutoTestStep]**](AutoTestStep.md) | Collection of the autotest teardown steps | [optional] 
**title** | **String** | Name of the autotest in autotest&#39;s card | [optional] 
**description** | **String** | Description of the autotest in autotest&#39;s card | [optional] 
**labels** | [**[Label]**](Label.md) | Collection of the autotest labels | [optional] 
**isFlaky** | **Boolean** | Indicates if the autotest is marked as flaky | [optional] 
**externalKey** | **String** | External key of the autotest | [optional] 
**globalId** | **Number** | Global ID of the autotest | 
**isDeleted** | **Boolean** | Indicates if the autotest is deleted | 
**mustBeApproved** | **Boolean** | Indicates if the autotest has unapproved changes from linked work items | 
**id** | **String** | Unique ID of the autotest | 
**createdDate** | **Date** | Creation date of the autotest | 
**modifiedDate** | **Date** | Last modification date of the project | [optional] 
**createdById** | **String** | Unique ID of the project creator | 
**modifiedById** | **String** | Unique ID of the project last editor | [optional] 
**lastTestRunId** | **String** | Unique ID of the autotest last test run | [optional] 
**lastTestRunName** | **String** | Name of the autotest last test run | [optional] 
**lastTestResultId** | **String** | Unique ID of the autotest last test result | [optional] 
**lastTestResultConfiguration** | [**ConfigurationShort**](ConfigurationShort.md) | Configuration of the autotest last test result | [optional] 
**lastTestResultOutcome** | **String** | Outcome of the autotest last test result | [optional] 
**stabilityPercentage** | **Number** | Stability percentage of the autotest | [optional] 
**autoTestCase** | [**AutoTestCase**](AutoTestCase.md) | Auto test case linked with the autotest | [optional] 
**layer** | [**LayerApiResult**](LayerApiResult.md) | Assigned layer of the autotest. | [optional] 


