# ModAcc Attributes
  - [**RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_MODACC_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_MULTICARRIER\_FILTER\_ENABLED**](#RFMXLTE_ATTR_MODACC_MULTICARRIER_FILTER_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_SYNCHRONIZATION\_MODE**](#RFMXLTE_ATTR_MODACC_SYNCHRONIZATION_MODE)
  - [**RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_OFFSET**](#RFMXLTE_ATTR_MODACC_MEASUREMENT_OFFSET)
  - [**RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH**](#RFMXLTE_ATTR_MODACC_MEASUREMENT_LENGTH)
  - [**IQ Impairmenets**](#iq-impairmenets)
    - [**RFMXLTE\_ATTR\_MODACC\_IQ\_ORIGIN\_OFFSET\_ESTIMATION\_ENABLED**](#RFMXLTE_ATTR_MODACC_IQ_ORIGIN_OFFSET_ESTIMATION_ENABLED)
    - [**RFMXLTE\_ATTR\_MODACC\_IQ\_MISMATCH\_ESTIMATION\_ENABLED**](#RFMXLTE_ATTR_MODACC_IQ_MISMATCH_ESTIMATION_ENABLED)
    - [**RFMXLTE\_ATTR\_MODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED**](#RFMXLTE_ATTR_MODACC_IQ_GAIN_IMBALANCE_CORRECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_MODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED**](#RFMXLTE_ATTR_MODACC_IQ_QUADRATURE_ERROR_CORRECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_MODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED**](#RFMXLTE_ATTR_MODACC_IQ_TIMING_SKEW_CORRECTION_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_SPECTRUM\_INVERTED**](#RFMXLTE_ATTR_MODACC_SPECTRUM_INVERTED)
  - [**RFMXLTE\_ATTR\_MODACC\_CHANNEL\_ESTIMATION\_TYPE**](#RFMXLTE_ATTR_MODACC_CHANNEL_ESTIMATION_TYPE)
  - [**RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT**](#RFMXLTE_ATTR_MODACC_EVM_UNIT)
  - [**RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_TYPE**](#RFMXLTE_ATTR_MODACC_FFT_WINDOW_TYPE)
  - [**RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_OFFSET**](#RFMXLTE_ATTR_MODACC_FFT_WINDOW_OFFSET)
  - [**RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_LENGTH**](#RFMXLTE_ATTR_MODACC_FFT_WINDOW_LENGTH)
  - [**RFMXLTE\_ATTR\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED**](#RFMXLTE_ATTR_MODACC_COMMON_CLOCK_SOURCE_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_EVM\_WITH\_EXCLUSION\_PERIOD\_ENABLED**](#RFMXLTE_ATTR_MODACC_EVM_WITH_EXCLUSION_PERIOD_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION**](#RFMXLTE_ATTR_MODACC_SPECTRAL_FLATNESS_CONDITION)
  - [**RFMXLTE\_ATTR\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE**](#RFMXLTE_ATTR_MODACC_IN_BAND_EMISSION_MASK_TYPE)
  - [**Averaging**](#modacc-averaging-attributes)
    - [**RFMXLTE\_ATTR\_MODACC\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_MODACC_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_MODACC\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_MODACC_AVERAGING_COUNT)
  - [**RFMXLTE\_ATTR\_MODACC\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_MODACC_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_MODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_MODACC_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#modacc-results-attributes)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_COMPOSITE_EVM)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MAXIMUM_PEAK_COMPOSITE_EVM)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_MAGNITUDE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_COMPOSITE_MAGNITUDE_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_MAGNITUDE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MAXIMUM_PEAK_COMPOSITE_MAGNITUDE_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_PHASE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_COMPOSITE_PHASE_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_PHASE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MAXIMUM_PEAK_COMPOSITE_PHASE_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SLOT\_INDEX**](#RFMXLTE_ATTR_MODACC_RESULTS_PEAK_COMPOSITE_EVM_SLOT_INDEX)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SYMBOL\_INDEX**](#RFMXLTE_ATTR_MODACC_RESULTS_PEAK_COMPOSITE_EVM_SYMBOL_INDEX)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SUBCARRIER\_INDEX**](#RFMXLTE_ATTR_MODACC_RESULTS_PEAK_COMPOSITE_EVM_SUBCARRIER_INDEX)
    - [**Downlink**](#modacc-downlink-attributes)
      - [**PDSCH**](#modacc-pdsch-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_QPSK\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_QPSK_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_16QAM\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_16QAM_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_64QAM\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_64QAM_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_256QAM\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_256QAM_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_1024QAM\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PDSCH_MEAN_RMS_1024QAM_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_CSRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_CSRS_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PSS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_PSS_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_SSS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_SSS_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PBCH\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_PBCH_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PCFICH\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_PCFICH_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PDCCH\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_PDCCH_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PHICH\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_PHICH_EVM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_RS\_TRANSMIT\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_DOWNLINK_RS_TRANSMIT_POWER)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_OFDM\_SYMBOL\_TRANSMIT\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_DOWNLINK_OFDM_SYMBOL_TRANSMIT_POWER)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_DETECTED\_CELL\_ID**](#RFMXLTE_ATTR_MODACC_RESULTS_DOWNLINK_DETECTED_CELL_ID)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_IN\_BAND\_EMISSION\_MARGIN**](#RFMXLTE_ATTR_MODACC_RESULTS_IN_BAND_EMISSION_MARGIN)
    - [**Spectral Flatness**](#spectral-flatness-attributes)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE1\_MAXIMUM\_TO\_RANGE1\_MINIMUM**](#RFMXLTE_ATTR_MODACC_RESULTS_SPECTRAL_FLATNESS_RANGE1_MAXIMUM_TO_RANGE1_MINIMUM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE2\_MAXIMUM\_TO\_RANGE2\_MINIMUM**](#RFMXLTE_ATTR_MODACC_RESULTS_SPECTRAL_FLATNESS_RANGE2_MAXIMUM_TO_RANGE2_MINIMUM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE1\_MAXIMUM\_TO\_RANGE2\_MINIMUM**](#RFMXLTE_ATTR_MODACC_RESULTS_SPECTRAL_FLATNESS_RANGE1_MAXIMUM_TO_RANGE2_MINIMUM)
    - [**Uplink**](#modacc-uplink-attributes)
      - [**PUSCH**](#modacc-pusch-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_RMS\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MEAN_RMS_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MAXIMUM\_PEAK\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MAXIMUM_PEAK_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_RMS\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MEAN_RMS_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MAXIMUM_PEAK_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_DATA\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MEAN_DATA_POWER)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_DMRS\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_PUSCH_MEAN_DMRS_POWER)
      - [**SRS**](#modacc-srs-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_SRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_RMS_SRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_SRS\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_SRS_POWER)
      - [**NPUSCH**](#modacc-npusch-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_RMS\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MEAN_RMS_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MAXIMUM\_PEAK\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MAXIMUM_PEAK_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_RMS\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MEAN_RMS_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MAXIMUM_PEAK_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_DATA\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MEAN_DATA_POWER)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_DMRS\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_NPUSCH_MEAN_DMRS_POWER)
      - [**Spectral Flatness**](#uplink-spectral-flatness-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE2\_MAXIMUM\_TO\_RANGE1\_MINIMUM**](#RFMXLTE_ATTR_MODACC_RESULTS_SPECTRAL_FLATNESS_RANGE2_MAXIMUM_TO_RANGE1_MINIMUM)
      - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_IN\_BAND\_EMISSION\_MARGIN**](#RFMXLTE_ATTR_MODACC_RESULTS_SUBBLOCK_IN_BAND_EMISSION_MARGIN)
    - [**Sidelink**](#modacc-sidelink-attributes)
      - [**PSSCH**](#modacc-pssch-attributes)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_RMS\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MEAN_RMS_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MAXIMUM\_PEAK\_DATA\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MAXIMUM_PEAK_DATA_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_RMS\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MEAN_RMS_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MAXIMUM_PEAK_DMRS_EVM)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_DATA\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MEAN_DATA_POWER)
        - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_DMRS\_POWER**](#RFMXLTE_ATTR_MODACC_RESULTS_PSSCH_MEAN_DMRS_POWER)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_FREQUENCY\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_FREQUENCY_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_ORIGIN\_OFFSET**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_IQ_ORIGIN_OFFSET)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_GAIN\_IMBALANCE**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_IQ_GAIN_IMBALANCE)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_QUADRATURE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_QUADRATURE_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_TIMING\_SKEW**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_IQ_TIMING_SKEW)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_TIME\_OFFSET**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_TIME_OFFSET)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_SYMBOL\_CLOCK\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_MEAN_SYMBOL_CLOCK_ERROR)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_IQ\_ORIGIN\_OFFSET**](#RFMXLTE_ATTR_MODACC_RESULTS_SUBBLOCK_MEAN_IQ_ORIGIN_OFFSET)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_IQ\_GAIN\_IMBALANCE**](#RFMXLTE_ATTR_MODACC_RESULTS_SUBBLOCK_MEAN_IQ_GAIN_IMBALANCE)
    - [**RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_QUADRATURE\_ERROR**](#RFMXLTE_ATTR_MODACC_RESULTS_SUBBLOCK_MEAN_QUADRATURE_ERROR)
# **RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetMeasurementEnabled<br>Set Function: RFmxLTE\_ModAccSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_MODACC\_MULTICARRIER\_FILTER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to use a filter to suppress the interference from out of band emissions into the carriers being measured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_MULTICARRIER\_FILTER\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetMulticarrierFilterEnabled<br>Set Function: RFmxLTE\_ModAccSetMulticarrierFilterEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_MULTICARRIER\_FILTER\_ENABLED\_FALSE (0)|The measurement does not use the multicarrier filter. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_MULTICARRIER\_FILTER\_ENABLED\_TRUE (1)|The measurement filters out interference from out of band emissions into the carriers being measured. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_SYNCHRONIZATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement is performed from the frame or the slot boundary.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the LTE Modulation Accuracy (ModAcc) topic for more information about synchronization mode.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_SLOT. When you set the Link Direction attribute to Downlink, the measurement supports only Frame synchronization mode.<br><br>Get Function: RFmxLTE\_ModAccGetSynchronizationMode<br>Set Function: RFmxLTE\_ModAccSetSynchronizationMode|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_FRAME (0)|The frame boundary is detected, and the measurement is performed over the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute, starting at the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_OFFSET attribute from the frame boundary. When you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE, the measurement expects a trigger at the frame boundary. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_SLOT (1)|The slot boundary is detected, and the measurement is performed over the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute starting at the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_OFFSET attribute from the slot boundary. When you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to Digital Edge, the measurement expects a trigger at any slot boundary. |
|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_MARKER (2)|The measurement expects a marker (trigger) at the frame boundary from the user. The measurement takes advantage of triggered acquisitions to reduce processing resulting in faster measurement time. Measurement is performed over the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute starting at RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_OFFSET attribute from the frame boundary. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the measurement offset to skip from the synchronization boundary. The synchronization boundary is specified by the RFMXLTE\_ATTR\_MODACC\_SYNCHRONIZATION\_MODE attribute. This value is expressed in slots.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. For uplink, the upper limit is 19. For downlink, the upper limit is (2\*DL Num Subframe - 1).<br><br>Get Function: RFmxLTE\_ModAccGetMeasurementOffset<br>Set Function: RFmxLTE\_ModAccSetMeasurementOffset|

# **RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of slots to be measured. This value is expressed in slots.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_ModAccGetMeasurementLength<br>Set Function: RFmxLTE\_ModAccSetMeasurementLength|

# IQ Impairmenets

# **RFMXLTE\_ATTR\_MODACC\_IQ\_ORIGIN\_OFFSET\_ESTIMATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to estimate IQ origin offset.<br><br>Note: IQ origin offset estimation is supported only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK or RFMXLTE\_VAL\_LINK\_DIRECTION\_SIDELINK. <br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_ESTIMATION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_ModAccGetIQOriginOffsetEstimationEnabled<br>Set Function: RFmxLTE\_ModAccSetIQOriginOffsetEstimationEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_ESTIMATION\_ENABLED\_FALSE (0)|IQ origin offset estimation and correction is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IQ\_ORIGIN\_OFFSET\_ESTIMATION\_ENABLED\_TRUE (1)|IQ origin offset estimation and correction is enabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_IQ\_MISMATCH\_ESTIMATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to estimate IQ mismatch such as gain imbalance, quadrature skew, and timing skew. <br><br>Note: Timing skew value is estimated only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK. <br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_IQ\_MISMATCH\_ESTIMATION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_ModAccGetIQMismatchEstimationEnabled<br>Set Function: RFmxLTE\_ModAccSetIQMismatchEstimationEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IQ\_MISMATCH\_ESTIMATION\_ENABLED\_FALSE (0)|IQ mismatch estimation is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IQ\_MISMATCH\_ESTIMATION\_ENABLED\_TRUE (1)|IQ mismatch estimation is enabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable IQ gain imbalance correction.<br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetIQGainImbalanceCorrectionEnabled<br>Set Function: RFmxLTE\_ModAccSetIQGainImbalanceCorrectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_FALSE (0)|IQ gain imbalance correction is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_TRUE (1)|IQ gain imbalance correction is enabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable IQ quadrature error correction.<br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetIQQuadratureErrorCorrectionEnabled<br>Set Function: RFmxLTE\_ModAccSetIQQuadratureErrorCorrectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_FALSE (0)|IQ quadrature error correction is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_TRUE (1)|IQ quadrature error correction is enabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable IQ timing skew correction.<br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetIQTimingSkewCorrectionEnabled<br>Set Function: RFmxLTE\_ModAccSetIQTimingSkewCorrectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_FALSE (0)|IQ timing skew correction is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_TRUE (1)|IQ timing skew correction is enabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_SPECTRUM\_INVERTED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the spectrum of the measured signal is inverted. The inversion happens when the I and the Q components of the baseband complex signal are swapped.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_SPECTRUM\_INVERTED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetSpectrumInverted<br>Set Function: RFmxLTE\_ModAccSetSpectrumInverted|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_SPECTRUM\_INVERTED\_FALSE (0)|The spectrum of the measured signal is not inverted. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_SPECTRUM\_INVERTED\_TRUE (1)|The measured signal is inverted and the measurement corrects the signal by swapping the I and the Q components. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_CHANNEL\_ESTIMATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the method used for the channel estimation for the ModAcc measurement.<br><br>The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Reference+Data.<br><br>Get Function: RFmxLTE\_ModAccGetChannelEstimationType<br>Set Function: RFmxLTE\_ModAccSetChannelEstimationType|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE (0)|Only the demodulation reference signal (DMRS) symbol is used to calculate the channel coefficients. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE\_AND\_DATA (1)|Both the DMRS symbol and the data symbol are used to calculate the channel coefficients, as specified by the 3GPP 36.521 specification, Annexe E. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the units of the EVM results.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE.<br><br>Get Function: RFmxLTE\_ModAccGetEVMUnit<br>Set Function: RFmxLTE\_ModAccSetEVMUnit|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE (0)|The EVM is reported as a percentage. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB (1)|The EVM is reported in dB. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the FFT window type used for the EVM calculation for the ModAcc measurement.<br><br>Refer to the LTE Modulation Accuracy (ModAcc) topic for more information about FFT window type.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_CUSTOM.<br><br>Get Function: RFmxLTE\_ModAccGetFFTWindowType<br>Set Function: RFmxLTE\_ModAccSetFFTWindowType|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_3GPP (0)|The maximum EVM between the start window position and the end window position is returned according to the 3GPP specification. The FFT window positions are specified by the attribute. Refer to the Annexe E.3.2 of 3GPP TS 36.521 specification for more information on the FFT window. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_CUSTOM (1)|Only one FFT window position is used for the EVM calculation. FFT window position is specified by RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_OFFSET attribute. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the position of the FFT window used to calculate the EVM. The offset is expressed as a percentage of the cyclic prefix length. If you set this attribute to 0, the EVM window starts at the end of cyclic prefix. If you set this attribute to 100, the EVM window starts at the beginning of cyclic prefix.<br><br>The default value is 50. Valid values are 0 to 100, inclusive.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_ModAccGetFFTWindowOffset<br>Set Function: RFmxLTE\_ModAccSetFFTWindowOffset|

# **RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the FFT window length (W). This value is expressed as a percentage of the cyclic prefix length. This attribute is used when you set the RFMXLTE\_ATTR\_MODACC\_FFT\_WINDOW\_TYPE attribute to RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_3GPP, where it is needed to calculate the EVM using two different FFT window positions, Delta\_C-W/2, and Delta\_C+W/2. Refer to the Annexe E.3.2 of 3GPP 36.521 specification for more information.<br><br>Refer to the LTE Modulation Accuracy (ModAcc) topic for more information about FFT Window Length. <br><br>The default value is as given in the 3GPP specification. The default value is 91.7 %CP for 10M bandwidth. Valid values range from -1 to 100, inclusive.<br><br>When this attribute is set to -1, RFmx populates the FFT Window Length based on carrier bandwidth automatically, as given in the Annexe E.5.1 of 3GPP 36.104 specification.<br><br>Get Function: RFmxLTE\_ModAccGetFFTWindowLength<br>Set Function: RFmxLTE\_ModAccSetFFTWindowLength|

# **RFMXLTE\_ATTR\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the same Reference Clock is used for the local oscillator and the digital-to-analog converter in the transmitter. When the same Reference Clock is used, the carrier frequency offset is proportional to Sample Clock error.<br><br>The modacc measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_ModAccGetCommonClockSourceEnabled<br>Set Function: RFmxLTE\_ModAccSetCommonClockSourceEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0)|The Sample Clock error is estimated independently. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1)|The Sample Clock error is estimated from carrier frequency offset. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_EVM\_WITH\_EXCLUSION\_PERIOD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to exclude some portion of the slots when calculating the EVM. This attribute is applicable only when there is a power change at the slot boundary. Refer to section 6.5.2.1A of the 3GPP TS 36.521-1 specification for more information about exclusion.<br><br>The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_EVM\_WITH\_EXCLUSION\_PERIOD\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetEVMWithExclusionPeriodEnabled<br>Set Function: RFmxLTE\_ModAccSetEVMWithExclusionPeriodEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_EVM\_WITH\_EXCLUSION\_PERIOD\_ENABLED\_FALSE (0)|EVM is calculated on complete slots. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_EVM\_WITH\_EXCLUSION\_PERIOD\_ENABLED\_TRUE (1)|EVM is calculated on truncated slots. The power changes at the slot boundaries are detected by the measurement, and the defined 3GPP specification period is excluded from the slots being measured. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the frequency ranges at which to measure spectral flatness.<br><br>The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION\_NORMAL.<br><br>Get Function: RFmxLTE\_ModAccGetSpectralFlatnessCondition<br>Set Function: RFmxLTE\_ModAccSetSpectralFlatnessCondition|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION\_NORMAL (0)|Uses the frequency range defined in the section 6.5.2.4.5, and table 6.5.2.4.3-1 of 3GPP 36.521 specification. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION\_EXTREME (1)|Uses the frequency range defined in the section 6.5.2.4.5, and table 6.5.2.4.3-2 of 3GPP 36.521 specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the in-band emissions mask type to be used for measuring in-band emission margin (dB) and subblock in-Band emission margin (dB) results.<br><br>Refer to section 6.5.2.3.5 of the 3GPP 36.521-1 specification for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Release 8-10 for bandwidths other than 200 KHz and RFMXLTE\_ATTR\_EMTC\_ANALYSIS\_ENABLED is False. It is Release 11 Onwards, otherwise.<br><br>Get Function: RFmxLTE\_ModAccGetInBandEmissionMaskType<br>Set Function: RFmxLTE\_ModAccSetInBandEmissionMaskType|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE\_RELEASE\_8\_10 (0)|Specifies the mask type to be used for UE, supporting 3GPP Release 8 to 3GPP Release 10 specification. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE\_RELEASE\_11\_ONWARDS (1)|Specifies the mask type to be used for UE, supporting 3GPP Release 11 and higher specification. |

|||
| :- | :- |

# Modacc Averaging Attributes

# **RFMXLTE\_ATTR\_MODACC\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetAveragingEnabled<br>Set Function: RFmxLTE\_ModAccSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE (1)|The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the RFMXLTE\_ATTR\_MODACC\_AVERAGING\_COUNT attribute. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MODACC\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_MODACC\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_ModAccGetAveragingCount<br>Set Function: RFmxLTE\_ModAccSetAveragingCount|

# **RFMXLTE\_ATTR\_MODACC\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the ModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_ModAccGetAllTracesEnabled<br>Set Function: RFmxLTE\_ModAccSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_MODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the ModAcc measurement. The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_ModAccGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_ModAccSetNumberOfAnalysisThreads|

# Modacc Results Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the RMS EVMs calculated on all the configured channels, over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSCompositeEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of the peak EVMs calculated on all the configured channels over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMaximumPeakCompositeEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_MAGNITUDE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the RMS mean value of the composite magnitude error calculated over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute on all the configured channels.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSCompositeMagnitudeError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_MAGNITUDE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak value of the composite magnitude error calculated over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute on all the configured channels.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMaximumPeakCompositeMagnitudeError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_COMPOSITE\_PHASE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the RMS mean value of the composite phase error calculated over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute on all the configured channels. This value is expressed in degrees.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSCompositePhaseError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_PHASE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak value of phase error calculated over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute on all thee configured channels. This value is expressed in degrees.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMaximumPeakCompositePhaseError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SLOT\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the slot index where the ModAcc maximum peak composite EVM occurs.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPeakCompositeEVMSlotIndex|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SYMBOL\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the symbol index of the RFMXLTE\_ATTR\_MODACC\_RESULTS\_MAXIMUM\_PEAK\_COMPOSITE\_EVM attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPeakCompositeEVMSymbolIndex|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PEAK\_COMPOSITE\_EVM\_SUBCARRIER\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the subcarrier index where the maximum peak composite EVM for ModAcc occurs.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPeakCompositeEVMSubcarrierIndex|

# Modacc Downlink Attributes

# Modacc PDSCH Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on PDSCH data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_QPSK\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on all QPSK modulated PDSCH resource blocks over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMSQPSKEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_16QAM\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on all 16QAM modulated PDSCH resource blocks over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMS16QAMEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_64QAM\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on all 64 QAM modulated PDSCH resource blocks over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMS64QAMEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_256QAM\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on all 256 QAM modulated PDSCH resource blocks over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMS256QAMEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PDSCH\_MEAN\_RMS\_1024QAM\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on all 1024 QAM modulated PDSCH resource blocks over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPDSCHMeanRMS1024QAMEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_CSRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on RS resource elements over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSCSRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PSS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on primary synchronization signal (PSS) channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSPSSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_SSS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on secondary synchronization signal (SSS) channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSSSSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PBCH\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on PBCH channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSPBCHEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PCFICH\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on PCFICH channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSPCFICHEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PDCCH\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on PDCCH channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSPDCCHEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_PHICH\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on PHICH channel over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSPHICHEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_RS\_TRANSMIT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of power calculated on cell-specific reference signal (CSRS) resource elements over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsDownlinkRSTransmitPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_OFDM\_SYMBOL\_TRANSMIT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of power calculated in one OFDM symbol over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsDownlinkOFDMSymbolTransmitPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_DETECTED\_CELL\_ID**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeI32|
|**Description:**|Returns the detected cell ID value.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsDownlinkDetectedCellID|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_IN\_BAND\_EMISSION\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the in-band emission margin. This value is expressed in dB.<br><br>The margin is the lowest difference between the in-band emission measurement trace and the limit trace. The limit is defined in section 6.5.2.3.5 of the 3GPP TS 36.521 specification.<br><br>The in-band emissions are a measure of the interference falling into the non-allocated resources blocks.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsInBandEmissionMargin|

# Spectral Flatness Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE1\_MAXIMUM\_TO\_RANGE1\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak ripple of the EVM equalizer coefficients within the frequency Range1. This value is expressed in dB.<br><br>The frequency Range1 is defined in section 6.5.2.4.5 of the 3GPP TS 36.521 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSpectralFlatnessRange1MaximumToRange1Minimum|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE2\_MAXIMUM\_TO\_RANGE2\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak ripple of the EVM equalizer coefficients within the frequency Measurement Offset parameter. This value is expressed in dB.<br><br>The frequency Measurement Offset parameter is defined in section 6.5.2.4.5 of the 3GPP TS 36.521 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSpectralFlatnessRange2MaximumToRange2Minimum|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE1\_MAXIMUM\_TO\_RANGE2\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak ripple of the EVM equalizer coefficients from the frequency Range1 to the frequency Measurement Offset parameter. The frequency Range1 and frequency Measurement Offset parameter are defined in the section 6.5.2.4.5 of the 3GPP TS 36.521 specification. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsSpectralFlatnessRange1MaximumToRange2Minimum|

# Modacc Uplink Attributes

# Modacc PUSCH Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_RMS\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the RMS EVMs calculated on the physical uplink shared channel (PUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMeanRMSDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MAXIMUM\_PEAK\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of the peak EVMs calculated on the physical uplink shared channel (PUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMaximumPeakDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_RMS\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the RMS EVMs calculated on the PUSCH DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMeanRMSDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of the peak EVMs calculated on PUSCH DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMaximumPeakDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_DATA\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the physical uplink shared channel (PUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMeanDataPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PUSCH\_MEAN\_DMRS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the PUSCH DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPUSCHMeanDMRSPower|

# Modacc SRS Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_RMS\_SRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on the SRS symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanRMSSRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_SRS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of power calculated on SRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This values is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanSRSPower|

# Modacc NPUSCH Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_RMS\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on the narrowband physical uplink shared channel (NPUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to percentage, the result is returned as a percentage, and when you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the result is returned in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMeanRMSDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MAXIMUM\_PEAK\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of peak EVMs calculated on the narrowband physical uplink shared channel (NPUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to percentage, the result is returned as a percentage, and when you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the result is returned in dB. <br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMaximumPeakDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_RMS\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of RMS EVMs calculated on the narrowband physical uplink shared channel (NPUSCH) DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the result is returned as a percentage, and when you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the result is returned in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMeanRMSDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of peak EVMs calculated on NPUSCH DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the result is returned as a percentage, and when you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the result is returned in dB. <br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMaximumPeakDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_DATA\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the narrowband physical uplink shared channel (NPUSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMeanDataPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_NPUSCH\_MEAN\_DMRS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the narrowband physical uplink shared channel (NPUSCH) DMRS over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_ModAccGetResultsNPUSCHMeanDMRSPower|

# Uplink Spectral Flatness Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SPECTRAL\_FLATNESS\_RANGE2\_MAXIMUM\_TO\_RANGE1\_MINIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak ripple of the EVM equalizer coefficients from frequency Measurement Offset parameter to frequency Range1. This value is expressed in dB.<br><br>The frequency Range1 and frequency Measurement Offset parameter are defined in section 6.5.2.4.5 of the 3GPP TS 36.521 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSpectralFlatnessRange2MaximumToRange1Minimum|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_IN\_BAND\_EMISSION\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the in-band emission margin of a subblock aggregated bandwidth. This value is expressed in dB.<br><br>The margin is the lowest difference between the in-band emission measurement trace and the limit trace. The limit is defined in section 6.5.2A.3 of the 3GPP TS 36.521 specification.<br><br>The in-band emissions are a measure of the interference falling into the non-allocated resources blocks. The result of this attribute is valid only when you set the RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE attribute to RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSubblockInBandEmissionMargin|

# Modacc Sidelink Attributes

# Modacc PSSCH Attributes

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_RMS\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the RMS EVMs calculated on the physical sidelink shared channel (PSSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMeanRMSDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MAXIMUM\_PEAK\_DATA\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of the peak EVMs calculated on the physical sidelink shared channel (PSSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMaximumPeakDataEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_RMS\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the RMS EVMs calculated on the PSSCH DMRS symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMeanRMSDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MAXIMUM\_PEAK\_DMRS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of the peak EVMs calculated on PSSCH DMRS symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE, the measurement returns this result as a percentage. When you set the RFMXLTE\_ATTR\_MODACC\_EVM\_UNIT attribute to RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB, the measurement returns this result in dB.<br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMaximumPeakDMRSEVM|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_DATA\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the physical sidelink shared channel (PSSCH) data symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMeanDataPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_PSSCH\_MEAN\_DMRS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the mean value of the power calculated on the PSSCH DMRS symbols over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsPSSCHMeanDMRSPower|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_FREQUENCY\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated carrier frequency offset averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanFrequencyError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_ORIGIN\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated I/Q origin offset averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dBc.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK. This result will not be measured in case of downlink.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanIQOriginOffset|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_GAIN\_IMBALANCE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated I/Q gain imbalance averaged over the measurement length. The I/Q gain imbalance is the ratio of the amplitude of the I component to the Q component of the I/Q signal being measured. This value is expressed in dB.<br><br>Note: When you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH attribute to 200.0 k and the RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute to 12, this result is available. For other values of RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES, this result will be reported as NaN.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanIQGainImbalance|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_QUADRATURE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated quadrature error averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in degrees.<br><br>Quadrature error is a measure of the skewness of the I component with respect to the Q component of the I/Q signal being measured.<br><br>When you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH attribute to 200.0 k and the RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute to 12, this result is available. For other values of RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES, this result will be reported as NaN.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanQuadratureError|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_IQ\_TIMING\_SKEW**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated IQ timing skew averaged over measured length. IQ timing skew is the difference between the group delay of the in-phase (I) and quadrature (Q) components of the signal. This value is expressed in seconds.<br><br>Use 'carrier' or 'subblock/carrier' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanIQTimingSkew |

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_TIME\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the time difference between the detected slot or frame boundary and the reference trigger location depending on the value of RFMXLTE\_ATTR\_MODACC\_SYNCHRONIZATION\_MODE attribute. This value is expressed in seconds.<br><br>Use 'carrier' or 'subblock/carrier' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanTimeOffset |

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_MEAN\_SYMBOL\_CLOCK\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated symbol clock error averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in ppm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>Use 'carrier' or 'subblock/carrier' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsMeanSymbolClockError |

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_IQ\_ORIGIN\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated I/Q origin offset averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute in the subblock. This value is expressed in dBc.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK and the RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE attribute to RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSubblockMeanIQOriginOffset|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_IQ\_GAIN\_IMBALANCE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated I/Q gain imbalance averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in dB. The I/Q gain imbalance is the ratio of the amplitude of the I component to the Q component of the I/Q signal being measured in the subblock.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK and the RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE attribute to RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK. Otherwise, this parameter returns NaN, as measurement of this result is currently not supported.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSubblockMeanIQGainImbalance|

# **RFMXLTE\_ATTR\_MODACC\_RESULTS\_SUBBLOCK\_MEAN\_QUADRATURE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the estimated quadrature error averaged over the slots specified by the RFMXLTE\_ATTR\_MODACC\_MEASUREMENT\_LENGTH attribute. This value is expressed in degrees. Quadrature error is a measure of the skewness of the I component with respect to the Q component of the I/Q signal being measured in the subblock.<br><br>This result is valid only when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK and the RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE attribute to RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK. Otherwise, this parameter returns NaN, as measurement of this result is currently not supported.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>Get Function: RFmxLTE\_ModAccGetResultsSubblockMeanQuadratureError|

