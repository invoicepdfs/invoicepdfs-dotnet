# InvoicePDFs.Model.TemplateCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | A name for the template, shown when templates are listed; it is not printed on documents. | 
**Description** | **string** |  | [optional] 
**BaseTemplateId** | **string** | The built-in design this template adjusts: &#x60;tpl_modern&#x60; (the default), &#x60;tpl_classic&#x60;, &#x60;tpl_minimal&#x60;, &#x60;tpl_bold&#x60;, &#x60;tpl_compact&#x60; or &#x60;tpl_refined&#x60;. Any other id is refused, and it cannot be changed later. | [optional] [default to "tpl_modern"]
**Config** | [**TemplateConfig**](TemplateConfig.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

