# UpdateTestPlanApiModel

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Test plan unique internal identifier | 
**lockedById** | **UUID** | User who locked test plan modification internal identifier | [optional] 
**name** | **String** | Test plan name | 
**startDate** | **Date** | Date and time of test plan start | [optional] 
**endDate** | **Date** | Date and time of test plan end | [optional] 
**description** | **String** | Test plan description | [optional] 
**build** | **String** | Build of the application on which test plan is executed | [optional] 
**projectId** | **UUID** | Project unique identifier | 
**productName** | **String** | Name of the testing product | [optional] 
**hasAutomaticDurationTimer** | **Bool** | Boolean flag defines if test plan has automatic duration timer | [optional] 
**attributes** | **[String: AnyCodable]** | Key value pair of test plan custom attributes | [optional] 
**tags** | [TagApiModel] | Test plan tag names collection | [optional] 
**url** | **String** | Url of the task-tracker issue linked to the test plan. Null leaves the existing link and the issue relation unchanged; set BindDefectsToExternalIssueEnabled to false to remove them. | [optional] 
**bindDefectsToExternalIssueEnabled** | **Bool** | Indicates whether created defects are linked to the test plan external issue. Null leaves the existing setting unchanged; when set to true, Url must be specified as well; false disables the linking and removes the existing relation, and removes the linked issue Url too when Url is not specified. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


