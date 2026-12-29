# InvoicePDFs.Model.TemplateDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TemplateId** | **string** |  | 
**Name** | **string** |  | 
**Description** | **string** | What the design looks like, in one line. | 
**Category** | **string** | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. | 
**Colors** | **List&lt;TemplateDetail.ColorsEnum&gt;** | The colours it shows, the main one first. | 
**Tags** | **List&lt;string&gt;** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. | 
**PreviewUrl** | **string** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. | 
**ThumbnailUrl** | **string** | The same picture, 400 pixels wide. Public. | 
**DocumentType** | **string** |  | [optional] [default to DocumentTypeEnum.Invoice]
**Engine** | **string** |  | [optional] [default to "html-css"]
**Config** | [**TemplateConfig**](TemplateConfig.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

