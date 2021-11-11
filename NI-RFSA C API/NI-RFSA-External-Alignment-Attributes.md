# External Alignment Attributes
  - [**NI 5665**](#ni-5665)
    - [**NIRFSA\_ATTR\_5665\_PRESELECTOR\_TUNING\_DAC\_VALUE**](#NIRFSA_ATTR_5665_PRESELECTOR_TUNING_DAC_VALUE)
# NI 5665

# **NIRFSA\_ATTR\_5665\_PRESELECTOR\_TUNING\_DAC\_VALUE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the preselector tuning DAC value during the preselector external alignment step. This value is valid only during a external alignment session.

**Valid Values:**

|**Device**|**Value**|
| :-: | :-: |
|PXIe-5605|0 to 16,383|
|PXIe-5606|0 to 65,535|
**Defined Values:** 0 to 15.5

**Default Value**: N/A

**Supported Devices**: PXIe-5605/5606 (external digitizer mode), PXIe-5665/5668
