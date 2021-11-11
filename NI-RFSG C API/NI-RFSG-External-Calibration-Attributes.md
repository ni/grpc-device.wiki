# External Calibration Attributes
  - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_TEMPERATURE**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_TEMPERATURE)
  - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_RECOMMENDED\_INTERVAL**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_RECOMMENDED_INTERVAL)
# **NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150077|ViReal64|R/W|None|None|
## **Description**
Returns the temperature of the device at the time of the last external calibration.

**Units**: degrees Celsius (°C)

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_RECOMMENDED\_INTERVAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150076|ViInt32|R/W|None|None|
## **Description**
Returns the recommended interval between each external calibration of the device.

**Units**: months

**Supported Devices:**PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
