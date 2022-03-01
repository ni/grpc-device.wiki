# Advanced Attributes
  - [**Advanced**](#Advanced)
    - [**RFMXINSTR\_ATTR\_PREAMP\_ENABLED**](#RFMXINSTR_ATTR_PREAMP_ENABLED)
    - [**RFMXINSTR\_ATTR\_CHANNEL\_COUPLING**](#RFMXINSTR_ATTR_CHANNEL_COUPLING)
    - [**RFMXINSTR\_ATTR\_DOWNCONVERTER\_PRESELECTOR\_ENABLED**](#RFMXINSTR_ATTR_DOWNCONVERTER_PRESELECTOR_ENABLED)
    - [**RFMXINSTR\_ATTR\_MIXER\_LEVEL**](#RFMXINSTR_ATTR_MIXER_LEVEL)
    - [**RFMXINSTR\_ATTR\_MIXER\_LEVEL\_OFFSET**](#RFMXINSTR_ATTR_MIXER_LEVEL_OFFSET)
    - [**RFMXINSTR\_ATTR\_RF\_ATTENUATION\_STEP\_SIZE**](#RFMXINSTR_ATTR_RF_ATTENUATION_STEP_SIZE)
    - [**RFMXINSTR\_ATTR\_OSP\_DELAY\_ENABLED**](#RFMXINSTR_ATTR_OSP_DELAY_ENABLED)
    - [**RFMXINSTR\_ATTR\_PHASE\_OFFSET**](#RFMXINSTR_ATTR_PHASE_OFFSET)
    - [**RFMXINSTR\_ATTR\_FFT\_WIDTH**](#RFMXINSTR_ATTR_FFT_WIDTH)
    - [**RFMXINSTR\_ATTR\_CLEANER\_SPECTRUM**](#RFMXINSTR_ATTR_CLEANER_SPECTRUM)
    - [**RFMXINSTR\_ATTR\_IF\_OUTPUT\_POWER\_LEVEL\_OFFSET**](#RFMXINSTR_ATTR_IF_OUTPUT_POWER_LEVEL_OFFSET)
    - [**RFMXINSTR\_ATTR\_DIGITIZER\_DITHER\_ENABLED**](#RFMXINSTR_ATTR_DIGITIZER_DITHER_ENABLED)
    - [**RFMXINSTR\_ATTR\_IF\_FILTER\_BANDWIDTH**](#RFMXINSTR_ATTR_IF_FILTER_BANDWIDTH)
    - [**RFMXINSTR\_ATTR\_FREQUENCY\_SETTLING\_UNITS**](#RFMXINSTR_ATTR_FREQUENCY_SETTLING_UNITS)
    - [**RFMXINSTR\_ATTR\_FREQUENCY\_SETTLING**](#RFMXINSTR_ATTR_FREQUENCY_SETTLING)
    - [**RFMXINSTR\_ATTR\_RF\_HIGHPASS\_FILTER\_FREQUENCY**](#RFMXINSTR_ATTR_RF_HIGHPASS_FILTER_FREQUENCY)
    - [**RFMXINSTR\_ATTR\_SUBSPAN\_OVERLAP**](#RFMXINSTR_ATTR_SUBSPAN_OVERLAP)
    - [**RFMXINSTR\_ATTR\_DOWNCONVERTER\_GAIN**](#RFMXINSTR_ATTR_DOWNCONVERTER_GAIN)
    - [**RFMXINSTR\_ATTR\_AMPLITUDE\_SETTLING**](#RFMXINSTR_ATTR_AMPLITUDE_SETTLING)
    - [**RFMXINSTR\_ATTR\_OVERFLOW\_ERROR\_REPORTING**](#RFMXINSTR_ATTR_OVERFLOW_ERROR_REPORTING)
    - [**RFMXINSTR\_ATTR\_COMMON\_MODE\_LEVEL**](#RFMXINSTR_ATTR_COMMON_MODE_LEVEL)
    - [**RFMXINSTR\_ATTR\_SMU\_RESOURCE\_NAME**](#RFMXINSTR_ATTR_SMU_RESOURCE_NAME)
    - [**RFMXINSTR\_ATTR\_SMU\_CHANNEL**](#RFMXINSTR_ATTR_SMU_CHANNEL)
    - [**RFMXINSTR\_ATTR\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH**](#RFMXINSTR_ATTR_OPTIMIZE_PATH_FOR_SIGNAL_BANDWIDTH)
    - [**RFMXINSTR\_ATTR\_INPUT\_ISOLATION\_ENABLED**](#RFMXINSTR_ATTR_INPUT_ISOLATION_ENABLED)
    - [**RFMXINSTR\_ATTR\_THERMAL\_CORRECTION\_HEADROOM\_RANGE**](#RFMXINSTR_ATTR_THERMAL_CORRECTION_HEADROOM_RANGE)
    - [**RFMXINSTR\_ATTR\_TEMPERATURE\_READ\_INTERVAL**](#RFMXINSTR_ATTR_TEMPERATURE_READ_INTERVAL)
    - [**RFMXINSTR\_ATTR\_THERMAL\_CORRECTION\_TEMPERATURE\_RESOLUTION**](#RFMXINSTR_ATTR_THERMAL_CORRECTION_TEMPERATURE_RESOLUTION)
    - [**Self Calibration**](#Self-Calibration)
      - [**RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK**](#RFMXINSTR_ATTR_SELF_CALIBRATION_VALIDITY_CHECK)
      - [**RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_TIME\_INTERVAL**](#RFMXINSTR_ATTR_SELF_CALIBRATION_VALIDITY_CHECK_TIME_INTERVAL)
# Advanced

# **RFMXINSTR\_ATTR\_PREAMP\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether the RF preamplifier is enabled in the system.<br><br>PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841: If you set this attribute to Automatic, RFmx selects the preamplifier state based on the value of the Reference Level attribute and the center frequency. For PXIe-5830/5831/5832, the value is not coerced. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value for PXIe-5644/5645/5646 and PXIe-5830/5831/5832/5840/5841 is Automatic, else the default value is Disabled.<br><br>Get Function: RFmxInstr\_GetPreampEnabled<br>Set Function: RFmxInstr\_SetPreampEnabled|
|**Values:**||

|RFMXINSTR\_VAL\_PREAMP\_DISABLED (0)|Disables the RF preamplifier. Supported Devices: PXIe-5663/5663E/5665/5668 |
| :- | :- |
|RFMXINSTR\_VAL\_PREAMP\_ENABLED (1)|Enables the RF preamplifier when it is in the signal path and disables it when it is not in the signal path. Only devices with an RF preamplifier on the downconverter and an RF preselector support this option. Use the RFMXINSTR\_ATTR\_RF\_PREAMP\_PRESENT attribute to determine whether the downconverter has a preamplifier. Supported Devices: PXIe-5663/5663E/5665/5668 |
|RFMXINSTR\_VAL\_PREAMP\_AUTOMATIC (3)|Automatically enables the RF preamplifier based on the value of the reference level. Supported Devices: PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841 |


# **RFMXINSTR\_ATTR\_CHANNEL\_COUPLING**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether the RF IN connector is AC- or DC-coupled on the downconverter.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>NoteÂ Â For the PXIe-5665/5668, this attribute must be set to AC Coupled when the DC block is present, and set to DC Coupled when the DC block is not present to ensure device specifications are met and proper calibration data is used. For more information about removing or attaching the DC block, refer to the PXIe-5665 Theory of Operation or the PXIe-5668 Theory of Operation topics in the NI RF Vector Signal Analyzers Help. <br><br><br>The default value is RFMXINSTR\_VAL\_CHANNEL\_COUPLING\_AC\_COUPLED. <br><br>Valid valuesPXIe-5665 (3.6 GHz): AC Coupled DC CoupledPXIe-5665 (14 GHz): AC Coupled, DC CoupledPXIe-5668: AC Coupled<br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxInstr\_GetChannelCoupling<br>Set Function: RFmxInstr\_SetChannelCoupling|
|**Values:**||

|RFMXINSTR\_VAL\_CHANNEL\_COUPLING\_AC\_COUPLED (0)|Specifies that the RF input channel is AC-coupled. For low frequencies ((10 MHz), accuracy decreases because RFmxInstr does not calibrate the configuration. |
| :- | :- |
|RFMXINSTR\_VAL\_CHANNEL\_COUPLING\_DC\_COUPLED (1)|Specifies that the RF input channel is DC-coupled. RFmx enforces a minimum RF attenuation for device protection. |


# **RFMXINSTR\_ATTR\_DOWNCONVERTER\_PRESELECTOR\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether the tunable preselector is enabled on the downconverter.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is RFMXINSTR\_VAL\_DOWNCONVERTER\_PRESELECTOR\_DISABLED. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetDownconverterPreselectorEnabled<br>Set Function: RFmxInstr\_SetDownconverterPreselectorEnabled|
|**Values:**||

|RFMXINSTR\_VAL\_DOWNCONVERTER\_PRESELECTOR\_DISABLED (0)|Disables the preselector. |
| :- | :- |
|RFMXINSTR\_VAL\_DOWNCONVERTER\_PRESELECTOR\_ENABLED (1)|The preselector is automatically enabled when it is in the signal path and is automatically disabled when it is not in the signal path. Use the RFMXINSTR\_ATTR\_PRESELECTOR\_PRESENT attribute to determine if the downconverter has a preselector. |


# **RFMXINSTR\_ATTR\_MIXER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the mixer level. This value is expressed in dBm.<br><br>The mixer level represents the attenuation value to apply to the input RF signal as it reaches the first mixer in the signal chain. If you do not set this attribute, RFmx automatically selects an optimal mixer level value based on the reference level.<br><br>If you set the RFMXINSTR\_ATTR\_MIXER\_LEVEL and RFMXINSTR\_ATTR\_MIXER\_LEVEL\_OFFSET attributes at the same time, RFmx returns an error.<br><br>This attribute is read-only for PXIe-5663/5663E devices. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Default valuesPXIe-5665/5668-10All other devices N/A<br><br>The valid values for this attribute depend on your device configuration.<br><br>Supported devices: PXIe-5663/5663E/5665/5668<br><br>Get Function: RFmxInstr\_GetMixerLevel<br>Set Function: RFmxInstr\_SetMixerLevel|

# **RFMXINSTR\_ATTR\_MIXER\_LEVEL\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the number of dB by which to adjust the device mixer level.<br><br>Specifying a positive value for this attribute configures the device for moderate distortion and low noise, and specifying a negative value results in low distortion and higher noise. You cannot set the RFMXINSTR\_ATTR\_MIXER\_LEVEL\_OFFSET and RFMXINSTR\_ATTR\_MIXER\_LEVEL attributes at the same time.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0. The default value specifies device settings that are the best compromise between distortion and noise. <br><br>Supported devices: PXIe-5663/5663E/5665/5668<br><br>Get Function: RFmxInstr\_GetMixerLevelOffset<br>Set Function: RFmxInstr\_SetMixerLevelOffset|

# **RFMXINSTR\_ATTR\_RF\_ATTENUATION\_STEP\_SIZE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the step size for the RF attenuation level. This value is expressed in dB. The actual RF attenuation is coerced up to the next highest multiple of the specified step size. If the mechanical attenuators are not available to implement the coerced RF attenuation, the solid state attenuators are used.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Default values: PXIe-5601/5663/5663E0.0PXIe-5603/5665 (3.6 GHz)1.0PXIe-5605/5665 (14 GHz), PXIe-5606/56685.0<br><br>Valid values: PXIe-5601/5663/5663E0.0 to 93.0, continuousPXIe-5603/5665 (3.6 GHz)1.0 to 74.0, in 1 dB stepsPXIe-5605/5665 (14 GHz) (low band), PXIe-5606/5668 (low band)1.0 to 106.0, in 1 dB stepsPXIe-5605/5665 (14 GHz) (high band), PXIe-5606/5668 (high band)5.0 to 75.0, in 5 dB steps<br><br>Supported devices: PXIe-5663, PXIe-5665, PXIe-5668<br><br>Get Function: RFmxInstr\_GetRFAttenuationStepSize<br>Set Function: RFmxInstr\_SetRFAttenuationStepSize|

# **RFMXINSTR\_ATTR\_OSP\_DELAY\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether to enable the digitizer OSP block to delay Reference Triggers, along with the data samples, moving through the OSP block.<br><br>If you set this attribute to Disabled, the Reference Triggers bypass the OSP block and are processed immediately. <br><br>Enabling this attribute requires the following equipment configurations:All digitizers being used must be the same model and hardware revision. All digitizers must use the same firmware. All digitizers must be configured with the same I/Q rate. All devices must use the same signal path. <br><br>For more information about the digitizer OSP block and Reference Triggers, refer to the following topics in the NI High-Speed Digitizers Help: PXIe-5622 Onboard Signal Processing (OSP)PXIe-5142 Onboard Signal Processing (OSP)PXIe-5622 Trigger SourcesPXI-5142 Trigger SourcesPXIe-5622 Block DiagramPXI-5142 Trigger Sources<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is RFMXINSTR\_VAL\_OSP\_DELAY\_ENABLED. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetOSPDelayEnabled<br>Set Function: RFmxInstr\_SetOSPDelayEnabled|
|**Values:**||

|RFMXINSTR\_VAL\_OSP\_DELAY\_DISABLED (0)|Disables the attribute. |
| :- | :- |
|RFMXINSTR\_VAL\_OSP\_DELAY\_ENABLED (1)|Enables the attribute. |


# **RFMXINSTR\_ATTR\_PHASE\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the offset to apply to the initial I and Q phases.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0.<br><br>Valid values are â€“180 degrees to 180 degrees, inclusive.<br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetPhaseOffset<br>Set Function: RFmxInstr\_SetPhaseOffset|

# **RFMXINSTR\_ATTR\_FFT\_WIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the FFT width of the device. The FFT width is the effective bandwidth of the signal path during each signal acquisition.<br><br>The lower limit for all devices that support setting the RFMXINSTR\_ATTR\_FFT\_WIDTH attribute is 7.325 kHz.<br><br>PXIe-5663/5663E: The FFT width upper limit for the PXIe-5663/5663E depends on the RF frequency and on the module revision of the PXIe-5601. For more information about determining which revision of the PXIe-5601 RF downconverter you have installed, refer to the Identifying Module Revision topic in the NI RF Vector Signal Analyzers Help. The maximum FFT width for your device is constrained to 50 MHz or 25 MHz, depending on the digitizer option you purchased. You can use the RFMXINSTR\_ATTR\_FFT\_WIDTH attribute with in-band retuning. For more information about in-band retuning, refer to the Downconverter Center Frequency attribute. <br><br>RFmx treats the device instantaneous bandwidth as the effective real-time bandwidth of the signal path. The span specifies the frequency range of the computed spectrum. A signal analyzer can acquire a bandwidth only within the device instantaneous bandwidth. If the span you choose is greater than the device instantaneous bandwidth, RFmx obtains multiple acquisitions and combines them into a single spectrum. By specifying the FFT width, you can control the specific bandwidth obtained in each signal acquisition. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Supported devices: PXIe-5663/5663E/5665, PXIe-5668<br><br>Get Function: RFmxInstr\_GetFFTWidth<br>Set Function: RFmxInstr\_SetFFTWidth|

# **RFMXINSTR\_ATTR\_CLEANER\_SPECTRUM**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies how to obtain the lowest noise floor or faster measurement speed.<br><br>Some measurements, such as Spurious Emissions enable the RFMXINSTR\_ATTR\_CLEANER\_SPECTRUM attribute by default. You can speed up those measurements by disabling the RFMXINSTR\_ATTR\_CLEANER\_SPECTRUM attribute. You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>PXIe-5665 Sets the FFT Width attribute to take narrower bandwidth acquisitions and avoid digitizer spurs. Uses IF filters to reduce the noise floor for frequencies below 80 MHz. <br><br>PXIe-5644/5645/5646, PXIe-5840/5841 Returns the best possible spectrum. <br><br>PXIe-5668 Returns the best possible spectrum. To provide the best spectrum measurement, the acquisition is reduced to 100 MHz segments for any center frequency. <br><br>Other devices This attribute is ignored. <br><br><br>The default value is RFMXINSTR\_VAL\_CLEANER\_SPECTRUM\_DISABLED. <br><br>Supported devices: PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5840/5841<br><br>Get Function: RFmxInstr\_GetCleanerSpectrum<br>Set Function: RFmxInstr\_SetCleanerSpectrum|
|**Values:**||

|RFMXINSTR\_VAL\_CLEANER\_SPECTRUM\_DISABLED (0)|Disable this attribute to get faster measurement speed. |
| :- | :- |
|RFMXINSTR\_VAL\_CLEANER\_SPECTRUM\_ENABLED (1)|Enable this attribute to get the lowest noise floor and avoid digitizer spurs. |


# **RFMXINSTR\_ATTR\_IF\_OUTPUT\_POWER\_LEVEL\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the power offset by which to adjust the default IF output power level. This value is expressed in dB.<br><br>This attribute does not depend on absolute IF output power levels; therefore, you can use this attribute to adjust the IF output power level on all RFmx-supported devices without knowing the exact default value. Use this attribute to increase or decrease the nominal output level to achieve better measurement results.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0.<br><br>Supported devices: PXIe-5663/5663E/5665, PXIe-5668<br><br>Get Function: RFmxInstr\_GetIFOutputPowerLevelOffset<br>Set Function: RFmxInstr\_SetIFOutputPowerLevelOffset|

# **RFMXINSTR\_ATTR\_DIGITIZER\_DITHER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether dithering is enabled on the digitizer.<br><br>Dithering adds band-limited noise in the analog signal path to help reduce the quantization effects of the ADC and improve spectral performance. On the PXIe-5622, this out-of-band noise is added at low frequencies of up to approximately 12 MHz.<br><br>PXIe-5663/5663E/5665: When you enable dithering, the maximum signal level is reduced by up to 3 dB. This signal level reduction is accounted for in the nominal input ranges of the PXIe-5622. Therefore, you can overrange the input by up to 3 dB with dither disabled. For example, the +4 dBm input range can handle signal levels up to +7 dBm with dither disabled. <br><br>For wider bandwidth acquisitions, such as 40 MHz, disable dithering to eliminate residual leakage of the dither signal into the lower frequencies of the IF passband, which starts at 12.5 MHz and ends at 62.5 MHz. This leakage can slightly raise the noise floor in the lower frequencies, thus degrading the performance in high-sensitivity applications. When performing spectral measurements, this leakage can also appear as a wide, low-amplitude signal near the 12.5 MHz and 62.5 MHz frequencies. The width and amplitude of the signal depends on your resolution bandwidth and the type of time-domain window you apply to your FFT.<br><br>PXIe-5668: When you enable dithering, the maximum signal level is reduced by up to 2 dB. For the PXIe-5624, the maximum input power with dither off is 8 dBm and the maximum input power level with dither on is 6 dBm. When acquiring an 800 MHz bandwidth signal, the I/Q data contains the dither even if the dither signal is not in the displayed spectrum. The dither can affect actions like power level triggering.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.For PXIe-5820/5830/5831/5832/5840/5841, only Enabled is supported.<br><br>Note For the PXIe-5668, disabling dithering can negatively affect absolute amplitude accuracy. <br><br><br>The default value is RFMXINSTR\_VAL\_DIGITIZER\_DITHER\_ENABLED. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetDigitizerDitherEnabled<br>Set Function: RFmxInstr\_SetDigitizerDitherEnabled|
|**Values:**||

|RFMXINSTR\_VAL\_DIGITIZER\_DITHER\_DISABLED (0)|Disables the attribute. |
| :- | :- |
|RFMXINSTR\_VAL\_DIGITIZER\_DITHER\_ENABLED (1)|Enables the attribute. |


# **RFMXINSTR\_ATTR\_IF\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the IF filter path bandwidth for your device configuration.<br><br>RFmx chooses an appropriate IF filter as default IF Filter based on measurement configuration, center frequency, cleaner spectrum and downconverter preselector.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Note For composite devices, such as the PXIe-5665/5668, the IF filter path bandwidth includes all IF filters across the component modules of a composite device. <br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxInstr\_GetIFFilterBandwidth<br>Set Function: RFmxInstr\_SetIFFilterBandwidth|

# **RFMXINSTR\_ATTR\_FREQUENCY\_SETTLING\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies the delay duration units and interpretation for LO settling.<br><br>Specify the actual settling value using the Frequency Settling attribute. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Note The Frequency Settling Units attribute is not supported if you are using an external LO. <br><br><br>The default value is RFMXINSTR\_VAL\_FREQUENCY\_SETTLING\_UNITS\_PPM. <br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetFrequencySettlingUnits<br>Set Function: RFmxInstr\_SetFrequencySettlingUnits|
|**Values:**||

|RFMXINSTR\_VAL\_FREQUENCY\_SETTLING\_UNITS\_PPM (0)|Specifies the frequency settling in parts per million (ppm). |
| :- | :- |
|RFMXINSTR\_VAL\_FREQUENCY\_SETTLING\_UNITS\_SECONDS\_AFTER\_LOCK (1)|Specifies the frequency settling in time after lock (seconds). |
|RFMXINSTR\_VAL\_FREQUENCY\_SETTLING\_UNITS\_SECONDS\_AFTER\_IO (2)|Specifies the frequency settling in time after I/O (seconds). |


# **RFMXINSTR\_ATTR\_FREQUENCY\_SETTLING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the value used for LO frequency settling.<br><br>Specify the units and interpretation for this scalar value using the Frequency Settling Units attribute. <br><br>Valid values<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Frequency Settling Units Attribute Value PXIe-5663/5663E PXIe-5665/5668 PXIe-5644/5645/5646 PXIe-5830/5831/5832/5840/5841, PXIe-5831 with PXIe-5653 (using PXIe-3622 LO), PXIe-5832 with PXIe-5653 (using PXIe-3623 LO) PXIe-5831 with PXIe-5653 (using PXIe-5653 LO) and PXIe-5832 with PXIe-5653 (using PXIe-5653 LO) PXIe-5840 with PXIe-5653 (using internal LO) PXIe-5840 with PXIe-5653 (using PXIe-5653 LO) <br><br>Seconds After Lock 2 Âµs to 80 ms, resolution of approximately 2 Âµs 4 Âµs to 80 ms, resolution of approximately 4 Âµs 1 Âµs to 65 ms, resolution of 1 Âµs 1 Âµs to 10s, resolution of 1 Âµs 4 Âµs to 80 ms, resolution of approximately 4 Âµs 1 Âµs to 10s, resolution of 1 Âµs 4 Âµs to 80 ms, resolution of approximately 4 Âµs <br><br>Seconds After I/O 0 Âµs to 80 ms, resolution of 1 Âµs 0 Âµs to 80 ms, resolution of 1 Âµs 1 Âµs to 65 ms, resolution of 1 Âµs 0 Âµs to 10s, resolution of 1 Âµs 0 Âµs to 80 ms, resolution of 1 Âµs 0 Âµs to 10s, resolution of 1 Âµs 0 Âµs to 80 ms, resolution of 1 Âµs <br><br>PPM 1.0, 0.1, 0.01 1.0, 0.1, 0.01, 0.001 1.0, 0.1, 0.01 1.0 to 0.01 1.0 to 0.01 1.0 to 0.01 1.0 to 0.001 <br><br><br>Note This attribute is not supported if you are using an external LO. <br><br><br>The default value is 0.1.<br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetFrequencySettling<br>Set Function: RFmxInstr\_SetFrequencySettling|

# **RFMXINSTR\_ATTR\_RF\_HIGHPASS\_FILTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the maximum corner frequency of the high pass filter in the RF signal path. The device uses the highest frequency high-pass filter option below or equal to the value you specify and returns a coerced value. Specifying a value of 0 disables high pass filtering silly. For multispan acquisitions, the device uses the appropriate filter for each subspan during acquisition, depending on the details of your application and the value you specify. In multispan acquisition spectrum applications, this attribute returns the value you specified rather than a coerced value if multiple high-pass filters are used during the acquisition.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0.<br><br>The valid values range from 0 to 26.5.<br><br>Supported devices: PXIe-5668<br><br>Get Function: RFmxInstr\_GetRFHighpassFilterFrequency<br>Set Function: RFmxInstr\_SetRFHighpassFilterFrequency|

# **RFMXINSTR\_ATTR\_SUBSPAN\_OVERLAP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the amount of overlap between consecutive subspans in a multispan spectrum acquisition. Overlapping subspans can reduce the power level of spurs in the acquired data. The value you specify determines the amount of shift as a percentage of subspan width.<br><br>Specifying a value of 0 disables subspan overlap. In this case, RFmx uses either a single-span acquisition or a multispan acquisition without overlap, depending on the frequency range requested and the current device settings. <br><br>Specifying a value greater than 0 causes RFmx to use a multispan acquisition with the specified overlap even in situations in which it would normally use a single-span acquisition. RFmx acquires data within the overlapped percentage and uses the minimum of the acquired values. RFmx may apply further shifts to the specified value to accommodate fixed-frequency edges of components such as preselectors.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0.<br><br>Valid values PXIe-5820/5830/5831/5832/5840/5841: 0 <br>PXIe-5665/5668: 0 to 100 <br><br>Supported devices: PXIe-5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetSubSpanOverlap<br>Set Function: RFmxInstr\_SetSubSpanOverlap|

# **RFMXINSTR\_ATTR\_DOWNCONVERTER\_GAIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxInstr\_GetAttributeF64|
|**Description:**|Returns the net signal gain for the device at the current RFmx settings and temperature. RFmx scales the acquired I/Q and spectrum data from the digitizer using the value of this attribute.<br><br>For a vector signal analyzer (VSA), the system is defined as the RF downconverter for all interfaces between the RF IN connector on the RF downconverter front panel and the IF IN connector on the digitizer front panel. For a spectrum monitoring receiver, the system is defined as the RF preselector, RF downconverter, and IF conditioning modules including all interfaces between the RF IN connector on the RF preselector module front panel and the IF IN connector on the digitizer front panel. This attribute is not supported on a MIMO session.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is N/A.<br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetDownconverterGain|

# **RFMXINSTR\_ATTR\_AMPLITUDE\_SETTLING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the amplitude settling accuracy value. This value is expressed in decibels. RFmx waits until the RF power attains the specified accuracy level after calling the RFmx Initiate function.<br><br>Any specified amplitude settling value that is above the acceptable minimum value is coerced down to the closest valid value.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Supported Devices: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetAmplitudeSettling<br>Set Function: RFmxInstr\_SetAmplitudeSettling|

# **RFMXINSTR\_ATTR\_OVERFLOW\_ERROR\_REPORTING**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Configures error reporting for ADC and overflows occurred during onboard signal processing. Overflows lead to clipping of the waveform.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is RFMXINSTR\_VAL\_OVERFLOW\_ERROR\_REPORTING\_WARNING.<br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetOverflowErrorReporting<br>Set Function: RFmxInstr\_SetOverflowErrorReporting|
|**Values:**||

|RFMXINSTR\_VAL\_OVERFLOW\_ERROR\_REPORTING\_WARNING (0)|RFmx returns a warning when an ADC or an onboard signal processing (OSP) overflow occurs. |
| :- | :- |
|RFMXINSTR\_VAL\_OVERFLOW\_ERROR\_REPORTING\_DISABLED (1)|RFmx does not return an error or a warning when an ADC or OSP overflow occurs. |


# **RFMXINSTR\_ATTR\_COMMON\_MODE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the common-mode level presented at each differential input terminal. The common-mode level shifts both positive and negative terminals in the same direction. This must match the common-mode level of the device under test (DUT). This value is expressed in Volts.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 0.<br><br>Supported devices: PXIe-5820<br><br>Get Function: RFmxInstr\_GetCommonModeLevel<br>Set Function: RFmxInstr\_SetCommonModeLevel|

# **RFMXINSTR\_ATTR\_SMU\_RESOURCE\_NAME**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeString<br>RFmxInstr\_GetAttributeString|
|**Description:**|Specifies the resource name assigned by Measurement and Automation Explorer (MAX) for NI Source Measure Units (SMU) which is used as the noise source power supply for Noise Figure (NF) measurement, for example, PXI1Slot3, where PXI1Slot3 is an instrument resource name. RFMXINSTR\_ATTR\_SMU\_RESOURCE\_NAME can also be a logical IVI name.<br><br><br><br>Supported devices: PXIe-4138, PXIe-4139, PXIe-4139 (40 W), and PXIe-4143 SMUs.<br><br>Get Function: RFmxInstr\_GetSMUResourceName<br>Set Function: RFmxInstr\_SetSMUResourceName|

# **RFMXINSTR\_ATTR\_SMU\_CHANNEL**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeString<br>RFmxInstr\_GetAttributeString|
|**Description:**|Specifies the output channel to be used for noise figure (NF) measurement in RFmx.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxInstr\_GetSMUChannel<br>Set Function: RFmxInstr\_SetSMUChannel|

# **RFMXINSTR\_ATTR\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Optimizes RF path for the signal bandwidth that is centered on the IQ carrier frequency.<br><br>You can disable this attribute to avoid changes to the RF path when changing the signal bandwidth. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is RFMXINSTR\_VAL\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH\_AUTOMATIC. <br><br>Supported devices: PXIe-5830/5831/5832/5841<br><br>Get Function: RFmxInstr\_GetOptimizePathForSignalBandwidth<br>Set Function: RFmxInstr\_SetOptimizePathForSignalBandwidth|
|**Values:**||

|RFMXINSTR\_VAL\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH\_DISABLED (0)|Disables the optimized path for signal bandwidth. |
| :- | :- |
|RFMXINSTR\_VAL\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH\_ENABLED (1)|Enables the optimized path for signal bandwidth. |
|RFMXINSTR\_VAL\_OPTIMIZE\_PATH\_FOR\_SIGNAL\_BANDWIDTH\_AUTOMATIC (2)|Automatically enables the optimized path based on other configurations. |


# **RFMXINSTR\_ATTR\_INPUT\_ISOLATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether input isolation is enabled.<br><br>Enabling this attribute isolates the input signal at the RF IN connector on the RF downconverter from the rest of the RF downconverter signal path. Disabling this attribute reintegrates the input signal into the RF downconverter signal path. If you enable input isolation for your device, the device impedance is changed from the characteristic 50-ohm impedance. A change in the device impedance may increase the VSWR value higher than the device specifications. <br><br>For PXIe-5830/5831/5832, input isolation is supported for all available ports for your hardware configuration. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is RFMXINSTR\_VAL\_INPUT\_ISOLATION\_DISABLED. <br><br>Supported devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetInputIsolationEnabled<br>Set Function: RFmxInstr\_SetInputIsolationEnabled|
|**Values:**||

|RFMXINSTR\_VAL\_INPUT\_ISOLATION\_DISABLED (0)|Indicates that the attribute is disabled. |
| :- | :- |
|RFMXINSTR\_VAL\_INPUT\_ISOLATION\_ENABLED (1)|Indicates that the attribute is enabled. |


# **RFMXINSTR\_ATTR\_THERMAL\_CORRECTION\_HEADROOM\_RANGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the expected thermal operating range of the instrument from the self-calibration temperature returned from the RFMXINSTR\_ATTR\_DEVICE\_TEMPERATURE attribute. This value is expressed in degree Celsius.<br><br>For example, if this attribute is set to 5.0, and the device is self-calibrated at 35 degrees Celsius, then you can expect to run the device from 30 degrees Celsius to 40 degrees Celsius with corrected accuracy and no overflows. Setting this attribute with a smaller value can result in improved dynamic range, but you must ensure thermal stability while the instrument is running. Operating the instrument outside of the specified range may cause degraded performance and ADC or DSP overflows. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Default valuePXIe-5830/5831/58325PXIe-5840/584110 <br><br>Supported devices: PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetThermalCorrectionHeadroomRange<br>Set Function: RFmxInstr\_SetThermalCorrectionHeadroomRange|

# **RFMXINSTR\_ATTR\_TEMPERATURE\_READ\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the minimum time difference between temperature sensor readings. This value is expressed in seconds.<br><br>When you call the RFmx Initiate function, RFmx checks if the amount of time specified by this attribute has elapsed before reading the hardware temperature. RFmx ignores Temperature Read Interval attribute if you read the Downconverter Gain attribute. <br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>The default value is 30 seconds. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetTemperatureReadInterval<br>Set Function: RFmxInstr\_SetTemperatureReadInterval|

# **RFMXINSTR\_ATTR\_THERMAL\_CORRECTION\_TEMPERATURE\_RESOLUTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the temperature change required before RFmx recalculates the thermal correction settings when entering the running state. This value is expressed in degree Celsius.<br><br>You do not need to use a selector string if you want to configure this attribute for all signal instances. Specify the signal name in the selector string if you want to configure or read that signal instance. Refer to the Selector Strings topic for information about the string syntax.<br><br>Default valuePXIe-5830/5831/58320.2PXIe-5840/58411.0 <br><br>Supported devices: PXIe-5830/5831/5832/5840/5841<br><br>Get Function: RFmxInstr\_GetThermalCorrectionTemperatureResolution<br>Set Function: RFmxInstr\_SetThermalCorrectionTemperatureResolution|

# Self Calibration

# **RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeI32<br>RFmxInstr\_GetAttributeI32|
|**Description:**|Specifies whether RFmx validates the self-calibration data.<br><br>You can specify the time interval required to perform the check using the RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_TIME\_INTERVAL attribute. <br><br>NI recommends to perform self-calibration using the RFmxInstr\_SelfCalibrate function when RFmx reports an invalid self-calibration data warning. RFmx does not consider self-calibration range data during self calibration validity check.<br><br>The default value is RFMXINSTR\_VAL\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_OFF. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, PXIe-5820/5830/5840/5841<br><br>Get Function: RFmxInstr\_GetSelfCalibrationValidityCheck<br>Set Function: RFmxInstr\_SetSelfCalibrationValidityCheck|
|**Values:**||

|RFMXINSTR\_VAL\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_OFF (0)|Indicates that RFmx does not check whether device self-calibration data is valid. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_ENABLED (1)|Indicates that RFmx checks whether device self-calibration data is valid and reports a warning from the RFmx Commit and RFmx Initiate functions when the data is invalid. |


# **RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxInstr\_SetAttributeF64<br>RFmxInstr\_GetAttributeF64|
|**Description:**|Specifies the minimum time between two self calibration validity checks. This value is expressed in seconds.<br><br>When you call RFmx Commit or Initiate functions by enabling the RFMXINSTR\_ATTR\_SELF\_CALIBRATION\_VALIDITY\_CHECK attribute, RFmx checks if the amount of time specified by the Self Calibration Validity Check Time Interval attribute has elapsed before validating the calibration data.<br><br>The default value is 30 seconds. <br><br>Supported devices: PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, PXIe-5820/5830/5840/5841<br><br>Get Function: RFmxInstr\_GetSelfCalibrationValidityCheckTimeInterval<br>Set Function: RFmxInstr\_SetSelfCalibrationValidityCheckTimeInterval|
