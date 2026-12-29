# InvoicePDFs.Model.BatchCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Operation** | **string** | What to do with each item: &#x60;render&#x60;, the only value, makes one PDF per item. | [optional] [default to OperationEnum.Render]
**Items** | [**List&lt;BatchItemInput&gt;**](BatchItemInput.md) | The documents to render, 1 to 500. Each one that renders becomes one PDF in the batch&#39;s ZIP, named after its &#x60;external_id&#x60;, or its item id when it has none. | 
**TemplateId** | **string** | The template every item renders with: a built-in id such as &#x60;tpl_graphite&#x60; (the default) or one of your &#x60;ctpl_&#x60; templates. One that does not exist prints with &#x60;tpl_graphite&#x60;, and &#x60;template_id&#x60; in the answer says so. | [optional] [default to "tpl_graphite"]
**TemplateVersion** | **int?** |  | [optional] 
**Output** | [**BatchOutputOptions**](BatchOutputOptions.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

