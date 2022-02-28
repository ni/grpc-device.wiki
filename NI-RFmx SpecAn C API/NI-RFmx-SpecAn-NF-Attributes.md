# NF Attributes
  - [**RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_NF_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_NF\_DUT\_TYPE**](#RFMXSPECAN_ATTR_NF_DUT_TYPE)
  - [**Frequency Converter**](#nf-frequency-converter)
    - [**RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_LO\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_FREQUENCY_CONVERTER_LO_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT**](#RFMXSPECAN_ATTR_NF_FREQUENCY_CONVERTER_FREQUENCY_CONTEXT)
    - [**RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_SIDEBAND**](#RFMXSPECAN_ATTR_NF_FREQUENCY_CONVERTER_SIDEBAND)
    - [**RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_IMAGE\_REJECTION**](#RFMXSPECAN_ATTR_NF_FREQUENCY_CONVERTER_IMAGE_REJECTION)
  - [**RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST**](#RFMXSPECAN_ATTR_NF_FREQUENCY_LIST)
  - [**RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_BANDWIDTH**](#RFMXSPECAN_ATTR_NF_MEASUREMENT_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_NF_MEASUREMENT_INTERVAL)
  - [**Averaging**](#nf-averaging)
    - [**RFMXSPECAN\_ATTR\_NF\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_NF_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_NF\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_NF_AVERAGING_COUNT)
  - [**RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_SETUP\_ID**](#RFMXSPECAN_ATTR_NF_CALIBRATION_SETUP_ID)
  - [**External Preamp**](#nf-external-preamp)
    - [**RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_PRESENT**](#RFMXSPECAN_ATTR_NF_EXTERNAL_PREAMP_PRESENT)
    - [**RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_EXTERNAL_PREAMP_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_GAIN**](#RFMXSPECAN_ATTR_NF_EXTERNAL_PREAMP_GAIN)
  - [**Loss**](#nf-loss)
    - [**DUT Input**](#nf-dut-input)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_NF_DUT_INPUT_LOSS_COMPENSATION_ENABLED)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_DUT_INPUT_LOSS_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS**](#RFMXSPECAN_ATTR_NF_DUT_INPUT_LOSS)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_DUT_INPUT_LOSS_TEMPERATURE)
    - [**DUT Output**](#nf-dut-output)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_NF_DUT_OUTPUT_LOSS_COMPENSATION_ENABLED)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_DUT_OUTPUT_LOSS_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS**](#RFMXSPECAN_ATTR_NF_DUT_OUTPUT_LOSS)
      - [**RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_DUT_OUTPUT_LOSS_TEMPERATURE)
    - [**Calibration**](#nf-calibration)
      - [**RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_NF_CALIBRATION_LOSS_COMPENSATION_ENABLED)
      - [**RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_CALIBRATION_LOSS_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS**](#RFMXSPECAN_ATTR_NF_CALIBRATION_LOSS)
      - [**RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_CALIBRATION_LOSS_TEMPERATURE)
  - [**RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD**](#RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD)
  - [**Y Factor**](#nf-y-factor)
    - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_MODE**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_MODE)
    - [**Noise Source**](#nf-noise-source)
      - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_ENR_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_ENR)
      - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_COLD\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_COLD_TEMPERATURE)
      - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_OFF\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_OFF_TEMPERATURE)
      - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_SETTLING\_TIME**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_SETTLING_TIME)
      - [**Loss**](#nf-y-factor-loss)
        - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS_COMPENSATION_ENABLED)
        - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS_FREQUENCY)
        - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS)
        - [**RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS_TEMPERATURE)
  - [**Cold Source**](#nf-cold-source)
    - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_MODE**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_MODE)
    - [**Input Termination**](#input-termination)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_INPUT_TERMINATION_VSWR)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_INPUT_TERMINATION_VSWR_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_INPUT_TERMINATION_TEMPERATURE)
    - [**DUT**](#nf-dut)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_DUT_S_PARAMETERS_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S21**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_DUT_S21)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S12**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_DUT_S12)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S11**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_DUT_S11)
      - [**RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S22**](#RFMXSPECAN_ATTR_NF_COLD_SOURCE_DUT_S22)
  - [**RFMXSPECAN\_ATTR\_NF\_ADVANCED\_DEVICE\_TEMPERATURE\_TOLERANCE**](#RFMXSPECAN_ATTR_NF_ADVANCED_DEVICE_TEMPERATURE_TOLERANCE)
  - [**RFMXSPECAN\_ATTR\_NF\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_NF_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#nf-results)
    - [**DUT**](#nf-results-dut)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_NOISE\_FIGURE**](#RFMXSPECAN_ATTR_NF_RESULTS_DUT_NOISE_FIGURE)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_NOISE\_TEMPERATURE**](#RFMXSPECAN_ATTR_NF_RESULTS_DUT_NOISE_TEMPERATURE)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_GAIN**](#RFMXSPECAN_ATTR_NF_RESULTS_DUT_GAIN)
    - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_ANALYZER\_NOISE\_FIGURE**](#RFMXSPECAN_ATTR_NF_RESULTS_ANALYZER_NOISE_FIGURE)
    - [**Y Factor**](#nf-results-y-factor)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_MEASUREMENT\_Y\_FACTOR**](#RFMXSPECAN_ATTR_NF_RESULTS_MEASUREMENT_Y_FACTOR)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_CALIBRATION\_Y\_FACTOR**](#RFMXSPECAN_ATTR_NF_RESULTS_CALIBRATION_Y_FACTOR)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_Y\_FACTOR\_HOT\_POWER**](#RFMXSPECAN_ATTR_NF_RESULTS_Y_FACTOR_HOT_POWER)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_Y\_FACTOR\_COLD\_POWER**](#RFMXSPECAN_ATTR_NF_RESULTS_Y_FACTOR_COLD_POWER)
    - [**Cold Source**](#nf-results-cold-source)
      - [**RFMXSPECAN\_ATTR\_NF\_RESULTS\_COLD\_SOURCE\_POWER**](#RFMXSPECAN_ATTR_NF_RESULTS_COLD_SOURCE_POWER)
# **RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Enables the noise figure (NF) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_NFSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_NF\_DUT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the type of DUT.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_AMPLIFIER.<br><br>Get Function: RFmxSpecAn\_NFGetDUTType<br>Set Function: RFmxSpecAn\_NFSetDUTType|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_AMPLIFIER (0)|Specifies that the DUT only amplifies or attenuates the signal, and does not change the frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_DOWNCONVERTER (1)|Specifies that the DUT is a downconverter, that is, the IF frequency is the difference between the LO and RF frequencies. |
|RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_UPCONVERTER (2)|Specifies that the DUT is an upconverter, that is, the IF frequency is the sum of LO and RF frequencies. |

|||
| :- | :- |

# NF Frequency Converter

# **RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_LO\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the fixed LO frequency of the DUT when you set the RFMXSPECAN\_ATTR\_NF\_DUT\_TYPE attribute to either RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_DOWNCONVERTER or RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_UPCONVERTER. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxSpecAn\_NFGetFrequencyConverterLOFrequency<br>Set Function: RFmxSpecAn\_NFSetFrequencyConverterLOFrequency|

# **RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the context of the NF Frequency List attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT\_RF.<br><br>Get Function: RFmxSpecAn\_NFGetFrequencyConverterFrequencyContext<br>Set Function: RFmxSpecAn\_NFSetFrequencyConverterFrequencyContext|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT\_RF (0)|Specifies that the frequency context is RF. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT\_IF (1)|Specifies that the frequency context is IF. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the sideband when you set the RFMXSPECAN\_ATTR\_NF\_DUT\_TYPE attribute to either RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_DOWNCONVERTER or RFMXSPECAN\_VAL\_NF\_DUT\_TYPE\_UPCONVERTER, and the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT attribute to RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_FREQUENCY\_CONTEXT\_IF.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_SIDEBAND\_LSB.<br><br>Get Function: RFmxSpecAn\_NFGetFrequencyConverterSideband<br>Set Function: RFmxSpecAn\_NFSetFrequencyConverterSideband|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_SIDEBAND\_LSB (0)|When the frequency context is IF, out of the two possible input frequencies that gets translated to IF, the lower is treated as the RF (signal) frequency while the higher is treated as the image frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_FREQUENCY\_CONVERTER\_SIDEBAND\_USB (1)|When the frequency context is IF, out of the two possible input frequencies that gets translated to IF, the lower is treated as the image frequency while the higher is treated as the RF (signal) frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_CONVERTER\_IMAGE\_REJECTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the gain ratio of the DUT at the image frequency to that at the RF frequency. This value is expressed in dB. Refer to NF concept help for more details.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 999.99 dB.<br><br>Get Function: RFmxSpecAn\_NFGetFrequencyConverterImageRejection<br>Set Function: RFmxSpecAn\_NFSetFrequencyConverterImageRejection|

# **RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the list of frequencies at which the noise figure (NF) of the DUT is computed. This value is expressed in Hz.<br><br><br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetFrequencyList<br>Set Function: RFmxSpecAn\_NFSetFrequencyList|

# **RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the effective noise-bandwidth in which power measurements are performed for the noise figure (NF) measurement. This value is expressed in Hz.<br><br><br><br>The default value is 100 kHz.<br><br>Get Function: RFmxSpecAn\_NFGetMeasurementBandwidth<br>Set Function: RFmxSpecAn\_NFSetMeasurementBandwidth|

# **RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the duration for which the signals are acquired at each frequency which you specify in the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxSpecAn\_NFGetMeasurementInterval<br>Set Function: RFmxSpecAn\_NFSetMeasurementInterval|

# NF Averaging

# **RFMXSPECAN\_ATTR\_NF\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the noise figure (NF) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetAveragingEnabled<br>Set Function: RFmxSpecAn\_NFSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_TRUE (1)|The NF measurement uses the value of the RFMXSPECAN\_ATTR\_NF\_AVERAGING\_COUNT attribute as the number of acquisitions for each frequency which you specify in the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute, over which the NF measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_NF\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_NFGetAveragingCount<br>Set Function: RFmxSpecAn\_NFSetAveragingCount|

# **RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_SETUP\_ID**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeString<br>RFmxSpecAn\_GetAttributeString|
|**Description:**|Associates a unique string identifier with the hardware setup used to perform calibration for the NF measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty string.<br><br>Get Function: RFmxSpecAn\_NFGetCalibrationSetupId<br>Set Function: RFmxSpecAn\_NFSetCalibrationSetupId|

# NF External Preamp

# **RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_PRESENT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies if an external preamplifier is present in the signal path.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_EXTERNAL\_PREAMP\_PRESENT\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetExternalPreampPresent<br>Set Function: RFmxSpecAn\_NFSetExternalPreampPresent|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_EXTERNAL\_PREAMP\_PRESENT\_FALSE (0)|No external preamplifier present in the signal path. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_EXTERNAL\_PREAMP\_PRESENT\_TRUE (1)|An external preamplifier present in the signal path. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the array of frequencies corresponding to the value of the RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_GAIN attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_NFGetExternalPreampFrequency<br>Set Function: RFmxSpecAn\_NFSetExternalPreampFrequency|

# **RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_GAIN**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the gain of the external preamp as a function of frequency. The value is expressed in dB.<br><br>Specify the frequencies at which gain values were measured using the RFMXSPECAN\_ATTR\_NF\_EXTERNAL\_PREAMP\_FREQUENCY attribute.<br><br>Get Function: RFmxSpecAn\_NFGetExternalPreampGain<br>Set Function: RFmxSpecAn\_NFSetExternalPreampGain|

# NF Loss

# NF DUT Input

# **RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise figure (NF) measurement accounts for ohmic losses between the noise source and the input port of the DUT, excluding the losses that are common to calibration and the measurement steps for the Y-Factor method, which are specified by the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetDUTInputLossCompensationEnabled<br>Set Function: RFmxSpecAn\_NFSetDUTInputLossCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0)|The NF measurement ignores the ohmic losses. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1)|The NF measurement accounts for the ohmic losses. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of frequencies corresponding to the value of the RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetDUTInputLossFrequency<br>Set Function: RFmxSpecAn\_NFSetDUTInputLossFrequency|

# **RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the ohmic losses between the noise source and the input port of the DUT, as a function of the frequency. This value is expressed in dB. This loss is accounted for by the NF measurement when you set the RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE. You must exclude any loss which is inherent to the noise source and is common between the calibration and measurement steps, and configure the loss using the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute. <br><br>Specify the frequencies at which the losses were measured using the RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_FREQUENCY attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetDUTInputLoss<br>Set Function: RFmxSpecAn\_NFSetDUTInputLoss|

# **RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the ohmic loss elements considered in the RFMXSPECAN\_ATTR\_NF\_DUT\_INPUT\_LOSS attribute. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetDUTInputLossTemperature<br>Set Function: RFmxSpecAn\_NFSetDUTInputLossTemperature|

# NF DUT Output

# **RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise figure (NF) measurement accounts for ohmic losses between the output port of the DUT and the input port of the analyzer.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetDUTOutputLossCompensationEnabled<br>Set Function: RFmxSpecAn\_NFSetDUTOutputLossCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0)|The NF measurement ignores ohmic losses. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1)|The NF measurement accounts for the ohmic losses. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the array of frequencies corresponding to the value of the RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetDUTOutputLossFrequency<br>Set Function: RFmxSpecAn\_NFSetDUTOutputLossFrequency|

# **RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the array of ohmic losses between the output port of the DUT and the input port of the analyzer, as a function of frequency. This value is expressed in dB. This loss is accounted for by the noise figure (NF) measurement when you set the RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE. <br><br>Specify the array of frequencies at which the losses were measured using the RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_FREQUENCY attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetDUTOutputLoss<br>Set Function: RFmxSpecAn\_NFSetDUTOutputLoss|

# **RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the ohmic loss elements specified by the RFMXSPECAN\_ATTR\_NF\_DUT\_OUTPUT\_LOSS attribute. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetDUTOutputLossTemperature<br>Set Function: RFmxSpecAn\_NFSetDUTOutputLossTemperature|

# NF Calibration

# **RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise figure (NF) measurement accounts for the ohmic losses between the noise source and input port of the analyzer during the calibration step, excluding any losses which you have specified using the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetCalibrationLossCompensationEnabled<br>Set Function: RFmxSpecAn\_NFSetCalibrationLossCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0)|The NF measurement ignores the ohmic losses. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1)|The NF measurement accounts for the ohmic losses. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of frequencies corresponding to the ohmic losses between the source and the input port of the analyzer. This value is expressed in Hz. This attribute is applicable only when you set the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_MODE attribute to RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_CALIBRATE and set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR, or when you set the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_MODE attribute to RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_CALIBRATE and set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_COLD\_SOURCE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetCalibrationLossFrequency<br>Set Function: RFmxSpecAn\_NFSetCalibrationLossFrequency|

# **RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the array of ohmic losses between the noise source and input port of the analyzer during calibration, as a function of frequency. This value is expressed in dB. This loss is accounted for by the noise figure (NF) measurement when you set the RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_TRUE. You must exclude any loss specified by the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute. <br><br>This attribute specifies the frequencies at which the RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_FREQUENCY attribute measures the losses.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetCalibrationLoss<br>Set Function: RFmxSpecAn\_NFSetCalibrationLoss|

# **RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the ohmic loss elements specified by the RFMXSPECAN\_ATTR\_NF\_CALIBRATION\_LOSS attribute. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetCalibrationLossTemperature<br>Set Function: RFmxSpecAn\_NFSetCalibrationLossTemperature|

# **RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the measurement method used to perform the noise figure (NF) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Y-Factor.<br><br>Get Function: RFmxSpecAn\_NFGetMeasurementMethod<br>Set Function: RFmxSpecAn\_NFSetMeasurementMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR (0)|The NF measurement computes the noise figure of the DUT using a noise source with a calibrated excess-noise ratio (ENR). Supported Devices: PXIe-5665 (3.6 GHz), PXIe-5668, PXIe-5644/5645/5646, PXIe-5840/5841, PXIe 5830/5831/5832 Refer to the NF concept topic for more information. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_COLD\_SOURCE (1)|The NF measurement computes the noise figure of the DUT using a 50 ohm microwave termination as the noise source. Supported Devices: PXIe-5644/5645/5646/5840/5841, PXIe-5830/5831/5832 Refer to the NF concept topic for more information. |

|||
| :- | :- |

# NF Y Factor

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement should calibrate the noise characteristics of the analyzer or compute the noise characteristics of the DUT when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_MEASURE.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorMode<br>Set Function: RFmxSpecAn\_NFSetYFactorMode|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_MEASURE (0)|The noise figure (NF) measurement computes the noise characteristics of the DUT, compensating for the noise figure of the analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_CALIBRATE (1)|The NF measurement computes the noise characteristics of the analyzer. |

|||
| :- | :- |

# NF Noise Source

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of frequencies corresponding to the effective noise ratio (ENR) values specified by the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceENRFrequency<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceENRFrequency|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the array of effective noise ratio (ENR) values of the noise source as a function of the frequency. This value is expressed in dB. The corresponding frequencies are specified by the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_ENR\_FREQUENCY attribute. This attribute is used only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceENR<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceENR|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_COLD\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the calibrated cold noise temperature of the noise source used in the Y-Factor method. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 302.8.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceColdTemperature<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceColdTemperature|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_OFF\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the noise source used in the Y-Factor method when the noise source is turned off. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceOffTemperature<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceOffTemperature|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_SETTLING\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the time to wait till the noise source used in the Y-Factor method settles to either hot or cold state when the noise source is turned on or off. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceSettlingTime<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceSettlingTime|

# NF Y Factor Loss

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise figure (NF) measurement should account for ohmic losses inherent to the noise source used in the Y-Factor method common to the calibration and measurement steps.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceLossCompensationEnabled<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceLossCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0)|Ohmic losses are ignored. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1)|Ohmic losses are accounted for in the NF measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the frequencies corresponding to the ohmic loss inherent to the noise source used in the Y-Factor method specified by the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceLossFrequency<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceLossFrequency|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the ohmic losses inherent to the noise source used in the Y-Factor method. This value is expressed in dB. This loss is accounted for by the NF measurement when you set the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_COMPENSATION\_ENABLED\_TRUE.<br><br>You must specify the frequencies at which the losses were measured using the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_FREQUENCY attribute. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceLoss<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceLoss|

# **RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the ohmic loss elements specified in the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetYFactorNoiseSourceLossTemperature<br>Set Function: RFmxSpecAn\_NFSetYFactorNoiseSourceLossTemperature|

# NF Cold Source

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement should calibrate the noise characteristics of the analyzer or compute the noise characteristics of the DUT for the cold source method.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_MEASURE.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceMode<br>Set Function: RFmxSpecAn\_NFSetColdSourceMode|
|**Values:**||

|RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_MEASURE (0)|The noise figure (NF) measurement computes the noise characteristics of the DUT and compensates for the noise figure of the analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_CALIBRATE (1)|The NF measurement computes the noise characteristics of the analyzer. |

|||
| :- | :- |

# Input Termination

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of voltage standing wave ratios (VSWR) as a function of frequency of the microwave termination used as the noise source in cold source method. The corresponding array of frequencies is specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR\_FREQUENCY attribute.<br><br>In most cases, the exact VSWR of the microwave termination may not be known. Hence, NI recommends that you set this attribute to an empty array, in which case the noise figure (NF) measurement assumes that the VSWR of the microwave termination is unity for all frequencies. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceInputTerminationVSWR<br>Set Function: RFmxSpecAn\_NFSetColdSourceInputTerminationVSWR|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of frequencies corresponding to the voltage standing wave ratios (VSWR) of the microwave termination used in the cold source method as specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_VSWR attribute. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceInputTerminationVSWRFrequency<br>Set Function: RFmxSpecAn\_NFSetColdSourceInputTerminationVSWRFrequency|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_INPUT\_TERMINATION\_TEMPERATURE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the physical temperature of the microwave termination used as the noise source in the cold source method. This value is expressed in kelvin.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 297.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceInputTerminationTemperature<br>Set Function: RFmxSpecAn\_NFSetColdSourceInputTerminationTemperature|

# NF DUT

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of frequencies corresponding to the s-parameters of the DUT specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S21, RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S12, RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S11, and RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S22 attributes. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceDUTSParametersFrequency<br>Set Function: RFmxSpecAn\_NFSetColdSourceDUTSParametersFrequency|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S21**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the gains of the DUT as a function of frequency, when the output port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceDUTS21<br>Set Function: RFmxSpecAn\_NFSetColdSourceDUTS21|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S12**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the input-isolations of the DUT as a function of frequency, when the input port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceDUTS12<br>Set Function: RFmxSpecAn\_NFSetColdSourceDUTS12|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S11**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the input-reflections of the DUT as a function of frequency, when the output port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB.<br><br>The corresponding array of frequencies is specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY attribute. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceDUTS11<br>Set Function: RFmxSpecAn\_NFSetColdSourceDUTS11|

# **RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S22**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies an array of the output-reflections of the DUT as a function of frequency, when the input port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the RFMXSPECAN\_ATTR\_NF\_COLD\_SOURCE\_DUT\_S\_PARAMETERS\_FREQUENCY attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is an empty array.<br><br>Get Function: RFmxSpecAn\_NFGetColdSourceDUTS22<br>Set Function: RFmxSpecAn\_NFSetColdSourceDUTS22|

# **RFMXSPECAN\_ATTR\_NF\_ADVANCED\_DEVICE\_TEMPERATURE\_TOLERANCE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the tolerance for device temperature beyond which the calibration data is considered invalid. This value is expressed in Celsius.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 5.<br><br>Get Function: RFmxSpecAn\_NFGetAdvancedDeviceTemperatureTolerance<br>Set Function: RFmxSpecAn\_NFSetAdvancedDeviceTemperatureTolerance|

# **RFMXSPECAN\_ATTR\_NF\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the noise figure (NF) measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_NFGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_NFSetNumberOfAnalysisThreads|

# NF Results

# NF Results DUT

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_NOISE\_FIGURE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the noise figures of the DUT measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsDUTNoiseFigure|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_NOISE\_TEMPERATURE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the equivalent thermal noise temperatures of the DUT measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in kelvin.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsDUTNoiseTemperature|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_DUT\_GAIN**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the available gains of the DUT measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsDUTGain|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_ANALYZER\_NOISE\_FIGURE**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the noise figures of the analyzer measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsAnalyzerNoiseFigure|

# NF Results Y Factor

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_MEASUREMENT\_Y\_FACTOR**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the measurement Y-Factors measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB. A valid result is returned only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsMeasurementYFactor|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_CALIBRATION\_Y\_FACTOR**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns an array of the calibration Y-Factors measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB. A valid result is returned only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsCalibrationYFactor|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_Y\_FACTOR\_HOT\_POWER**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the array of powers measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute, when the noise source is enabled. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsYFactorHotPower|

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_Y\_FACTOR\_COLD\_POWER**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the array of powers measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute, when the noise source is disabled. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsYFactorColdPower|

# NF Results Cold Source

# **RFMXSPECAN\_ATTR\_NF\_RESULTS\_COLD\_SOURCE\_POWER**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the power measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to Cold-source.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_NFGetResultsColdSourcePower|

