# General Attributes
  - [**NIRFSA\_ATTR\_ACQUISITION\_TYPE**](#NIRFSA_ATTR_ACQUISITION_TYPE)
  - [**NIRFSA\_ATTR\_CAL\_DIGITIZER\_ID**](#NIRFSA_ATTR_CAL_DIGITIZER_ID)
# **NIRFSA\_ATTR\_ACQUISITION\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|[niRFSA_ConfigureAcquisitionType](#chmtopic7)|
## **Description**
Configures the session to either acquire I/Q data or to compute a power spectrum over the specified frequency range.

**Defined Values:**


|NIRFSA\_VAL\_IQ (100)|Configures NI-RFSA for I/Q acquisitions. |
| :- | :- |
|NIRFSA\_VAL\_SPECTRUM (101)|Configures NI-RFSA for spectrum acquisitions.|
**Default Value**: NIRFSA\_VAL\_IQ

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_CAL\_DIGITIZER\_ID**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Returns the currently associated digitizer ID. Allows the use of self calibration data when configured in external digitizer mode.

**Default Value**: "" (empty string) in external digitizer mode 

**Supported Devices**: PXIe-5606 (external digitizer mode), PXIe-5663/5663E/5665/5667/5668
