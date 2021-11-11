# Modulation Attributes
  - [**Analog**](#analog)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_AM\_SENSITIVITY**](#NIRFSG_ATTR_ANALOG_MODULATION_AM_SENSITIVITY)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_BAND**](#NIRFSG_ATTR_ANALOG_MODULATION_FM_BAND)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_DEVIATION**](#NIRFSG_ATTR_ANALOG_MODULATION_FM_DEVIATION)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_NARROWBAND\_INTEGRATOR**](#NIRFSG_ATTR_ANALOG_MODULATION_FM_NARROWBAND_INTEGRATOR)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_SENSITIVITY**](#NIRFSG_ATTR_ANALOG_MODULATION_FM_SENSITIVITY)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_TYPE**](#NIRFSG_ATTR_ANALOG_MODULATION_TYPE)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_DEVIATION**](#NIRFSG_ATTR_ANALOG_MODULATION_PM_DEVIATION)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_MODE**](#NIRFSG_ATTR_ANALOG_MODULATION_PM_MODE)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_SENSITIVITY**](#NIRFSG_ATTR_ANALOG_MODULATION_PM_SENSITIVITY)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_WAVEFORM\_FREQUENCY**](#NIRFSG_ATTR_ANALOG_MODULATION_WAVEFORM_FREQUENCY)
    - [**NIRFSG\_ATTR\_ANALOG\_MODULATION\_WAVEFORM\_TYPE**](#NIRFSG_ATTR_ANALOG_MODULATION_WAVEFORM_TYPE)
  - [**Digital**](#digital)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_FSK\_DEVIATION**](#NIRFSG_ATTR_DIGITAL_MODULATION_FSK_DEVIATION)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_TYPE**](#NIRFSG_ATTR_DIGITAL_MODULATION_TYPE)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_PRBS\_ORDER**](#NIRFSG_ATTR_DIGITAL_MODULATION_PRBS_ORDER)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_PRBS\_SEED**](#NIRFSG_ATTR_DIGITAL_MODULATION_PRBS_SEED)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_SYMBOL\_RATE**](#NIRFSG_ATTR_DIGITAL_MODULATION_SYMBOL_RATE)
    - [**NIRFSG\_ATTR\_DIGITAL\_MODULATION\_WAVEFORM\_TYPE**](#NIRFSG_ATTR_DIGITAL_MODULATION_WAVEFORM_TYPE)
# Analog

# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_AM\_SENSITIVITY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150167|ViReal64|R/W|None|None|
## **Description**
Specifies an uncalibrated digital-to-analog converter (DAC) value that scales the input signal before the signal modulates the carrier. A value of 0 completely attenuates the signal, and a value of 100 passes the full-scale signal to the modulator.

When using the PXIe-5654 with PXIe-5696, NI-RFSG may coerce AM sensitivity. Coercing the AM sensitivity prevents overpower conditions at the PXIe-5696 input. Read this attribute to determine the coerced value.

**Default Value:** 100

**Valid Values:** 0 to 100

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Amplitude Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_BAND**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150191|ViInt32|R/W|None|None|
## **Description**
Specifies the analog modulation frequency modulation (FM) band to use. Wideband FM allows for modulating signals higher than 100 kHz. Narrowband FM allows for modulating lower frequency signals.

**Defined Values:**

|NIRFSG\_VAL\_NARROWBAND|Specifies narrowband frequency modulation.|
| :- | :- |
|NIRFSG\_VAL\_WIDEBAND|Specifies wideband frequency modulation.|
**Default Value:** NIRFSG\_VAL\_WIDEBAND

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Frequency Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_DEVIATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150035|ViReal64|R/W|None|None|
## **Description**
Specifies the frequency deviation to use in frequency modulation.

**Units**: hertz (Hz)

**Default Value:** 1 kHz

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_NARROWBAND\_INTEGRATOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150165|ViInt32|R/W|None|None|
## **Description**
Specifies the narrowband frequency modulation (FM) range to apply by sending the signal through an integrator.

This attribute is valid only when you set the [NIRFSG_ATTR_ANALOG_MODULATION_TYPE](#chmtopic264) attribute to NIRFSG\_VAL\_FM and the [NIRFSG_ATTR_ANALOG_MODULATION_FM_BAND](#chmtopic260) attribute to NIRFSG\_VAL\_NARROWBAND.

**Defined Values:**

|NIRFSG\_VAL\_100HZ\_TO\_1KHZ|Specifies a range from 100 Hz to 1 kHz.|
| :- | :- |
|NIRFSG\_VAL\_1KHZ\_TO\_10KHZ|Specifies a range from 1 kHz to 10 kHz.|
|NIRFSG\_VAL\_10KHZ\_TO\_100KHZ|Specifies a range from 10 kHz to 100 kHz.|
**Default Value:** NIRFSG\_VAL\_100HZ\_TO\_1KHZ

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Frequency Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_FM\_SENSITIVITY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150166|ViReal64|R/W|None|None|
## **Description**
Specifies an uncalibrated digital-to-analog converter (DAC) value that scales the input signal before the signal modulates the carrier. A value of 0 completely attenuates the signal, and a value of 100 passes the full-scale signal to the modulator.

**Default Value:** 100

**Valid Values:** 0 to 100

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Frequency Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150032|ViInt32|R/W|None|None|
## **Description**
Specifies the analog modulation format to use.

**Defined Values:**

|NIRFSG\_VAL\_NONE|Disables analog modulation.|
| :- | :- |
|NIRFSG\_VAL\_FM|Specifies that the analog modulation type is FM.|
|NIRFSG\_VAL\_PM|Specifies that the analog modulation type is PM.|
|NIRFSG\_VAL\_AM|Specifies that the analog modulation type is AM.|
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Modulation

PXI/PXIe-5650/5651/5652 Modulation Schemes

PXIe-5654/5654 with PXIe-5696 Modulation Schemes
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_DEVIATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150062|ViReal64|R/W|None|None|
## **Description**
Specifies the deviation to use in phase modulation, in degrees.

**Units**: degrees (°)

**Default Value:** 90°

**Supported Devices:** PXI/PXIe-5650/5651/5652, PXIe-5653 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150192|ViInt32|R/W|None|None|
## **Description**
Specifies the phase modulation (PM) mode to use. 

**Defined Values:**

|NIRFSG\_VAL\_HIGH\_DEVIATION|Specifies high deviation. High deviation comes at the expense of a higher phase noise.|
| :- | :- |
|NIRFSG\_VAL\_LOW\_PHASE\_NOISE|Specifies low phase noise. Low phase noise comes at the expense of a lower maximum deviation.|
**Default Value:** NIRFSG\_VAL\_LOW\_PHASE\_NOISE

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Phase Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_PM\_SENSITIVITY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150168|ViReal64|R/W|None|None|
## **Description**
Specifies an uncalibrated digital-to-analog converter (DAC) value that scales the input signal before the signal modulates the carrier. A value of 0 completely attenuates the signal, and a value of 100 passes the full-scale signal to the modulator.

**Default Value:** 100

**Valid Values:** 0 to 100

**Supported Devices:** PXIe-5654/5654 with PXIe-5696 

**Related Topics**

Phase Modulation
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_WAVEFORM\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150034|ViReal64|R/W|None|None|
## **Description**
Specifies the frequency of the waveform to use as the message signal in analog modulation.

**Units:** hertz (Hz)

**Default Value:** 1 kHz

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_ANALOG\_MODULATION\_WAVEFORM\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150033|ViInt32|R/W|None|None|
## **Description**
Specifies the type of waveform to use as the message signal for analog modulation.

**Defined Values:**

|NIRFSG\_VAL\_SINE|Specifies that the analog modulation waveform type is sine.|
| :- | :- |
|NIRFSG\_VAL\_SQUARE|Specifies that the analog modulation waveform type is square.|
|NIRFSG\_VAL\_TRIANGLE|Specifies that the analog modulation waveform type is triangle.|
**Default Value:** NIRFSG\_VAL\_SINE

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# Digital

# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_FSK\_DEVIATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150041|ViReal64|R/W|None|None|
## **Description**
Specifies the deviation to use in FSK modulation.

**Units**: hertz (Hz)

**Default Value:** 1,000

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150036|ViInt32|R/W|None|None|
## **Description**
Specifies the digital modulation format to use.

**Defined Values:**

|NIRFSG\_VAL\_NONE|Disables digital modulation.|
| :- | :- |
|NIRFSG\_VAL\_FSK|Specifies that the digital modulation type is frequency-shift keying (FSK).|
|NIRFSG\_VAL\_OOK|Specifies that the digital modulation type is on-off keying (OOK).|
|NIRFSG\_VAL\_PSK|Specifies that the digital modulation type is phase-shift keying (PSK).|
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_PRBS\_ORDER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150039|ViInt32|R/W|None|None|
## **Description**
Specifies the order of pseudorandom bit sequence (PRBS) internally generated by hardware and used as the message signal in digital modulation.

**Default Value:** 16

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_PRBS\_SEED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150040|ViInt32|R/W|None|None|
## **Description**
Specifies the seed of the internally generated pseudorandom bit sequence (PRBS).

**Default Value:** 1

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_SYMBOL\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150037|ViReal64|R/W|None|None|
## **Description**
Specifies the symbol rate of the bit stream for digital modulation.

**Units**: hertz (Hz)

**Default Value:** 1 kHz

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
# **NIRFSG\_ATTR\_DIGITAL\_MODULATION\_WAVEFORM\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150038|ViInt32|R/W|None|None|
## **Description**
Specifies the type of waveform to use as the message signal in digital modulation. 

**Defined Values:**

|NIRFSG\_VAL\_PRBS|Specifies that the digital modulation waveform type is pseudorandom bit sequence (PRBS).|
| :- | :- |
|NIRFSG\_VAL\_USER\_DEFINED|Specifies that the digital modulation waveform type is user defined. To specify the user-defined waveform, call the [niRFSG_ConfigureDigitalModulationUserDefinedWaveform](#chmtopic16) function.|
**Default Value:** NIRFSG\_VAL\_PRBS

**Supported Devices:** PXI/PXIe-5650/5651/5652 

**Related Topics**

Modulation Schemes
