# De-embedding Attributes
  - [**NIRFSA\_ATTR\_DEEMBEDDING\_TYPE**](#NIRFSA_ATTR_DEEMBEDDING_TYPE)
  - [**NIRFSA\_ATTR\_DEEMBEDDING\_SELECTED\_TABLE**](#NIRFSA_ATTR_DEEMBEDDING_SELECTED_TABLE)
# **NIRFSA\_ATTR\_DEEMBEDDING\_TYPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the type of de-embedding to apply to measurements on the specified port.

To use this attribute, you must use the channelName parameter of the niRFSA_SetAttributeViInt32 function to specify the name of the port to configure for de-embedding.

If you set this attribute to NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR or NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR, NI-RFSA adjusts the instrument settings and the returned data to remove the effects of the external network between the instrument and the DUT.

PXIe-5831/5832: NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR is only supported for TRX Ports.

**Defined Values:**

|NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_NONE (3900)|De-embedding is not applied to the measurement.|
| :- | :- |
|NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR (3901)|De-embeds the measurement using only the gain term.|
|NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR (3902)|De-embeds the measurement using the gain term and the reflection term.|
**Default Value**: NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR

**Valid Values for PXIe-5830/5840/5841** : NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR or NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_NONE

**Valid Values for PXIe-5831/5832:** NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR, NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR, or NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_NONE

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_DEEMBEDDING\_SELECTED\_TABLE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Selects the de-embedding table to apply to the measurements on the specified port.

To use this attribute, you must use the channelName parameter of the niRFSA_SetAttributeViString function to specify the name of the port to configure for de-embedding.

If de-embedding is enabled, NI-RFSA uses the specified table to remove the effects of the external network between the instrument and the DUT.

Use the niRFSA_CreateDeembeddingSparameterTableArray function to create tables.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
