# Load Configurations Attributes
  - [**NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS**](#NIRFSG_ATTR_LOAD_CONFIGURATIONS_FROM_FILE_LOAD_OPTIONS)
  - [**NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS**](#NIRFSG_ATTR_LOAD_CONFIGURATIONS_FROM_FILE_RESET_OPTIONS)
# **NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150290|ViInt32|R/W|None|None|
## **Description**
Specifies the configurations to skip while loading from a file.

**Defined Values:**

|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS\_SKIP\_NONE|NI-RFSG loads all the configurations to the session.|
| :- | :- |
|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS\_SKIP\_WAVEFORMS|NI-RFSG skips loading the waveform configurations to the session.|
**Default Value:** RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS\_SKIP\_NONE

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150291|ViInt32|R/W|None|None|
## **Description**
Specifies the configurations to skip to reset while loading configurations from a file.

**Defined Values:**

|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS\_SKIP\_NONE|NI-RFSG resets all configurations.|
| :- | :- |
|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS\_SKIP\_WAVEFORMS|NI-RFSG skips resetting the waveform configurations.|
|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS\_SKIP\_SCRIPTS|NI-RFSG skips resetting the scripts.|
|RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS\_SKIP\_DEEMBEDDING\_TABLES|NI-RFSG skips resetting the de-embedding tables.|
**Default Value:** RFSG\_VAL\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS\_SKIP\_NONE

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
