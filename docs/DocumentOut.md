# InvoicePDFs.Model.DocumentOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**DocumentType** | **string** |  | 
**Number** | **string** |  | 
**Status** | **DocumentStatus** |  | 
**IssueDate** | **DateOnly** |  | 
**DueDate** | **DateOnly** |  | [optional] 
**Currency** | **string** |  | 
**Locale** | **string** |  | [optional] 
**BusinessProfileId** | **string** |  | 
**CustomerId** | **string** |  | 
**SourceDocumentId** | **string** |  | [optional] 
**Reason** | **string** |  | [optional] 
**TemplateId** | **string** | The design it prints with. | 
**TemplateVersion** | **int?** |  | [optional] 
**Data** | **Dictionary&lt;string, Object&gt;** | The document&#39;s content, in the shape &#x60;data&#x60; takes on the stateless endpoints such as &#x60;POST /documents/calculate&#x60; and &#x60;POST /documents/validate-compliance&#x60;, so it can be sent to them as is. Its state is on the document itself: &#x60;status&#x60;, &#x60;locale&#x60;, &#x60;source_document_id&#x60;. | 
**Totals** | [**InvoiceTotalsOut**](InvoiceTotalsOut.md) |  | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 
**FinalizedAt** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

