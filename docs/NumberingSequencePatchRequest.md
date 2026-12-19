# InvoicePDFs.Model.NumberingSequencePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | A label for the sequence, shown when sequences are listed; it is not part of the numbers. | [optional] 
**Prefix** | **string** | Text at the start of every number, before the date part and counter, such as &#x60;INV-&#x60;. | [optional] 
**DatePattern** | **string** | Text between the prefix and the counter, in which &#x60;{YYYY}&#x60;, &#x60;{YY}&#x60; and &#x60;{MM}&#x60; (braces optional) become the UTC year or month the number is issued in; empty for no date part. | [optional] 
**Padding** | **int** | The counter&#39;s minimum number of digits, padded with leading zeros: 5 prints 13 as &#x60;00013&#x60;. | [optional] 
**NextNumber** | **int** | The counter the next number uses; moving it backwards can reissue a number already used. A &#x60;yearly&#x60; or &#x60;monthly&#x60; sequence that has not yet issued a number in the current period still restarts at 1 when it does. | [optional] 
**Reset** | **string** | When the counter restarts at 1: &#x60;never&#x60;, &#x60;yearly&#x60; at the first number of each UTC calendar year, or &#x60;monthly&#x60; at the first number of each UTC month. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

