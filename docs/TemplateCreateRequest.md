# InvoicePDFs.Model.TemplateCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | A name for the template, shown when templates are listed; it is not printed on documents. | 
**Description** | **string** |  | [optional] 
**BaseTemplateId** | **string** | The built-in design this template adjusts, &#x60;tpl_graphite&#x60; by default. &#x60;GET /templates&#x60; lists them all. One that does not exist is saved as the default. It cannot be changed later. | [optional] [default to "tpl_graphite"]
**Config** | [**TemplateConfig**](TemplateConfig.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

