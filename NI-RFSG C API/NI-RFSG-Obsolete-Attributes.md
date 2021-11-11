# Obsolete Attributes
  - [**NIRFSG\_ATTR\_IQ\_ENABLED**](#NIRFSG_ATTR_IQ_ENABLED)
  - [**NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT**](#NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY_INCREMENT)
  - [**NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT\_ANCHOR**](#NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY_INCREMENT_ANCHOR)
  - [**NIRFSG\_ATTR\_SAMPLE\_CLOCK\_RATE**](#NIRFSG_ATTR_SAMPLE_CLOCK_RATE)
  - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_USER_DEFINED_INFO)
  - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO\_MAX\_SIZE**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_USER_DEFINED_INFO_MAX_SIZE)
# **NIRFSG\_ATTR\_IQ\_ENABLED [OBSOLETE]**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250401|ViBoolean|R/W|None|[niRFSG_ConfigureIQEnabled](#chmtopic59)|
## **Description**

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is obsolete and should not be used.|
| :- | :- |
Enables or disables IQ (vector) modulation of the output signal. Enabling this attribute is required for generating arbitrary signals. To set this attribute, the NI-RFSG device must be in the Configuration state. 

**Defined Values:**

|VI\_TRUE|IQ modulation is enabled.|
| :- | :- |
|VI\_FALSE|IQ modulation is disabled.|
**Default Value:** VI\_FALSE
# **NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT [OBSOLETE]**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViReal64|R/W|None|None|
## **Description**

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is obsolete and should not be used.|
| :- | :- |
Affects which upconverter center frequencies are used. You can use this attribute to speed up frequency sweeps by reducing the number of times the upconverter retunes.



If the upconverter center frequency (UCF) is explicitly set, the UCF is selected according to the following formula:

UCF anchor + (UCF increment·k)




where    *k* is any positive or negative integer

**Units**: hertz (Hz)

**Supported Devices:** PXIe-5672
# **NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT\_ANCHOR [OBSOLETE]**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViReal64|R/W|None|None|
## **Description**

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is obsolete and should not be used.|
| :- | :- |
Specifies the reference point for the upconverter center frequencies to use. You can use this attribute to speed up frequency sweeps by reducing the number of times the upconverter retunes.

If explicitly set, the upconverter center frequency (UCF) is selected according to the following formula:

UCF anchor + (UCF increment · k)

where     *k* is any positive or negative integer

**Units**: hertz (Hz)

**Supported Devices:** PXIe-5672
# **NIRFSG\_ATTR\_SAMPLE\_CLOCK\_RATE [OBSOLETE]**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViReal64|R/W|None|[niRFSG_ConfigureRefClock](#chmtopic43)|
## **Description**
Specifies the sample rate at which the arbitrary waveform was produced, expressed in samples per second. Use the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute in place of this attribute. 

**Defined Values:**

|**Value**|**Description**|
| :-: | :-: |
|50E6|50 MS/s|
|100E6|100 MS/s|

# **NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO [OBSOLETE]**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150078|ViString|R/W|None|None|
## **Description**

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is obsolete and should not be used.|
| :- | :- |
Specifies a string that contains arbitrary, user-defined information that is stored with external calibration data.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653, PXI-5670/5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO\_MAX\_SIZE [OBSOLETE]**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150079|ViInt32|R/W|None|None|
## **Description**

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is obsolete and should not be used.|
| :- | :- |
Returns the maximum string length for the [NIRFSG_ATTR_EXTERNAL_CALIBRATION_USER_DEFINED_INFO](#chmtopic280) attribute.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653, PXI-5670/5671, PXIe-5672/5673/5673E
