# InvoicePDFs.Model.NumberingSequenceCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | A label for the sequence, shown when sequences are listed; it is not part of the numbers. | 
**DocumentType** | **string** | The document type this sequence numbers. A document created without a &#x60;number&#x60; takes its number from the oldest sequence of its type. | [optional] [default to DocumentTypeEnum.Invoice]
**Prefix** | **string** | Text at the start of every number, before the date part and counter, such as &#x60;INV-&#x60;. | [optional] [default to "INV-"]
**DatePattern** | **string** | Text between the prefix and the counter, in which &#x60;{YYYY}&#x60;, &#x60;{YY}&#x60; and &#x60;{MM}&#x60; (braces optional) become the UTC year or month the number is issued in; empty for no date part. | [optional] [default to "{YYYY}-"]
**Padding** | **int** | The counter&#39;s minimum number of digits, padded with leading zeros: 5 prints 13 as &#x60;00013&#x60;. | [optional] [default to 5]
**NextNumber** | **int** | The counter value the next number is built from. The first number a sequence issues uses it as given, whatever &#x60;reset&#x60; is, so a sequence can continue another system&#39;s numbering (&#x60;1001&#x60;). | [optional] [default to 1]
**Reset** | **string** | When the counter returns to 1: &#x60;never&#x60;, &#x60;yearly&#x60; or &#x60;monthly&#x60;. A reset happens on the first number of a new year or month after a number was issued in an earlier one; it never overrides the &#x60;next_number&#x60; a sequence starts from. | [optional] [default to ResetEnum.Yearly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

