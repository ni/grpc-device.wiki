# OFDM ModAcc Attributes
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_MEASUREMENT_ENABLED)
  - [**Averaging**](#ofdm-ModAcc-averaging)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_AVERAGING_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT**](#RFMXWLAN_ATTR_OFDMMODACC_AVERAGING_COUNT)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_TYPE**](#RFMXWLAN_ATTR_OFDMMODACC_AVERAGING_TYPE)
    - [**Vector Averaging**](#vector-averaging)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_VECTOR_AVERAGING_TIME_ALIGNMENT_ENABLED)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_VECTOR_AVERAGING_PHASE_ALIGNMENT_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_MODE**](#RFMXWLAN_ATTR_OFDMMODACC_MEASUREMENT_MODE)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE**](#RFMXWLAN_ATTR_OFDMMODACC_EVM_REFERENCE_DATA_SYMBOLS_MODE)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_EVM\_UNIT**](#RFMXWLAN_ATTR_OFDMMODACC_EVM_UNIT)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE**](#RFMXWLAN_ATTR_OFDMMODACC_ACQUISITION_LENGTH_MODE)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH**](#RFMXWLAN_ATTR_OFDMMODACC_ACQUISITION_LENGTH)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_OFFSET**](#RFMXWLAN_ATTR_OFDMMODACC_MEASUREMENT_OFFSET)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH**](#RFMXWLAN_ATTR_OFDMMODACC_MAXIMUM_MEASUREMENT_LENGTH)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_BURST\_START\_DETECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_BURST_START_DETECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD**](#RFMXWLAN_ATTR_OFDMMODACC_FREQUENCY_ERROR_ESTIMATION_METHOD)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_COMMON_CLOCK_SOURCE_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_AMPLITUDE_TRACKING_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_PHASE_TRACKING_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_SYMBOL_CLOCK_ERROR_CORRECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_SPECTRUM\_INVERTED**](#RFMXWLAN_ATTR_OFDMMODACC_SPECTRUM_INVERTED)
  - [**Channel Estimation**](#channel-estimation)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE**](#RFMXWLAN_ATTR_OFDMMODACC_CHANNEL_ESTIMATION_TYPE)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_CHANNEL_ESTIMATION_SMOOTHING_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_LENGTH**](#RFMXWLAN_ATTR_OFDMMODACC_CHANNEL_ESTIMATION_SMOOTHING_LENGTH)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_L\_LTF\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_CHANNEL_ESTIMATION_L_LTF_ENABLED)
  - [**Power**](#ofdm-ModAcc-power)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_POWER_MEASUREMENT_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES**](#RFMXWLAN_ATTR_OFDMMODACC_POWER_NUMBER_OF_CUSTOM_GATES)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME**](#RFMXWLAN_ATTR_OFDMMODACC_POWER_CUSTOM_GATE_START_TIME)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME**](#RFMXWLAN_ATTR_OFDMMODACC_POWER_CUSTOM_GATE_STOP_TIME)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_MATRIX\_POWER\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_CHANNEL_MATRIX_POWER_ENABLED)
  - [**IQ Impairments**](#iq-impairments)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_ESTIMATION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_IMPAIRMENTS_ESTIMATION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_MODEL**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_IMPAIRMENTS_MODEL)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_GAIN_IMBALANCE_CORRECTION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_QUADRATURE_ERROR_CORRECTION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_TIMING_SKEW_CORRECTION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_PER\_SUBCARRIER\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_IQ_IMPAIRMENTS_PER_SUBCARRIER_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_UNUSED\_TONE\_ERROR\_MASK\_REFERENCE**](#RFMXWLAN_ATTR_OFDMMODACC_UNUSED_TONE_ERROR_MASK_REFERENCE)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_DATA\_DECODING\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_DATA_DECODING_ENABLED)
  - [**Noise Compensation**](#ofdm-ModAcc-noise-compensation)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_NOISE_COMPENSATION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_INPUT\_POWER\_CHECK\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_NOISE_COMPENSATION_INPUT_POWER_CHECK_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_REFERENCE\_LEVEL\_COERCION\_LIMIT**](#RFMXWLAN_ATTR_OFDMMODACC_NOISE_COMPENSATION_REFERENCE_LEVEL_COERCION_LIMIT)
  - [**Optimize Dynamic Range For EVM**](#optimize-dynamic-range-for-evm)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_OPTIMIZE_DYNAMIC_RANGE_FOR_EVM_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_MARGIN**](#RFMXWLAN_ATTR_OFDMMODACC_OPTIMIZE_DYNAMIC_RANGE_FOR_EVM_MARGIN)
  - [**Auto Level**](#ofdm-ModAcc-auto-level)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_AUTO\_LEVEL\_ALLOW\_OVERFLOW**](#RFMXWLAN_ATTR_OFDMMODACC_AUTO_LEVEL_ALLOW_OVERFLOW)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_ALL\_TRACES\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_ALL_TRACES_ENABLED)
  - [**RFMXWLAN\_ATTR\_OFDMMODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXWLAN_ATTR_OFDMMODACC_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#ofdm-ModAcc-results)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_COMPOSITE_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_DATA\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_COMPOSITE_DATA_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_PILOT\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_COMPOSITE_PILOT_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_DATA\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_DATA_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_PILOT\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_PILOT_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_CHAIN_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_DATA\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_CHAIN_DATA_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_PILOT\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_CHAIN_PILOT_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_DATA\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_DATA_RMS_EVM_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_PILOT\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_STREAM_PILOT_RMS_EVM_MEAN)
    - [**Power**](#ofdm-ModAcc-results-power)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_STF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_STF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_STF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_STF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_LTF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_LTF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_LTF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_LTF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_SIG\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_SIG_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_SIG\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_L_SIG_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_RL\_SIG\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_RL_SIG_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_RL\_SIG\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_RL_SIG_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_SIG\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_SIG_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_SIG\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_SIG_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_A\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_SIG_A_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_A\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_SIG_A_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_A\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_SIG_A_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_A\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_SIG_A_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_B\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_SIG_B_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_B\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_SIG_B_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_B\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_SIG_B_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_B\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_SIG_B_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_STF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_STF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_STF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_STF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_GF\_STF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_GF_STF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_GF\_STF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_GF_STF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_STF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_STF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_STF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_STF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_STF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_STF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_STF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_STF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_DLTF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_DLTF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_DLTF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_DLTF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_ELTF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_ELTF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_ELTF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HT_ELTF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_LTF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_LTF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_LTF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_VHT_LTF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_LTF\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_LTF_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_LTF\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_HE_LTF_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_DATA\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_DATA_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_DATA\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_DATA_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PE\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_PE_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PE\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_PE_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PPDU\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_PPDU_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PPDU\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_PPDU_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_CUSTOM\_GATE\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_CUSTOM_GATE_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_CUSTOM\_GATE\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_POWER_CUSTOM_GATE_PEAK_POWER_MAXIMUM)
    - [**Channel Matrix Power**](#channel-matrix-power)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CROSS\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_CROSS_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_POWER\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_USER_POWER_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPECTRAL\_FLATNESS\_MARGIN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SPECTRAL_FLATNESS_MARGIN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPECTRAL\_FLATNESS\_MARGIN\_SUBCARRIER\_INDEX**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SPECTRAL_FLATNESS_MARGIN_SUBCARRIER_INDEX)
    - [**Unused Tone Error**](#unused-tone-error)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_UNUSED\_TONE\_ERROR\_MARGIN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_UNUSED_TONE_ERROR_MARGIN)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_UNUSED\_TONE\_ERROR\_MARGIN\_RU\_INDEX**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_UNUSED_TONE_ERROR_MARGIN_RU_INDEX)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_SYMBOLS\_USED**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_NUMBER_OF_SYMBOLS_USED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NOISE\_COMPENSATION\_APPLIED**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_NOISE_COMPENSATION_APPLIED)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FREQUENCY\_ERROR\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_FREQUENCY_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FREQUENCY\_ERROR\_CCDF\_10\_PERCENT**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_FREQUENCY_ERROR_CCDF_10_PERCENT)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SYMBOL\_CLOCK\_ERROR\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SYMBOL_CLOCK_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RELATIVE\_IQ\_ORIGIN\_OFFSET\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_RELATIVE_IQ_ORIGIN_OFFSET_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_ABSOLUTE\_IQ\_ORIGIN\_OFFSET\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_ABSOLUTE_IQ_ORIGIN_OFFSET_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_GAIN\_IMBALANCE\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_IQ_GAIN_IMBALANCE_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_QUADRATURE\_ERROR\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_IQ_QUADRATURE_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_TIMING\_SKEW\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_IQ_TIMING_SKEW_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RMS\_COMMON\_PHASE\_ERROR\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_RMS_COMMON_PHASE_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RMS\_COMMON\_PILOT\_ERROR\_MEAN**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_RMS_COMMON_PILOT_ERROR_MEAN)
    - [**PPDU Info**](#ofdm-ModAcc-ppdu-info)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PPDU\_TYPE**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_PPDU_TYPE)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_MCS\_INDEX**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_MCS_INDEX)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FEC\_CODING\_TYPE**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_FEC_CODING_TYPE)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RU\_SIZE**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_RU_SIZE)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RU\_OFFSET\_MRU\_INDEX**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_RU_OFFSET_MRU_INDEX)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_USERS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_NUMBER_OF_USERS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_HE\_SIG\_B\_SYMBOLS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_NUMBER_OF_HE_SIG_B_SYMBOLS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_GUARD\_INTERVAL\_TYPE**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_GUARD_INTERVAL_TYPE)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_LTF\_SIZE**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_LTF_SIZE)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_SPACE\_TIME\_STREAMS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_NUMBER_OF_SPACE_TIME_STREAMS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPACE\_TIME\_STREAM\_OFFSET**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SPACE_TIME_STREAM_OFFSET)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_DCM\_ENABLED**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_DCM_ENABLED)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_L\_SIG\_PARITY\_CHECK\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_L_SIG_PARITY_CHECK_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SIG\_CRC\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SIG_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SIG\_B\_CRC\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_SIG_B_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_U\_SIG\_CRC\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_U_SIG_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_EHT\_SIG\_CRC\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_EHT_SIG_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PSDU\_CRC\_STATUS**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_PSDU_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PE\_DURATION**](#RFMXWLAN_ATTR_OFDMMODACC_RESULTS_PE_DURATION)
# **RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enableÂ OFDMModAccÂ measurement for OFDM based standards.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetMeasurementEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetMeasurementEnabled|

# OFDM ModAcc Averaging

# **RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for OFDMModAcc measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAveragingEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetAveragingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the value of the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT attribute as the number of acquisitions over which the results are computed according to the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_TYPE attribute. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAveragingCount<br>Set Function: RFmxWLAN\_OFDMModAccSetAveragingCount|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the averaging type for the OFDMModAcc measurement.<br><br>This attribute is considered only when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE and when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT attribute is to a value greater than 1. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAveragingType<br>Set Function: RFmxWLAN\_OFDMModAccSetAveragingType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_TYPE\_RMS (0)|The OFDMModAcc measurement is performed on I/Q data acquired in each averaging count. The scalar results and traces are linearly averaged over the averaging count. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_TYPE\_VECTOR (5)|The acquired I/Q data is averaged across averaging count after aligning the data in time and phase using the RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED and RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED attributes, respectively. The averaged I/Q data is used for the measurement. Note: You must ensure that the frequency reference is locked between the generator and the analyzer. |

| :- | :- |

# Vector Averaging

# **RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable time alignment for the acquired I/Q data across multiple acquisitions.<br><br>This attribute is considered only when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT attribute to a value greater than 1, and when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_TYPE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_TYPE\_VECTOR. You can set this attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_FALSE when there is no time offset between the acquired I/Q data of all averaging counts. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetVectorAveragingTimeAlignmentEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetVectorAveragingTimeAlignmentEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED\_FALSE (0)|Disables time alignment for the acquired I/Q data across multiple acquisitions. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_TIME\_ALIGNMENT\_ENABLED\_TRUE (1)|Enables time alignment for the acquired I/Q data across multiple acquisitions. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable phase alignment for the acquired I/Q data across multiple acquisitions.<br><br>This attribute is considered only when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_COUNT attribute to a value greater than 1, and when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_TYPE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_TYPE\_VECTOR. You can set this attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_FALSE when there is no phase offset between the acquired I/Q data of all averaging counts. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetVectorAveragingPhaseAlignmentEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetVectorAveragingPhaseAlignmentEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED\_FALSE (0)|Disables phase alignment for the acquired I/Q data across multiple acquisitions. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_VECTOR\_AVERAGING\_PHASE\_ALIGNMENT\_ENABLED\_TRUE (1)|Enables phase alignment for the acquired I/Q data across multiple acquisitions. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the ModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetMeasurementMode<br>Set Function: RFmxWLAN\_OFDMModAccSetMeasurementMode|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_MEASURE (0)|The OFDMModAcc measurement is performed on the acquired signal. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|The OFDMModAcc measurement measures the noise floor of the instrument across the frequency range of interest determined by the carrier frequency and channel bandwidth. In this mode, the measurement expects that the signal generator to be turned off and checks whether no signal power is detected at the RF In port of the analyzer beyond a certain threshold. All scalar results and traces are invalid in this mode. Even if the instrument noise floor is previously calibrated, the measurement performs all the required acquisitions and overwrites any pre-existing noise floor calibration data. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to use an acquired waveform or a reference waveform to create reference data symbols (ideal constellation points) for an EVM computation.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_ACQUIRED\_WAVEFORM.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetEVMReferenceDataSymbolsMode<br>Set Function: RFmxWLAN\_OFDMModAccSetEVMReferenceDataSymbolsMode|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_ACQUIRED\_WAVEFORM (0)|Reference data symbols for an EVM computation are created using the acquired waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_REFERENCE\_DATA\_SYMBOLS\_MODE\_REFERENCE\_WAVEFORM (1)|Reference data symbols for an EVM computation are created using the reference waveform. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_EVM\_UNIT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the unit for EVM results.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_UNIT\_DB.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetEVMUnit<br>Set Function: RFmxWLAN\_OFDMModAccSetEVMUnit|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_UNIT\_PERCENTAGE (0)|The EVM results are returned as a percentage. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_EVM\_UNIT\_DB (1)|The EVM results are returned in dB. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement automatically computes the acquisition length of the waveform based on other OFDMModAcc attributes.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAcquisitionLengthMode<br>Set Function: RFmxWLAN\_OFDMModAccSetAcquisitionLengthMode|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL (0)|Uses the acquisition length specified by the RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO (1)|Computes the acquisition length based on the RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_OFFSET and the RFMXWLAN\_ATTR\_OFDMMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH attributes. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the length of the waveform to be acquired for the OFDMModAcc measurement, when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAcquisitionLength<br>Set Function: RFmxWLAN\_OFDMModAccSetAcquisitionLength|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of data symbols to be ignored from the start of the data field for EVM computation. This value is expressed in symbols.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetMeasurementOffset<br>Set Function: RFmxWLAN\_OFDMModAccSetMeasurementOffset|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of OFDM symbols that the measurement uses to compute EVM. This value is expressed in symbols.<br><br>If the number of available data symbols (n) is greater than the value that you specify (m), the measurement ignores (n-m) symbols from the end of the data field. If you set this attribute to -1, all symbols in the data field are used to compute the EVM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 16.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetMaximumMeasurementLength<br>Set Function: RFmxWLAN\_OFDMModAccSetMaximumMeasurementLength|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_BURST\_START\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement detects a rising edge of a burst in the acquired waveform.<br><br>If you are using an I/Q power edge trigger or digital edge trigger to trigger approximately and consistently at the start of a burst, set this attribute to False. If you are unable to reliably trigger at the start of a burst, set this attribute to True.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_BURST\_START\_DETECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetBurstStartDetectionEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetBurstStartDetectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_BURST\_START\_DETECTION\_ENABLED\_FALSE (0)|Disables detecting a rising edge of a burst in the acquired waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_BURST\_START\_DETECTION\_ENABLED\_TRUE (1)|Enables detecting a rising edge of a burst in the acquired waveform. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the PPDU fields that the measurement uses to estimate the carrier frequency error in the acquired signal.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE\_AND\_PILOTS.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetFrequencyErrorEstimationMethod<br>Set Function: RFmxWLAN\_OFDMModAccSetFrequencyErrorEstimationMethod|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_DISABLED (0)|Carrier frequency error is not computed and the corresponding result is returned as NaN. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_INITIAL\_PREAMBLE (1)|Initial short and long training fields in the PPDU are used. |
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE (2)|Initial short and long training fields along with the SIGnal fields are used. |
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE\_AND\_PILOTS (3)|The initial short and long training fields, SIGnal fields, and the pilot subcarriers in the DATA field are used. |
|RFMXWLAN\_VAL\_OFDMMODACC\_FREQUENCY\_ERROR\_ESTIMATION\_METHOD\_PREAMBLE\_PILOTS\_AND\_DATA (4)|The initial short and long training fields, SIGnal fields, and all the subcarriers in the DATA field are used. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the transmitter uses the same reference clock signal for generating the RF carrier and the symbol clock.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetCommonClockSourceEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetCommonClockSourceEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0)|Specifies that the transmitter does not use a common reference clock. The OFDMModAcc measurement computes the symbol clock error and carrier frequency error independently. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1)|Specifies that the transmitter uses a common reference clock. The OFDMModAcc measurement derives the symbol clock error from the configured center frequency and carrier frequency error. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable pilot-based mean amplitude tracking per OFDM data symbol.<br><br>Amplitude tracking is useful if the mean amplitude of the OFDM symbols in a PPDU varies over time. However, enabling tracking may degrade EVM because of attempts to track random amplitude distortions caused by additive noise and other distortions.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAmplitudeTrackingEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetAmplitudeTrackingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED\_FALSE (0)|Amplitude tracking is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AMPLITUDE\_TRACKING\_ENABLED\_TRUE (1)|Amplitude tracking is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable pilot-based common phase error correction per OFDM data symbol.<br><br>Phase tracking is useful for tracking the phase variation over the modulation symbol caused by the residual frequency offset and phase noise.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetPhaseTrackingEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetPhaseTrackingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED\_FALSE (0)|Phase tracking is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_PHASE\_TRACKING\_ENABLED\_TRUE (1)|Phase tracking is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable symbol clock error correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetSymbolClockErrorCorrectionEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetSymbolClockErrorCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_FALSE (0)|Symbol clock error correction is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_SYMBOL\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_TRUE (1)|Symbol clock error correction is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_SPECTRUM\_INVERTED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the spectrum of the measured signal is inverted. The inversion happens when the I and the Q components of the baseband complex signal are swapped.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_SPECTRUM\_INVERTED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetSpectrumInverted<br>Set Function: RFmxWLAN\_OFDMModAccSetSpectrumInverted|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_SPECTRUM\_INVERTED\_FALSE (0)|The spectrum of the measured signal is not inverted. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_SPECTRUM\_INVERTED\_TRUE (1)|The measured signal is inverted and the measurement corrects the signal by swapping the I and the Q components. |

| :- | :- |

# Channel Estimation

# **RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the fields in the PPDU used to estimate the channel frequency response.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE\_AND\_DATA.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetChannelEstimationType<br>Set Function: RFmxWLAN\_OFDMModAccSetChannelEstimationType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE (0)|The channel is estimated using long training fields (LTFs) in the preamble and the most recently received midamble, if present. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_TYPE\_REFERENCE\_AND\_DATA (1)|The channel is estimated using long training fields (LTFs) in the preamble, the midamble (if present), and the data field. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether smoothing of the channel estimates is performed using a triangular-weighted moving average window across subcarriers.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetChannelEstimationSmoothingEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetChannelEstimationSmoothingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED\_FALSE (0)|Channel smoothing is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED\_TRUE (1)|Channel smoothing is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the length of the triangular-weighted moving window across subcarriers that is used for averaging the channel estimate.<br><br>This attribute is used only when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_SMOOTHING\_ENABLED\_TRUE. The window is always symmetrical about the subcarrier. The length of the window is reduced at the edges in order to keep it symmetrical. For a window length of L, the weights generated are 1, 2, 3, ..., (L+1)/2, ..., 3, 2, 1. For a fully occupied channel bandwidth, valid values are all odd numbers between 1 and half the number of subcarriers in the bandwidth, inclusive. For 802.11ax MU and TB PPDU signals, and 802.11be MU and TB PPDU signals, the valid values are all odd numbers between 1 and the size of the smallest RU.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 5.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetChannelEstimationSmoothingLength<br>Set Function: RFmxWLAN\_OFDMModAccSetChannelEstimationSmoothingLength|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_ESTIMATION\_L\_LTF\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to use the legacy channel estimation field for combining with the reference channel frequency response.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_L\_LTF\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetChannelEstimationLLTFEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetChannelEstimationLLTFEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_L\_LTF\_ENABLED\_FALSE (0)|Channel estimation on L-LTF is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_ESTIMATION\_L\_LTF\_ENABLED\_TRUE (1)|Channel estimation on L-LTF is enabled. |

| :- | :- |

# OFDM ModAcc Power

# **RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether power measurements are performed.<br><br>The measurement computes power of the various fields in the PPDU. Additionally, the measurement also computes power over the custom gates that you configure using RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES, RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME and RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME attributes.<br><br>Refer to ModAcc Power Measurement for more information about power measurements.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_POWER\_MEASUREMENT\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetPowerMeasurementEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetPowerMeasurementEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_POWER\_MEASUREMENT\_ENABLED\_FALSE (0)|Power measurements are disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_POWER\_MEASUREMENT\_ENABLED\_TRUE (1)|Power measurements are enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of custom gates for power measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetPowerNumberOfCustomGates<br>Set Function: RFmxWLAN\_OFDMModAccSetPowerNumberOfCustomGates|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the start time of the custom power gate. This value is expressed in seconds.<br><br>A value of 0 indicates that the start time is the start of the PPDU. <br><br>Use 'gate(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetPowerCustomGateStartTime<br>Set Function: RFmxWLAN\_OFDMModAccSetPowerCustomGateStartTime|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the stop time of the custom power gate, and must be greater than the corresponding RFMXWLAN\_ATTR\_OFDMMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME attribute. This value is expressed in seconds.<br><br>Use 'gate(n)' as the selector string to configure this attribute.<br><br>The default value is 10 microseconds.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetPowerCustomGateStopTime<br>Set Function: RFmxWLAN\_OFDMModAccSetPowerCustomGateStopTime|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_CHANNEL\_MATRIX\_POWER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the channel frequency response matrix power measurements are enabled. This enables cross-power measurements for MIMO signals and user-power measurements for MU signals.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_MATRIX\_POWER\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetChannelMatrixPowerEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetChannelMatrixPowerEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_MATRIX\_POWER\_ENABLED\_FALSE (0)|Channel frequency response matrix power measurements are disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_CHANNEL\_MATRIX\_POWER\_ENABLED\_TRUE (1)|Channel frequency response matrix power measurements are enabled. |

| :- | :- |

# IQ Impairments

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_ESTIMATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the estimation of I/Q gain imbalance, I/Q quadrature error, and I/Q timing skew impairments.<br><br>Refer to IQ Impairments for more information about impairments.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_ESTIMATION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQImpairmentsEstimationEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetIQImpairmentsEstimationEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_ESTIMATION\_ENABLED\_FALSE (0)|I/Q impairments estimation is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_ESTIMATION\_ENABLED\_TRUE (1)|I/Q impairments estimation is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_MODEL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the I/Q impairments model used by the measurement for estimating I/Q impairments.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_MODEL\_TX.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQImpairmentsModel<br>Set Function: RFmxWLAN\_OFDMModAccSetIQImpairmentsModel|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_MODEL\_TX (0)|The measurement assumes that the I/Q impairments are introduced by a transmit DUT. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_MODEL\_RX (1)|The measurement assumes that the I/Q impairments are introduced by a receive DUT. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable I/Q gain imbalance correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQGainImbalanceCorrectionEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetIQGainImbalanceCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_FALSE (0)|I/Q gain imbalance correction is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_GAIN\_IMBALANCE\_CORRECTION\_ENABLED\_TRUE (1)|I/Q gain imbalance correction is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable I/Q quadrature error correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQQuadratureErrorCorrectionEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetIQQuadratureErrorCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_FALSE (0)|I/Q quadrature error correction is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_QUADRATURE\_ERROR\_CORRECTION\_ENABLED\_TRUE (1)|I/Q quadrature error correction is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable I/Q timing skew correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQTimingSkewCorrectionEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetIQTimingSkewCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_FALSE (0)|I/Q timing skew correction is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_TIMING\_SKEW\_CORRECTION\_ENABLED\_TRUE (1)|I/Q timing skew correction is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_IQ\_IMPAIRMENTS\_PER\_SUBCARRIER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to estimate I/Q impairments independently for each subcarrier.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_PER\_SUBCARRIER\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetIQImpairmentsPerSubcarrierEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetIQImpairmentsPerSubcarrierEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_PER\_SUBCARRIER\_ENABLED\_FALSE (0)|Independent estimation of I/Q impairments for each subcarrier is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_IQ\_IMPAIRMENTS\_PER\_SUBCARRIER\_ENABLED\_TRUE (1)|Independent estimation of I/Q impairments for each subcarrier is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_UNUSED\_TONE\_ERROR\_MASK\_REFERENCE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the reference used to create the unused tone error mask for the 802.11ax or 802.11be TB PPDU signals.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_UNUSED\_TONE\_ERROR\_MASK\_REFERENCE\_LIMIT1.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetUnusedToneErrorMaskReference<br>Set Function: RFmxWLAN\_OFDMModAccSetUnusedToneErrorMaskReference|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_UNUSED\_TONE\_ERROR\_MASK\_REFERENCE\_LIMIT1 (0)|Applies the mask corresponding to the case when the transmit power of the DUT is less than or equal to the maximum power of MCS7. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_UNUSED\_TONE\_ERROR\_MASK\_REFERENCE\_LIMIT2 (1)|Applies the mask corresponding to the case when the transmit power of the DUT is more than the maximum power of MCS7. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_DATA\_DECODING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to decode data bits and check for the validity of the cyclic redundancy check (CRC).<br><br>This further enables the check for the validity of SIG-B cyclic redundancy check (CRC) of the 802.11ac PPDU. <br><br>Set the Maximum Measurement Length (symbols) attribute to -1 to decode all symbols. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_DATA\_DECODING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetDataDecodingEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetDataDecodingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_DATA\_DECODING\_ENABLED\_FALSE (0)|Disables data decoding. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_DATA\_DECODING\_ENABLED\_TRUE (1)|Enables data decoding. |

| :- | :- |

# OFDM ModAcc Noise Compensation

# **RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the contribution of the instrument noise is compensated for EVM computation.<br><br>You must measure the noise floor before applying the noise compensation. The instrument noise floor is measured for the RF path used by the OFDMModAcc measurement and cached for future use.<br><br>Supported devices: PXIe-5830/5831/5832/5646/5840/5841.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetNoiseCompensationEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetNoiseCompensationEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables instrument noise compensation for EVM results. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables instrument noise compensation for EVM results. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_INPUT\_POWER\_CHECK\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement checks if any high power signal is present at the RFIn port of the instrument while performing noise floor calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_INPUT\_POWER\_CHECK\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetNoiseCompensationInputPowerCheckEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetNoiseCompensationInputPowerCheckEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_INPUT\_POWER\_CHECK\_ENABLED\_FALSE (0)|Disables the input power check at the RFIn port of the signal analyzer. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_INPUT\_POWER\_CHECK\_ENABLED\_TRUE (1)|Enables the input power check at the RFIn port of the signal analyzer. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_REFERENCE\_LEVEL\_COERCION\_LIMIT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the reference level coercion limit for noise compensation. This value is expressed in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_ENABLED\_TRUE and the RFMXWLAN\_ATTR\_OFDMMODACC\_MEASUREMENT\_MODE attribute to RFMXWLAN\_VAL\_OFDMMODACC\_MEASUREMENT\_MODE\_MEASURE, the measurement attempts to read the noise floor calibration data corresponding to the configured reference level. If the noise floor calibration data corresponding to the configured reference level in the calibration database is not found, then the measurement attempts to read noise floor calibration data from the calibration database for any reference level in the range of the configured reference level plus or minus the coercion limit you set for this attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.5.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetNoiseCompensationReferenceLevelCoercionLimit<br>Set Function: RFmxWLAN\_OFDMModAccSetNoiseCompensationReferenceLevelCoercionLimit|

# Optimize Dynamic Range For EVM

# **RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to optimize the analyzer's dynamic range for the EVM measurement.<br><br>This attribute computes optimum attenuation settings for the analyzer based on the reference level you specify while still avoiding ADC or onboard signal processing (OSP) overflow. When you specify the reference level and you notice an overflow error, you can increase the reference level or specify a margin above the reference level by configuring the RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_MARGIN attribute. <br><br>Supported devices: PXIe-5646/5840/5841.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetOptimizeDynamicRangeForEVMEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetOptimizeDynamicRangeForEVMEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_FALSE (0)|Specifies that the dynamic range is not optimized for EVM measurement. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_TRUE (1)|Specifies that the dynamic range is optimized for EVM measurement. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the margin above the reference level you specify when you set the RFMXWLAN\_ATTR\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_OPTIMIZE\_DYNAMIC\_RANGE\_FOR\_EVM\_ENABLED\_TRUE. This value is expressed in dB.<br><br>When the attribute's value 0, the dynamic range is optimized. When you set a positive value to the attribute, the dynamic range reduces from the optimized dynamic range. You can use this attribute to avoid ADC and onboard signal processing (OSP) overflows. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetOptimizeDynamicRangeForEVMMargin<br>Set Function: RFmxWLAN\_OFDMModAccSetOptimizeDynamicRangeForEVMMargin|

# OFDM ModAcc Auto Level

# **RFMXWLAN\_ATTR\_OFDMMODACC\_AUTO\_LEVEL\_ALLOW\_OVERFLOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the RFmxWLAN\_OFDMModAccAutoLevel function should search for the optimum reference levels while allowing ADC overflow.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDMMODACC\_AUTO\_LEVEL\_ALLOW\_OVERFLOW\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAutoLevelAllowOverflow<br>Set Function: RFmxWLAN\_OFDMModAccSetAutoLevelAllowOverflow|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_AUTO\_LEVEL\_ALLOW\_OVERFLOW\_FALSE (0)|Disables searching for the optimum reference levels while allowing ADC overflow. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_AUTO\_LEVEL\_ALLOW\_OVERFLOW\_TRUE (1)|Enables searching for the optimum reference levels while allowing ADC overflow. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces computed by the OFDMModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetAllTracesEnabled<br>Set Function: RFmxWLAN\_OFDMModAccSetAllTracesEnabled|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the OFDMModAcc measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetNumberOfAnalysisThreads<br>Set Function: RFmxWLAN\_OFDMModAccSetNumberOfAnalysisThreads|

# OFDM ModAcc Results

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of all subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of RMS EVM results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCompositeRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_DATA\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of data-subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of data RMS EVM results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCompositeDataRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_COMPOSITE\_PILOT\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of pilot-subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute is set to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of pilot RMS EVM results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCompositePilotRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of all subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_DATA\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of data-subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of data RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamDataRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_PILOT\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of pilot-subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of pilot RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamPilotRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the chain RMS EVM of all subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of chain RMS EVM results computed for each averaging count. <br><br>Use 'segment(n)/chain(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsChainRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_DATA\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the chain RMS EVM of data subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of data chain RMS EVM results computed for each averaging count. <br><br>Use 'segment(n)/chain(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsChainDataRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CHAIN\_PILOT\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the chain RMS EVM of pilot subcarriers in all OFDM symbols. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of pilot chain RMS EVM results computed for each averaging count. <br><br>Use 'segment(n)/chain(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsChainPilotRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of all subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_DATA\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of data-subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of data RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamDataRMSEVMMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_STREAM\_PILOT\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of pilot-subcarriers in all OFDM symbols for the specified user. This value is expressed as a percentage or in dB.<br><br>This result is applicable for MU PPDU. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of pilot RMS EVM results for the specified user that is computed for each averaging count.<br><br>Use 'user(n)/stream(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserStreamPilotRMSEVMMean|

# OFDM ModAcc Results Power

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_STF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the L-STF or STF field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the L-STF or STF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLSTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_STF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the L-STF or STF field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n Greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the L-STF or STF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLSTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_LTF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the L-LTF or LTF field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n Greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the L-LTF or LTF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLLTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_LTF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the L-LTF or LTF field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n Greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the L-LTF or LTF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLLTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_SIG\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the L-SIG or SIGNAL field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n Greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the L-SIG or SIGNAL field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLSIGAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_L\_SIG\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the L-SIG or SIGNAL field. This value is expressed in dBm.<br><br>This result is not applicable for 802.11n Greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the L-SIG or SIGNAL field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLSIGPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_RL\_SIG\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the RL-SIG field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the RL-SIG field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRLSIGAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_RL\_SIG\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the RL-SIG field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the RL-SIG field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRLSIGPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_SIG\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HT-SIG field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HT-SIG field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTSIGAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_SIG\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HT-SIG field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HT-SIG field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTSIGPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_A\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the VHT-SIG-A field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the VHT-SIG-A field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSIGAAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_A\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the VHT-SIG-A field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the VHT-SIG-A field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSIGAPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_A\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HE-SIG-A field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HE-SIG-A field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESIGAAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_A\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HE-SIG-A field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HE-SIG-A field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESIGAPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_B\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the VHT-SIG-B field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the VHT-SIG-B field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSIGBAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_SIG\_B\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the VHT-SIG-B field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the VHT-SIG-B field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSIGBPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_B\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HE-SIG-B field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HE-SIG-B field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESIGBAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_SIG\_B\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HE-SIG-B field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HE-SIG-B field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESIGBPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_STF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HT-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HT-STF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTSTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_STF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HT-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HT-STF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTSTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_GF\_STF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HT-GF-STF. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HT-GF-STF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTGFSTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_GF\_STF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HT-GF-STF. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n greenfield PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HT-GF-STF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTGFSTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_STF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the VHT-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the VHT-STF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_STF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the VHT-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the VHT-STF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTSTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_STF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HE-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HE-STF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_STF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HE-STF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HE-STF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHESTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_DLTF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HT-DLTF. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HT-DLTF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTDLTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_DLTF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HT-DLTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HT-DLTF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTDLTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_ELTF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HT-ELTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HT-ELTF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTELTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HT\_ELTF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HT-ELTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11n signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HT-ELTF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHTELTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_LTF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the VHT-LTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the VHT-LTF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTLTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_VHT\_LTF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the VHT-LTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ac signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the VHT-LTF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsVHTLTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_LTF\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the HE-LTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the HE-LTF average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHELTFAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_HE\_LTF\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the HE-LTF field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the HE-LTF peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsHELTFPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_DATA\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the data field. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the data field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsDataAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_DATA\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the data field. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the data field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsDataPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PE\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the packet extension field. This value is expressed in dBm.<br><br>This result is applicable for 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the packet extension field average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPEAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PE\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the packet extension field. This value is expressed in dBm.<br><br>This result is applicable only to 802.11ax signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the PE field peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPEPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PPDU\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the PPDU average power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPPDUAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_PPDU\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the PPDU peak power results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPPDUPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_CUSTOM\_GATE\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the custom gate. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the custom gate average power results computed for each averaging count.<br><br>Use 'gate(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCustomGateAveragePowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_POWER\_CUSTOM\_GATE\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the custom gate. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the maximum of the custom gate peak power results computed for each averaging count.<br><br>Use 'gate(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCustomGatePeakPowerMaximum|

# Channel Matrix Power

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_CROSS\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the cross power. The cross power for chain x is the power contribution from streams other than stream x in the chain. This value is expressed in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the cross power results computed for each averaging count.<br><br>Use 'segment(n)/chain(k)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsCrossPowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_USER\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the user power. User power is the frequency domain power measured over subcarriers occupied by a given user. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the user power results computed for each averaging count.<br><br>Use 'user(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUserPowerMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPECTRAL\_FLATNESS\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the spectral flatness margin, which is the minimum of the upper and lower spectral flatness margins. This value is expressed in dB.<br><br>The upper spectral flatness margin is the minimum difference between the upper mask and the spectral flatness across subcarriers. The lower spectral flatness margin is the minimum difference between the spectral flatness and the lower mask across subcarriers. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, the spectral flatness is computed using the mean of the channel frequency response magnitude computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSpectralFlatnessMargin|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPECTRAL\_FLATNESS\_MARGIN\_SUBCARRIER\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the subcarrier index corresponding to the RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPECTRAL\_FLATNESS\_MARGIN result.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSpectralFlatnessMarginSubcarrierIndex|

# Unused Tone Error

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_UNUSED\_TONE\_ERROR\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the unused tone error margin, which is the minimum difference between the unused tone error mask and the unused tone error across 26-tone RUs. This value is expressed in dB.<br><br>This result is applicable only to 802.11ax and 802.11be TB PPDU signals. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, the measurement computes the mean of the unused tone error over each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUnusedToneErrorMargin|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_UNUSED\_TONE\_ERROR\_MARGIN\_RU\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the 26-tone RU index corresponding to the RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_UNUSED\_TONE\_ERROR\_MARGIN result.<br><br>This result is applicable for 802.11ax and 802.11be TB PPDU signals.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUnusedToneErrorMarginRUIndex|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_SYMBOLS\_USED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the number of OFDM symbols used by the measurement.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsNumberOfSymbolsUsed|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NOISE\_COMPENSATION\_APPLIED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|ReturnsÂ whether the noise compensation is applied.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsNoiseCompensationApplied|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_APPLIED\_FALSE (0)|Noise compensation is not applied. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_NOISE\_COMPENSATION\_APPLIED\_TRUE (1)|Noise compensation is applied. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FREQUENCY\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the carrier frequency error of the transmitter. This value is expressed in Hz.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the carrier frequency error results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsFrequencyErrorMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FREQUENCY\_ERROR\_CCDF\_10\_PERCENT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the 10% point of Complementary Cumulative Distribution Function (CCDF) of the absolute frequency error. This value is expressed in Hz.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, the CCDF is computed over each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsFrequencyErrorCCDF10Percent|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SYMBOL\_CLOCK\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the symbol clock error of the transmitter.<br><br>Symbol clock error is the difference between the symbol clocks at the digital-to-analog converter (DAC) of the transmitting device under test (DUT) and the digitizer of the instrument. This value is expressed in parts per million (ppm).<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the symbol clock error results computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSymbolClockErrorMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RELATIVE\_IQ\_ORIGIN\_OFFSET\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the relative I/Q origin offset, which is the ratio of the power of the DC subcarrier to the total power of all the subcarriers. This value is expressed in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the relative I/Q origin offset computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRelativeIQOriginOffsetMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_ABSOLUTE\_IQ\_ORIGIN\_OFFSET\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the absolute I/Q origin offset, which is the power of the DC subcarrier. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the absolute I/Q origin offset computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsAbsoluteIQOriginOffsetMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_GAIN\_IMBALANCE\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q gain imbalance, which is the ratio of the RMS amplitude of the in-phase (I) component of the signal to the RMS amplitude of the quadrature-phase (Q) component of the signal. This value is expressed in dB.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the I/Q gain imbalance results computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsIQGainImbalanceMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_QUADRATURE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q quadrature error, which is a measure of deviation of the phase difference between the quadrature-phase (Q) and the in-phase (I) component of the signal from 90 degrees. This value is expressed in degrees.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the I/Q quadrature error results computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsIQQuadratureErrorMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_IQ\_TIMING\_SKEW\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q timing skew, which is the difference between the group delay of the in-phase (I) and quadrature (Q) components of the signal. This value is expressed in seconds.<br><br>When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the I/Q timing skew computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsIQTimingSkewMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RMS\_COMMON\_PHASE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS common phase error.<br><br>Common phase error for an OFDM symbol is the average phase deviation of the pilot-subcarriers from their ideal phase. RMS Common Phase Error is the RMS of common phase error of all OFDM symbols. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the RMS common phase error computed for each averaging count.<br><br>Refer to Common Pilot Error in OFDM Standards for more information.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRMSCommonPhaseErrorMean|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RMS\_COMMON\_PILOT\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS common pilot error. This value is expressed as a percentage.<br><br>Common pilot error for an OFDM symbol is the correlation of the received pilot subcarrier QAM symbols with their ideal values. RMS Common Pilot Error is the RMS of 1 minus common pilot error for all OFDM symbols. When you set the RFMXWLAN\_ATTR\_OFDMMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDMMODACC\_AVERAGING\_ENABLED\_TRUE, this attribute returns the mean of the RMS common pilot error computed for each averaging count.<br><br>Refer to Common Pilot Error in OFDM Standards for more information.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRMSCommonPilotErrorMean|

# OFDM ModAcc PPDU Info

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PPDU\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the PPDU type of the measured signal.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPPDUType|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_MCS\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the MCS index or the data rate of the measured signal.<br><br>The MCS index or data rate for various standard signals are decoded as follows:<br><br>StandardField 802.11a, 802.11j, 802.11p The data rate is decoded from the SIGNAL field. 802.11n The MCS index is decoded from the HT-SIG field. 802.11ac SU The MCS index is decoded from the VHT-SIG-A field. 802.11ac MU The MCS index is decoded from the VHT-SIG-B field. 802.11ax SU and Extended Range SU PPDU The MCS index is decoded from the HE-SIG-A field. 802.11ax MU PPDU The MCS index is decoded from the HE-SIG-B field. 802.11be MU PPDU The MCS index is decoded from the EHT-SIG field. <br><br>For 802.11a, 802.11j, and 802.11p signals, the following MCS indices corresponds to their data rates:<br><br>MCSData Rate 0 1.5 Mbps, 3 Mbps, and 6 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 1 2.25 Mbps, 4.5 Mbps, and 9 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 2 3 Mbps, 6 Mbps, and 12 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 3 4.5 Mbps, 9 Mbps, and 18 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 4 6 Mbps, 12 Mbps, and 24 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 5 9 Mbps, 18 Mbps, and 36 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 6 12 Mbps, 24 Mbps, and 48 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. 7 13.5 Mbps, 27 Mbps, and 54 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>For 802.11ax or 802.11be TB PPDU signals, this attribute returns the same value as the RFMXWLAN\_ATTR\_OFDM\_MCS\_INDEX attribute.<br><br>Use 'user(n)' as the selector string for MU PPDU signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsMCSIndex|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_FEC\_CODING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the FEC coding type for a specified user.<br><br>Use 'user(n)' as the selector string to read this result for MU and TB PPDU signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsFECCodingType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_FEC\_CODING\_TYPE\_BCC (0)|Indicates that the FEC coding type is BCC. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_FEC\_CODING\_TYPE\_LDPC (1)|Indicates that the FEC coding type is LDPC. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RU\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the RU or the MRU size.<br><br>This result is applicable for 802.11ax MU, extended range SU, and TB PPDU signals, and 802.11be MU and TB PPDU signals. For 802.11ax MU PPDU signals, this value is decoded from the HE-SIG-B field. For 802.11ax extended range SU PPDU signals, this value is decoded from the HE-SIG-A field. For 802.11be MU PPDU signals, this value is decoded from the EHT-SIG field. For 802.11ax or 802.11be TB PPDU signals, this attribute returns the same value as the RFMXWLAN\_ATTR\_OFDM\_RU\_SIZE attribute.<br><br>Use 'user(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRUSize|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_RU\_OFFSET\_MRU\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the location of RU or MRU for a user. If an RU is detected, the RU Offset is in terms of the index of a 26-tone RU, assuming the entire bandwidth is composed of 26-tone RUs.<br><br>If an MRU is detected, the MRU Index is as defined in the Table 36-8 to Table 36-15 of IEEE P802.11be/D1.3.<br><br>This result is applicable for 802.11ax MU and TB PPDU signals, and 802.11be MU and TB PPDU signals. For 802.11ax MU PPDU signals, this value is decoded from the HE-SIG-B field. For 802.11be MU PPDU signals, this value is decoded from the EHT-SIG field. For 802.11ax or 802.11be TB PPDU signals, this attribute returns the same value as the RFMXWLAN\_ATTR\_OFDM\_RU\_OFFSET\_MRU\_INDEX attribute.<br><br>Use 'user(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsRUOffset|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_USERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the number of users.<br><br>For 802.11ac MU PPDU signals, this value is decoded from the VHT-SIG-A field. For 802.11ax MU PPDU signals, this value is derived from the HE-SIG-B field. For 802.11be MU PPDU signals, this value is decoded from the EHT-SIG field.<br><br>For all other PPDUs, this attribute returns 1. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsNumberOfUsers|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_HE\_SIG\_B\_SYMBOLS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the number of HE-SIG-B symbols.<br><br>This result is applicable only to 802.11ax MU PPDU signals, and is decoded from the HE-SIG-A field.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsNumberOfHESIGBSymbols|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_GUARD\_INTERVAL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the size of the guard interval of OFDM symbols.<br><br>This result is always 1/4 for 802.11a, 802.11j, and 802.11p signals. The value is decoded for various standards as follows: <br><br>For 802.11ax or 802.11be TB PPDU signals, the attribute returns the same value as the RFMXWLAN\_ATTR\_OFDM\_GUARD\_INTERVAL\_TYPE attribute. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Standards Fields <br><br>802.11n The guard interval type is decoded from HT-SIG field. <br><br>802.11ac The guard interval type is decoded from VHT-SIG-A field. <br><br>802.11ax The guard interval type is decoded from HE-SIG-A field. <br><br>802.11be The guard interval type is decoded from EHT-SIG field. <br><br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsGuardIntervalType|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_LTF\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the HE-LTF size or EHT-LTF size when you set the RFMXWLAN\_ATTR\_STANDARD attribute to RFMXWLAN\_VAL\_STANDARD\_802\_11\_AX or RFMXWLAN\_VAL\_STANDARD\_802\_11\_BE, respectively.<br><br>This result is applicable only to 802.11ax and 802.11be signals. This value is decoded from the HE-SIG-A field when you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11ax and from the EHT-SIG field when you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11be. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLTFSize|
|**Values:**||

|FMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_NOT\_APPLICABLE (-1)|Indicates that the LTF Size is invalid for the current waveform. |
| :- | :- |
|FMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_4X (0)|Indicates that the LTF Size is 4x. |
|FMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_2X (1)|Indicates that the LTF Size is 2x. |
|FMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_1X (2)|Indicates that the LTF Size is 1x. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_NUMBER\_OF\_SPACE\_TIME\_STREAMS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the number of space time streams.<br><br>The value is decoded for various standards as follows:<br><br>For all other configurations, the attribute returns the value of 1.<br><br>Use 'user(n)' as the selector string to read this result.<br><br>Standard Derivation <br><br>802.11n Derived from the MCS field and STBC field of the HT-SIG. <br><br>802.11ac Derived from the NSTS field of the VHT-SIG-A. <br><br>802.11ax Derived from the HE-SIG-A for HE SU PPDU and HE Extended Range PPDU. Derived from the HE-SIG-B for HE MU PPDU. <br><br>802.11be Derived from the EHT-SIG for EHT MU PPDU. <br><br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsNumberOfSpaceTimeStreams|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SPACE\_TIME\_STREAM\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the space time stream offset. This attribute is applicable only to 802.11ax and 802.11be signals.<br><br>Use 'user(n)' as the selector string to read this result.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSpaceTimeStreamOffset|

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_DCM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether DCM is enabled for a specified user.<br><br>Use 'user(n)' as the selector string to read this result for 802.11ax MU and TB PPDU signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsDCMEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_DCM\_ENABLED\_FALSE (0)|Indicates that DCM is disabled for the specified user. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_DCM\_ENABLED\_TRUE (1)|Indicates that DCM is enabled for the specified user. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_L\_SIG\_PARITY\_CHECK\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the parity check has passed either for the SIGNAL field of the 802.11a/g waveform or for the L-SIG field of the 802.11n/802.11ac/802.11ax/802.11be waveforms.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsLSIGParityCheckStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_L\_SIG\_PARITY\_CHECK\_STATUS\_NOT\_APPLICABLE (-1)|Returns that the parity check is invalid for the current waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_L\_SIG\_PARITY\_CHECK\_STATUS\_FAIL (0)|Returns that the parity check failed. |
|RFMXWLAN\_VAL\_OFDMMODACC\_L\_SIG\_PARITY\_CHECK\_STATUS\_PASS (1)|Returns that the parity check passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SIG\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the cyclic redundancy check (CRC) has passed either for the HT-SIG field of the 802.11n waveform, for the VHT-SIG-A field of the 802.11ac waveform, or for the HE-SIG-A field of the 802.11ax waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSIGCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_CRC\_STATUS\_NOT\_APPLICABLE (-1)|Returns that the SIG CRC is invalid for the current waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_CRC\_STATUS\_FAIL (0)|Returns that the SIG CRC failed. |
|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_CRC\_STATUS\_PASS (1)|Returns that the SIG CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_SIG\_B\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the cyclic redundancy check (CRC) has passed for the HE-SIG-B field of the 802.11ax MU PPDU waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsSIGBCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_B\_CRC\_STATUS\_NOT\_APPLICABLE (-1)|Returns that the SIG-B CRC is invalid for the current waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_B\_CRC\_STATUS\_FAIL (0)|Returns that the SIG-B CRC failed. |
|RFMXWLAN\_VAL\_OFDMMODACC\_SIG\_B\_CRC\_STATUS\_PASS (1)|Returns that the SIG-B CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_U\_SIG\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the cyclic redundancy check (CRC) has passed for the U-SIG field of the 802.11be waveform.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsUSIGCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_U\_SIG\_CRC\_STATUS\_NOT\_APPLICABLE (-1)|Returns that the U-SIG CRC is invalid for the current waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_U\_SIG\_CRC\_STATUS\_FAIL (0)|Returns that the U-SIG CRC failed. |
|RFMXWLAN\_VAL\_OFDMMODACC\_U\_SIG\_CRC\_STATUS\_PASS (1)|Returns that the U-SIG CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_EHT\_SIG\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the cyclic redundancy check (CRC) has passed for the EHT-SIG field of the 802.11be waveform.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsEHTSIGCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_EHT\_SIG\_CRC\_STATUS\_NOT\_APPLICABLE (-1)|Returns that the EHT-SIG CRC is invalid for the current waveform. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_EHT\_SIG\_CRC\_STATUS\_FAIL (0)|Returns that the EHT-SIG CRC failed. |
|RFMXWLAN\_VAL\_OFDMMODACC\_EHT\_SIG\_CRC\_STATUS\_PASS (1)|Returns that the EHT-SIG CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PSDU\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Indicates whether the cyclic redundancy check (CRC) of the received decoded PLCP service data unit (PSDU) has passed.<br><br>The measurement calculates the CRC over the decoded bits, excluding the last 32 bits of each MAC Protocol Data Unit (MPDU). The measurement first compares this value with the CRC value in the received payload, which is represented by the last 32 bits of the MPDU and then aggregates the values. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPSDUCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_OFDMMODACC\_PSDU\_CRC\_STATUS\_FAIL (0)|Indicates that the PSDU CRC failed. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDMMODACC\_PSDU\_CRC\_STATUS\_PASS (1)|Indicates that the PSDU CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDMMODACC\_RESULTS\_PE\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the duration of the packet extension field for the 802.11ax and 802.11be signals. This value is expressed in seconds.<br><br>This result is applicable only when you set the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_TRUE. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_OFDMModAccGetResultsPEDuration|

