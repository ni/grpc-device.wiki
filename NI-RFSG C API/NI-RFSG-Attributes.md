# Attributes
  - [**Arb**](#arb)
    - [**Advanced**](#arb-advanced)
      - [**NIRFSG\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**](#NIRFSG_ATTR_COMPENSATE_FOR_FILTER_GROUP_DELAY)
      - [**NIRFSG\_ATTR\_ARB\_DIGITAL\_GAIN**](#NIRFSG_ATTR_ARB_DIGITAL_GAIN)
      - [**NIRFSG\_ATTR\_OVERFLOW\_ERROR\_REPORTING**](#NIRFSG_ATTR_OVERFLOW_ERROR_REPORTING)
    - [**NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY**](#NIRFSG_ATTR_ARB_CARRIER_FREQUENCY)
    - [**NIRFSG\_ATTR\_ARB\_POWER**](#NIRFSG_ATTR_ARB_POWER)
    - [**Data Transfer**](#data-transfer)
      - [**Advanced**](#data-transfer-advanced)
        - [**NIRFSG\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**](#NIRFSG_ATTR_HOST_DMA_BUFFER_SIZE)
        - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_IN\_FLIGHT\_READS**](#NIRFSG_ATTR_DATA_TRANSFER_MAXIMUM_IN_FLIGHT_READS)
        - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_PREFERRED\_PACKET\_SIZE**](#NIRFSG_ATTR_DATA_TRANSFER_PREFERRED_PACKET_SIZE)
      - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**](#NIRFSG_ATTR_DATA_TRANSFER_BLOCK_SIZE)
      - [**NIRFSG\_ATTR\_DIRECT\_DOWNLOAD**](#NIRFSG_ATTR_DIRECT_DOWNLOAD)
      - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**](#NIRFSG_ATTR_DATA_TRANSFER_MAXIMUM_BANDWIDTH)
      - [**Streaming**](#streaming)
        - [**NIRFSG\_ATTR\_STREAMING\_SPACE\_AVAILABLE\_IN\_WAVEFORM**](#NIRFSG_ATTR_STREAMING_SPACE_AVAILABLE_IN_WAVEFORM)
        - [**NIRFSG\_ATTR\_STREAMING\_ENABLED**](#NIRFSG_ATTR_STREAMING_ENABLED)
        - [**NIRFSG\_ATTR\_STREAMING\_WAVEFORM\_NAME**](#NIRFSG_ATTR_STREAMING_WAVEFORM_NAME)
        - [**NIRFSG\_ATTR\_STREAMING\_WRITE\_TIMEOUT**](#NIRFSG_ATTR_STREAMING_WRITE_TIMEOUT)
    - [**NIRFSG\_ATTR\_DIGITAL\_EQUALIZATION\_ENABLED**](#NIRFSG_ATTR_DIGITAL_EQUALIZATION_ENABLED)
    - [**NIRFSG\_ATTR\_DIGITAL\_PATTERN**](#NIRFSG_ATTR_DIGITAL_PATTERN)
    - [**NIRFSG\_ATTR\_GENERATION\_MODE**](#NIRFSG_ATTR_GENERATION_MODE)
    - [**NIRFSG\_ATTR\_IQ\_RATE**](#NIRFSG_ATTR_IQ_RATE)
    - [**NIRFSG\_ATTR\_IQ\_SWAP\_ENABLED**](#NIRFSG_ATTR_IQ_SWAP_ENABLED)
    - [**NIRFSG\_ATTR\_MEMORY\_SIZE**](#NIRFSG_ATTR_MEMORY_SIZE)
    - [**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED**](#NIRFSG_ATTR_PHASE_CONTINUITY_ENABLED)
    - [**NIRFSG\_ATTR\_ARB\_PRE\_FILTER\_GAIN**](#NIRFSG_ATTR_ARB_PRE_FILTER_GAIN)
    - [**Pulse Shaping**](#pulse-shaping)
      - [**NIRFSG\_ATTR\_ARB\_FILTER\_TYPE**](#NIRFSG_ATTR_ARB_FILTER_TYPE)
      - [**NIRFSG\_ATTR\_ARB\_FILTER\_RAISED\_COSINE\_ALPHA**](#NIRFSG_ATTR_ARB_FILTER_RAISED_COSINE_ALPHA)
      - [**NIRFSG\_ATTR\_ARB\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**](#NIRFSG_ATTR_ARB_FILTER_ROOT_RAISED_COSINE_ALPHA)
    - [**NIRFSG\_ATTR\_SELECTED\_SCRIPT**](#NIRFSG_ATTR_SELECTED_SCRIPT)
    - [**NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH**](#NIRFSG_ATTR_SIGNAL_BANDWIDTH)
    - [**NIRFSG\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**](#NIRFSG_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SOFTWARE\_SCALING\_FACTOR**](#NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR)
    - [**Waveform Attributes**](#waveform-attributes)
      - [**NIRFSG\_ATTR\_WAVEFORM\_IQ\_RATE**](#NIRFSG_ATTR_WAVEFORM_IQ_RATE)
      - [**NIRFSG\_ATTR\_WAVEFORM\_PAPR**](#NIRFSG_ATTR_WAVEFORM_PAPR)
      - [**NIRFSG\_ATTR\_WAVEFORM\_RUNTIME\_SCALING**](#NIRFSG_ATTR_WAVEFORM_RUNTIME_SCALING)
      - [**NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**](#NIRFSG_ATTR_WAVEFORM_RF_BLANKING)
      - [**NIRFSG\_ATTR\_WAVEFORM\_SIGNAL\_BANDWIDTH**](#NIRFSG_ATTR_WAVEFORM_SIGNAL_BANDWIDTH)
    - [**Waveform Capabilities**](#waveform-capabilities)
      - [**NIRFSG\_ATTR\_ARB\_MAX\_NUMBER\_WAVEFORMS**](#NIRFSG_ATTR_ARB_MAX_NUMBER_WAVEFORMS)
      - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MAX**](#NIRFSG_ATTR_ARB_WAVEFORM_SIZE_MAX)
      - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MIN**](#NIRFSG_ATTR_ARB_WAVEFORM_SIZE_MIN)
      - [**NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM**](#NIRFSG_ATTR_ARB_SELECTED_WAVEFORM)
      - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_QUANTUM**](#NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT**](#NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT\_IS\_FINITE**](#NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT_IS_FINITE)
    - [**Write Waveform Burst Detection**](#write-waveform-burst-detection)
      - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION)
      - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_BURST\_TIME**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_BURST_TIME)
      - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_QUIET_TIME)
      - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE)
      - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_POWER\_THRESHOLD**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_POWER_THRESHOLD)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION**](#NIRFSG_ATTR_WRITE_WAVEFORM_NORMALIZATION)
  - [**Clock**](#clock)
    - [**Advanced**](#clock-advanced)
      - [**NIRFSG\_ATTR\_ARB\_OSCILLATOR\_PHASE\_DAC\_VALUE**](#NIRFSG_ATTR_ARB_OSCILLATOR_PHASE_DAC_VALUE)
    - [**NIRFSG\_ATTR\_ARB\_ONBOARD\_SAMPLE\_CLOCK\_MODE**](#NIRFSG_ATTR_ARB_ONBOARD_SAMPLE_CLOCK_MODE)
    - [**NIRFSG\_ATTR\_ARB\_SAMPLE\_CLOCK\_RATE**](#NIRFSG_ATTR_ARB_SAMPLE_CLOCK_RATE)
    - [**NIRFSG\_ATTR\_ARB\_SAMPLE\_CLOCK\_SOURCE**](#NIRFSG_ATTR_ARB_SAMPLE_CLOCK_SOURCE)
    - [**NIRFSG\_ATTR\_PXI\_CHASSIS\_CLK10\_SOURCE**](#NIRFSG_ATTR_PXI_CHASSIS_CLK10_SOURCE)
    - [**NIRFSG\_ATTR\_EXPORTED\_REF\_CLOCK\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_REF_CLOCK_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_REF\_CLOCK\_RATE**](#NIRFSG_ATTR_REF_CLOCK_RATE)
    - [**NIRFSG\_ATTR\_REF\_CLOCK\_SOURCE**](#NIRFSG_ATTR_REF_CLOCK_SOURCE)
  - [**Configuration List**](#configuration-list)
    - [**NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST**](#NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST)
    - [**NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST\_STEP**](#NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_IS\_DONE**](#NIRFSG_ATTR_CONFIGURATION_LIST_IS_DONE)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_REPEAT**](#NIRFSG_ATTR_CONFIGURATION_LIST_REPEAT)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_IN\_PROGRESS**](#NIRFSG_ATTR_CONFIGURATION_LIST_STEP_IN_PROGRESS)
  - [**De Embedding**](#de-embedding)
    - [**NIRFSG\_ATTR\_DEEMBEDDING\_TYPE**](#NIRFSG_ATTR_DEEMBEDDING_TYPE)
    - [**NIRFSG\_ATTR\_DEEMBEDDING\_SELECTED\_TABLE**](#NIRFSG_ATTR_DEEMBEDDING_SELECTED_TABLE)
    - [**NIRFSG\_ATTR\_DEEMBEDDING\_GAIN**](#NIRFSG_ATTR_DEEMBEDDING_GAIN)
  - [**Device Characteristics**](#device-characteristics)
    - [**NIRFSG\_ATTR\_AE\_TEMPERATURE**](#NIRFSG_ATTR_AE_TEMPERATURE)
    - [**NIRFSG\_ATTR\_ARB\_TEMPERATURE**](#NIRFSG_ATTR_ARB_TEMPERATURE)
    - [**NIRFSG\_ATTR\_DEVICE\_TEMPERATURE**](#NIRFSG_ATTR_DEVICE_TEMPERATURE)
    - [**NIRFSG\_ATTR\_FPGA\_TEMPERATURE**](#NIRFSG_ATTR_FPGA_TEMPERATURE)
    - [**NIRFSG\_ATTR\_LO\_TEMPERATURE**](#NIRFSG_ATTR_LO_TEMPERATURE)
    - [**NIRFSG\_ATTR\_MODULE\_POWER\_CONSUMPTION**](#NIRFSG_ATTR_MODULE_POWER_CONSUMPTION)
    - [**NIRFSG\_ATTR\_MODULE\_REVISION**](#NIRFSG_ATTR_MODULE_REVISION)
    - [**Options**](#options)
      - [**NIRFSG\_ATTR\_FAST\_TUNING\_OPTION**](#NIRFSG_ATTR_FAST_TUNING_OPTION)
    - [**NIRFSG\_ATTR\_SERIAL\_NUMBER**](#NIRFSG_ATTR_SERIAL_NUMBER)
    - [**NIRFSG\_ATTR\_TEMPERATURE\_READ\_INTERVAL**](#NIRFSG_ATTR_TEMPERATURE_READ_INTERVAL)
  - [**Device Specific**](#device-specific)
    - [**Vector Signal Transceiver**](#vector-signal-transceiver)
      - [**Device Characteristics**](#device-specific-device-characteristics)
        - [**NIRFSG\_ATTR\_FPGA\_BITFILE\_PATH**](#NIRFSG_ATTR_FPGA_BITFILE_PATH)
        - [**NIRFSG\_ATTR\_FPGA\_TARGET\_NAME**](#NIRFSG_ATTR_FPGA_TARGET_NAME)
      - [**Events**](#device-specific-events)
        - [**NIRFSG\_ATTR\_EVENTS\_DELAY**](#NIRFSG_ATTR_EVENTS_DELAY)
      - [**IQ Out Port**](#iq-out-port)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_CARRIER\_FREQUENCY**](#NIRFSG_ATTR_IQ_OUT_PORT_CARRIER_FREQUENCY)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_COMMON\_MODE\_OFFSET**](#NIRFSG_ATTR_IQ_OUT_PORT_COMMON_MODE_OFFSET)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_LEVEL**](#NIRFSG_ATTR_IQ_OUT_PORT_LEVEL)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_LOAD\_IMPEDANCE**](#NIRFSG_ATTR_IQ_OUT_PORT_LOAD_IMPEDANCE)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_OFFSET**](#NIRFSG_ATTR_IQ_OUT_PORT_OFFSET)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TEMPERATURE**](#NIRFSG_ATTR_IQ_OUT_PORT_TEMPERATURE)
        - [**NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TERMINAL\_CONFIGURATION**](#NIRFSG_ATTR_IQ_OUT_PORT_TERMINAL_CONFIGURATION)
      - [**Signal Path**](#device-specific-vector-signal-transceiver-signal-path)
        - [**NIRFSG\_ATTR\_ABSOLUTE\_DELAY**](#NIRFSG_ATTR_ABSOLUTE_DELAY)
        - [**NIRFSG\_ATTR\_INTERPOLATION\_DELAY**](#NIRFSG_ATTR_INTERPOLATION_DELAY)
        - [**NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE**](#NIRFSG_ATTR_LO_FREQUENCY_STEP_SIZE)
        - [**NIRFSG\_ATTR\_LO\_VCO\_FREQUENCY\_STEP\_SIZE**](#NIRFSG_ATTR_LO_VCO_FREQUENCY_STEP_SIZE)
        - [**NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED**](#NIRFSG_ATTR_LO_PLL_FRACTIONAL_MODE_ENABLED)
        - [**NIRFSG\_ATTR\_LO\_SOURCE**](#NIRFSG_ATTR_LO_SOURCE)
        - [**NIRFSG\_ATTR\_OUTPUT\_PORT**](#NIRFSG_ATTR_OUTPUT_PORT)
        - [**NIRFSG\_ATTR\_RELATIVE\_DELAY**](#NIRFSG_ATTR_RELATIVE_DELAY)
        - [**NIRFSG\_ATTR\_RF\_BLANKING\_SOURCE**](#NIRFSG_ATTR_RF_BLANKING_SOURCE)
        - [**NIRFSG\_ATTR\_SELECTED\_PORTS**](#NIRFSG_ATTR_SELECTED_PORTS)
        - [**NIRFSG\_ATTR\_AVAILABLE\_PORTS**](#NIRFSG_ATTR_AVAILABLE_PORTS)
      - [**Triggers**](#device-specific-vector-signal-transceiver-triggers)
        - [**NIRFSG\_ATTR\_SYNC\_SAMPLE\_CLOCK\_DIST\_LINE**](#NIRFSG_ATTR_SYNC_SAMPLE_CLOCK_DIST_LINE)
        - [**NIRFSG\_ATTR\_SYNC\_SAMPLE\_CLOCK\_MASTER**](#NIRFSG_ATTR_SYNC_SAMPLE_CLOCK_MASTER)
        - [**NIRFSG\_ATTR\_SYNC\_SCRIPT\_TRIGGER\_DIST\_LINE**](#NIRFSG_ATTR_SYNC_SCRIPT_TRIGGER_DIST_LINE)
        - [**NIRFSG\_ATTR\_SYNC\_SCRIPT\_TRIGGER\_MASTER**](#NIRFSG_ATTR_SYNC_SCRIPT_TRIGGER_MASTER)
        - [**NIRFSG\_ATTR\_SYNC\_START\_TRIGGER\_DIST\_LINE**](#NIRFSG_ATTR_SYNC_START_TRIGGER_DIST_LINE)
        - [**NIRFSG\_ATTR\_SYNC\_START\_TRIGGER\_MASTER**](#NIRFSG_ATTR_SYNC_START_TRIGGER_MASTER)
      - [**Upconverter**](#device-specific-vector-signal-transceiver-upconverter)
        - [**NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET**](#NIRFSG_ATTR_UPCONVERTER_FREQUENCY_OFFSET)
  - [**Events**](#events)
    - [**NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_SETTLED\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_CONFIGURATION_SETTLED_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_CONFIGURATION\_SETTLED\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_CONFIGURATION_SETTLED_EVENT_TERMINAL_NAME)
    - [**NIRFSG\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_DONE_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_DONE_EVENT_TERMINAL_NAME)
    - [**Marker**](#marker)
      - [**NIRFSG\_ATTR\_MARKER\_EVENT\_OUTPUT\_BEHAVIOR**](#NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR)
      - [**NIRFSG\_ATTR\_EXPORTED\_MARKER\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_MARKER_EVENT_OUTPUT_TERMINAL)
      - [**Pulse**](#pulse)
        - [**NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH\_UNITS**](#NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH_UNITS)
        - [**NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH**](#NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH)
      - [**NIRFSG\_ATTR\_MARKER\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_MARKER_EVENT_TERMINAL_NAME)
      - [**Toggle**](#toggle)
        - [**NIRFSG\_ATTR\_MARKER\_EVENT\_TOGGLE\_INITIAL\_STATE**](#NIRFSG_ATTR_MARKER_EVENT_TOGGLE_INITIAL_STATE)
    - [**NIRFSG\_ATTR\_EXPORTED\_STARTED\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_STARTED_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSG\_ATTR\_STARTED\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_STARTED_EVENT_TERMINAL_NAME)
    - [**Timer**](#timer)
      - [**NIRFSG\_ATTR\_TIMER\_EVENT\_INTERVAL**](#NIRFSG_ATTR_TIMER_EVENT_INTERVAL)
  - [**External_calibration**](#external_calibration)
    - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_TEMPERATURE**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_TEMPERATURE)
    - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_RECOMMENDED\_INTERVAL**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_RECOMMENDED_INTERVAL)
  - [**Inherent_ivi_attributes**](#inherent_ivi_attributes)
    - [**Advanced_session_information**](#advanced_session_information)
      - [**NIRFSG\_ATTR\_LOGICAL\_NAME**](#NIRFSG_ATTR_LOGICAL_NAME)
      - [**NIRFSG\_ATTR\_IO\_RESOURCE\_DESCRIPTOR**](#NIRFSG_ATTR_IO_RESOURCE_DESCRIPTOR)
      - [**NIRFSG\_ATTR\_DRIVER\_SETUP**](#NIRFSG_ATTR_DRIVER_SETUP)
    - [**Driver_capabilities**](#driver_capabilities)
      - [**NIRFSG\_ATTR\_GROUP\_CAPABILITIES**](#NIRFSG_ATTR_GROUP_CAPABILITIES)
      - [**NIRFSG\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**](#NIRFSG_ATTR_SUPPORTED_INSTRUMENT_MODELS)
    - [**Driver_identification**](#driver_identification)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_DESCRIPTION)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**](#NIRFSG_ATTR_SPECIFIC_DRIVER_PREFIX)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**](#NIRFSG_ATTR_SPECIFIC_DRIVER_VENDOR)
      - [**NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_REVISION**](#NIRFSG_ATTR_SPECIFIC_DRIVER_REVISION)
    - [**Instrument_identification**](#instrument_identification)
      - [**NIRFSG\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**](#NIRFSG_ATTR_INSTRUMENT_FIRMWARE_REVISION)
      - [**NIRFSG\_ATTR\_INSTRUMENT\_MANUFACTURER**](#NIRFSG_ATTR_INSTRUMENT_MANUFACTURER)
      - [**NIRFSG\_ATTR\_INSTRUMENT\_MODEL**](#NIRFSG_ATTR_INSTRUMENT_MODEL)
    - [**User_options**](#user_options)
      - [**NIRFSG\_ATTR\_CACHE**](#NIRFSG_ATTR_CACHE)
      - [**NIRFSG\_ATTR\_INTERCHANGE\_CHECK**](#NIRFSG_ATTR_INTERCHANGE_CHECK)
      - [**NIRFSG\_ATTR\_QUERY\_INSTRUMENT\_STATUS**](#NIRFSG_ATTR_QUERY_INSTRUMENT_STATUS)
      - [**NIRFSG\_ATTR\_RANGE\_CHECK**](#NIRFSG_ATTR_RANGE_CHECK)
      - [**NIRFSG\_ATTR\_RECORD\_COERCIONS**](#NIRFSG_ATTR_RECORD_COERCIONS)
      - [**NIRFSG\_ATTR\_SIMULATE**](#NIRFSG_ATTR_SIMULATE)
  - [**Iq_impairment**](#iq_impairment)
    - [**NIRFSG\_ATTR\_IQ\_IMPAIRMENT\_ENABLED**](#NIRFSG_ATTR_IQ_IMPAIRMENT_ENABLED)
    - [**NIRFSG\_ATTR\_IQ\_GAIN\_IMBALANCE**](#NIRFSG_ATTR_IQ_GAIN_IMBALANCE)
    - [**NIRFSG\_ATTR\_IQ\_I\_OFFSET**](#NIRFSG_ATTR_IQ_I_OFFSET)
    - [**NIRFSG\_ATTR\_IQ\_SKEW**](#NIRFSG_ATTR_IQ_SKEW)
    - [**NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS**](#NIRFSG_ATTR_IQ_OFFSET_UNITS)
    - [**NIRFSG\_ATTR\_IQ\_Q\_OFFSET**](#NIRFSG_ATTR_IQ_Q_OFFSET)
  - [**Load_configurations**](#load_configurations)
    - [**NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_LOAD\_OPTIONS**](#NIRFSG_ATTR_LOAD_CONFIGURATIONS_FROM_FILE_LOAD_OPTIONS)
    - [**NIRFSG\_ATTR\_LOAD\_CONFIGURATIONS\_FROM\_FILE\_RESET\_OPTIONS**](#NIRFSG_ATTR_LOAD_CONFIGURATIONS_FROM_FILE_RESET_OPTIONS)
  - [**Modulation**](#modulation)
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
  - [**Obsolete**](#obsolete)
    - [**NIRFSG\_ATTR\_IQ\_ENABLED**](#NIRFSG_ATTR_IQ_ENABLED)
    - [**NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT**](#NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY_INCREMENT)
    - [**NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY\_INCREMENT\_ANCHOR**](#NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY_INCREMENT_ANCHOR)
    - [**NIRFSG\_ATTR\_SAMPLE\_CLOCK\_RATE**](#NIRFSG_ATTR_SAMPLE_CLOCK_RATE)
    - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_USER_DEFINED_INFO)
    - [**NIRFSG\_ATTR\_EXTERNAL\_CALIBRATION\_USER\_DEFINED\_INFO\_MAX\_SIZE**](#NIRFSG_ATTR_EXTERNAL_CALIBRATION_USER_DEFINED_INFO_MAX_SIZE)
  - [**Peer To Peer**](#peer-to-peer)
    - [**NIRFSG\_ATTR\_P2P\_DATA\_TRANSFER\_PERMISSION\_INITIAL\_CREDITS**](#NIRFSG_ATTR_P2P_DATA_TRANSFER_PERMISSION_INITIAL_CREDITS)
    - [**NIRFSG\_ATTR\_P2P\_DATA\_TRANSFER\_PERMISSION\_INTERVAL**](#NIRFSG_ATTR_P2P_DATA_TRANSFER_PERMISSION_INTERVAL)
    - [**NIRFSG\_ATTR\_P2P\_ENABLED**](#NIRFSG_ATTR_P2P_ENABLED)
    - [**NIRFSG\_ATTR\_P2P\_ENDPOINT\_COUNT**](#NIRFSG_ATTR_P2P_ENDPOINT_COUNT)
    - [**NIRFSG\_ATTR\_P2P\_ENDPOINT\_SIZE**](#NIRFSG_ATTR_P2P_ENDPOINT_SIZE)
    - [**NIRFSG\_ATTR\_P2P\_GENERATION\_FIFO\_SAMPLE\_QUANTUM**](#NIRFSG_ATTR_P2P_GENERATION_FIFO_SAMPLE_QUANTUM)
    - [**NIRFSG\_ATTR\_P2P\_IS\_FINITE\_GENERATION**](#NIRFSG_ATTR_P2P_IS_FINITE_GENERATION)
    - [**NIRFSG\_ATTR\_P2P\_MOST\_SPACE\_AVAILABLE\_IN\_ENDPOINT**](#NIRFSG_ATTR_P2P_MOST_SPACE_AVAILABLE_IN_ENDPOINT)
    - [**NIRFSG\_ATTR\_P2P\_NUMBER\_OF\_SAMPLES\_TO\_GENERATE**](#NIRFSG_ATTR_P2P_NUMBER_OF_SAMPLES_TO_GENERATE)
    - [**NIRFSG\_ATTR\_P2P\_SPACE\_AVAILABLE\_IN\_ENDPOINT**](#NIRFSG_ATTR_P2P_SPACE_AVAILABLE_IN_ENDPOINT)
  - [**RF**](#rf)
    - [**Rf_advanced**](#rf_advanced)
      - [**NIRFSG\_ATTR\_AMP\_PATH**](#NIRFSG_ATTR_AMP_PATH)
      - [**NIRFSG\_ATTR\_CORRECTION\_TEMPERATURE**](#NIRFSG_ATTR_CORRECTION_TEMPERATURE)
      - [**NIRFSG\_ATTR\_PULSE\_MODULATION\_MODE**](#NIRFSG_ATTR_PULSE_MODULATION_MODE)
      - [**NIRFSG\_ATTR\_REF\_PLL\_BANDWIDTH**](#NIRFSG_ATTR_REF_PLL_BANDWIDTH)
      - [**NIRFSG\_ATTR\_THERMAL\_CORRECTION\_HEADROOM\_RANGE**](#NIRFSG_ATTR_THERMAL_CORRECTION_HEADROOM_RANGE)
      - [**NIRFSG\_ATTR\_THERMAL\_CORRECTION\_TEMPERATURE\_RESOLUTION**](#NIRFSG_ATTR_THERMAL_CORRECTION_TEMPERATURE_RESOLUTION)
      - [**NIRFSG\_ATTR\_YIG\_MAIN\_COIL\_DRIVE**](#NIRFSG_ATTR_YIG_MAIN_COIL_DRIVE)
    - [**NIRFSG\_ATTR\_ALC\_CONTROL**](#NIRFSG_ATTR_ALC_CONTROL)
    - [**NIRFSG\_ATTR\_ALLOW\_OUT\_OF\_SPECIFICATION\_USER\_SETTINGS**](#NIRFSG_ATTR_ALLOW_OUT_OF_SPECIFICATION_USER_SETTINGS)
    - [**NIRFSG\_ATTR\_AMPLITUDE\_SETTLING**](#NIRFSG_ATTR_AMPLITUDE_SETTLING)
    - [**NIRFSG\_ATTR\_ATTENUATOR\_HOLD\_ENABLED**](#NIRFSG_ATTR_ATTENUATOR_HOLD_ENABLED)
    - [**NIRFSG\_ATTR\_ATTENUATOR\_HOLD\_MAX\_POWER**](#NIRFSG_ATTR_ATTENUATOR_HOLD_MAX_POWER)
    - [**NIRFSG\_ATTR\_ATTENUATOR\_SETTING**](#NIRFSG_ATTR_ATTENUATOR_SETTING)
    - [**NIRFSG\_ATTR\_AUTO\_POWER\_SEARCH**](#NIRFSG_ATTR_AUTO_POWER_SEARCH)
    - [**NIRFSG\_ATTR\_AUTOMATIC\_THERMAL\_CORRECTION**](#NIRFSG_ATTR_AUTOMATIC_THERMAL_CORRECTION)
    - [**NIRFSG\_ATTR\_EXTERNAL\_GAIN**](#NIRFSG_ATTR_EXTERNAL_GAIN)
    - [**NIRFSG\_ATTR\_FREQUENCY**](#NIRFSG_ATTR_FREQUENCY)
    - [**NIRFSG\_ATTR\_FREQUENCY\_SETTLING**](#NIRFSG_ATTR_FREQUENCY_SETTLING)
    - [**NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS**](#NIRFSG_ATTR_FREQUENCY_SETTLING_UNITS)
    - [**NIRFSG\_ATTR\_FREQUENCY\_TOLERANCE**](#NIRFSG_ATTR_FREQUENCY_TOLERANCE)
    - [**NIRFSG\_ATTR\_LO\_FREQUENCY**](#NIRFSG_ATTR_LO_FREQUENCY)
    - [**NIRFSG\_ATTR\_LO\_IN\_POWER**](#NIRFSG_ATTR_LO_IN_POWER)
    - [**NIRFSG\_ATTR\_LO\_OUT\_ENABLED**](#NIRFSG_ATTR_LO_OUT_ENABLED)
    - [**NIRFSG\_ATTR\_LO\_OUT\_POWER**](#NIRFSG_ATTR_LO_OUT_POWER)
    - [**NIRFSG\_ATTR\_RF\_IN\_LO\_EXPORT\_ENABLED**](#NIRFSG_ATTR_RF_IN_LO_EXPORT_ENABLED)
    - [**NIRFSG\_ATTR\_LO\_OUT\_EXPORT\_CONFIGURE\_FROM\_RFSA**](#NIRFSG_ATTR_LO_OUT_EXPORT_CONFIGURE_FROM_RFSA)
    - [**NIRFSG\_ATTR\_LOOP\_BANDWIDTH**](#NIRFSG_ATTR_LOOP_BANDWIDTH)
    - [**NIRFSG\_ATTR\_OUTPUT\_ENABLED**](#NIRFSG_ATTR_OUTPUT_ENABLED)
    - [**NIRFSG\_ATTR\_PEAK\_ENVELOPE\_POWER**](#NIRFSG_ATTR_PEAK_ENVELOPE_POWER)
    - [**NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT**](#NIRFSG_ATTR_PEAK_POWER_ADJUSTMENT)
    - [**NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT\_INHERITANCE**](#NIRFSG_ATTR_PEAK_POWER_ADJUSTMENT_INHERITANCE)
    - [**NIRFSG\_ATTR\_PHASE\_OFFSET**](#NIRFSG_ATTR_PHASE_OFFSET)
    - [**NIRFSG\_ATTR\_POWER\_LEVEL**](#NIRFSG_ATTR_POWER_LEVEL)
    - [**NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE**](#NIRFSG_ATTR_POWER_LEVEL_TYPE)
    - [**NIRFSG\_ATTR\_PULSE\_MODULATION\_ENABLED**](#NIRFSG_ATTR_PULSE_MODULATION_ENABLED)
    - [**Upconverter**](#rf_upconverter)
      - [**NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET\_MODE**](#NIRFSG_ATTR_UPCONVERTER_FREQUENCY_OFFSET_MODE)
      - [**NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY**](#NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY)
      - [**NIRFSG\_ATTR\_UPCONVERTER\_GAIN**](#NIRFSG_ATTR_UPCONVERTER_GAIN)
  - [**Self_calibration**](#self_calibration)
    - [**NIRFSG\_ATTR\_SELF\_CALIBRATION\_TEMPERATURE**](#NIRFSG_ATTR_SELF_CALIBRATION_TEMPERATURE)
  - [**Triggers**](#triggers)
    - [**Configuration_list_step**](#configuration_list_step)
      - [**Digital_edge**](#digital_edge)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_EDGE)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE)
      - [**NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_CONFIGURATION_LIST_STEP_TRIGGER_OUTPUT_TERMINAL)
      - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TERMINAL_NAME)
      - [**NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TYPE**](#NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TYPE)
    - [**Script**](#script)
      - [**Digital_edge**](#script_digital_edge)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_EDGE)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE)
      - [**Digital_level**](#digital_level)
        - [**NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_ACTIVE\_LEVEL**](#NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL)
        - [**NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE)
      - [**NIRFSG\_ATTR\_EXPORTED\_SCRIPT\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_SCRIPT_TRIGGER_OUTPUT_TERMINAL)
      - [**NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_SCRIPT_TRIGGER_TERMINAL_NAME)
      - [**NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TYPE**](#NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE)
    - [**Start**](#start)
      - [**Digital_edge**](#start_digital_edge)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**](#NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE)
        - [**NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**](#NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE)
      - [**NIRFSG\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
      - [**Fifo_fullness**](#fifo_fullness)
        - [**NIRFSG\_ATTR\_P2P\_ENDPOINT\_FULLNESS\_START\_TRIGGER\_LEVEL**](#NIRFSG_ATTR_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL)
      - [**NIRFSG\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**](#NIRFSG_ATTR_START_TRIGGER_TERMINAL_NAME)
      - [**NIRFSG\_ATTR\_START\_TRIGGER\_TYPE**](#NIRFSG_ATTR_START_TRIGGER_TYPE)
# Arb

# Arb Advanced

# **NIRFSG\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1152832|ViBoolean|R/W|None|None|
## **Description**
Enables or disables compensation for filter group delay on the AWG module. This attribute also accounts for the upconverter group delay and aligns the RF output with the Started Event, Done Event, and Marker Events.

At a low I/Q rate, the group delay can become so large that some devices may not be able to align the events with the RF output, in which case you must increase the I/Q rate or disable this attribute.

**Defined Values:**

|VI\_TRUE|Enables compensation for filter group delay.|
| :- | :- |
|VI\_FALSE|Disables compensation for filter group delay.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5672
# **NIRFSG\_ATTR\_ARB\_DIGITAL\_GAIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150204|ViReal64|R/W|None|None|
## **Description**
Specifies the digital gain, in decibels. The digital gain is applied to the waveform data after filtering. Use this attribute to adjust the output power of the device while keeping the analog path fixed. This may cause clipping, overflows, or quantization noise if used improperly.

To set this attribute, the NI-RFSG device must be in the Configuration or Generation state.

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_OVERFLOW\_ERROR\_REPORTING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150228|ViInt32|R/W|None|None|
## **Description**
Configures error reporting for onboard signal processing (OSP) overflows. Overflows lead to clipping of the waveform.

**Defined Values:**

|NIRFSG\_VAL\_ERROR\_REPORTING\_WARNING|NI-RFSG returns a warning when an OSP overflow occurs. |
| :- | :- |
|NIRFSG\_VAL\_ERROR\_REPORTING\_DISABLED|NI-RFSG does not return an error or a warning when an OSP overflow occurs. |
**Default Value:** NIRFSG\_VAL\_ERROR\_REPORTING\_WARNING

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150015|ViReal64|RW|None|None|
## **Description**
Indicates the carrier frequency generated by the arbitrary waveform generator (AWG) module. The specified carrier frequency is related to the RF output as shown in the following equations:

|**Device**|**Equation**|
| :-: | :-: |
|PXI-5610, PXI-5670/5671, PXIe-5672|RF Frequency (MHz) = *Upconverter Center Frequency* + *Arb Carrier Frequency* – 25 MHz|
|PXIe-5644/5645/5646, PXIe- 5673/5673E, PXIe-5830/5831/5832/5840/5841|RF Frequency (MHz) = *Upconverter Center Frequency* + *Arb Carrier Frequency* |

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) attribute and the NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY attribute cannot be set at the same time. The only time the carrier frequency is nonzero on these devices is when in-band retuning is used.|
| :- | :- |

|||
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   Use this attribute to associate a carrier frequency with a waveform.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   This attribute is read-only on the PXI-5670/5671 and PXIe-5672.|
| :- | :- |
**Units**: hertz (Hz)

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5830/5831/5832/5840/5841 

**Related Topics**

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate a carrier frequency with a waveform.
# **NIRFSG\_ATTR\_ARB\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150016|ViReal64|RO|None|None|
## **Description**
Indicates the average output power from the PXI-5421, PXI-5441, PXIe-5442, and PXIe-5450 AWG module. If an arbitrary waveform is being generated, this attribute specifies either the average power or the peak power of the signal, depending on the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute setting.

**Units**: dBm

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 
# Data Transfer

# Data Transfer Advanced

# **NIRFSG\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|None|
## **Description**
Specifies the size of the DMA buffer in computer memory, in bytes. To set this attribute, the NI-RFSG device must be in the Configuration state.

A sufficiently large host DMA buffer improves performance by allowing large writes to be transferred more efficiently.

**Units:** bytes

**Default Value:** 8 MB

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_IN\_FLIGHT\_READS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150088|ViInt32|R/W|Yes|None|
## **Description**
Specifies the maximum number of concurrent PCI Express read requests the RF signal generator can issue.

When transferring data from computer memory to device onboard memory across the PCI Express bus, the signal generator can issue multiple memory reads at the same time. In general, the larger the number of read requests, the more efficiently the device uses the bus because the multiple read requests keep the data flowing, even in a PCI Express topology that has high latency due to PCI Express switches in the data path. Most NI devices can issue a large number of read requests (typically 8 or 16). By default, this attribute is set to the highest value the RF signal generator supports.

If other devices in your system cannot tolerate long data latencies, it may be helpful to decrease the number of in-flight read requests the RF signal generator issues. This helps to reduce the amount of data the signal generator reads at one time.

**Units**: number of packets

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_PREFERRED\_PACKET\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150087|ViInt32|R/W|Yes|None|
## **Description**
Specifies the preferred size of the data field in a PCI Express read request packet.

In general, the larger the packet size, the more efficiently the device uses the bus. By default, NI RF signal generators use the largest packet size allowed by the system. However, due to different system implementations, some systems may perform better with smaller packet sizes.

Recommended values for this attribute are powers of two between 64 and 512.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  In some cases, the RF signal generator generates packets smaller than the preferred size you set with this attribute.|
| :- | :- |
**Units**: bytes

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150048|ViInt32|R/W|None|None|
## **Description**
Indicates the number of samples to transfer at one time from the device to host memory. This attribute is useful when the total data to be transferred to onboard memory is large.

**Units**: samples (s)

**Default Value**: 1 Ms

**Supported Devices:** PXIe-5672/5673/5673E 
# **NIRFSG\_ATTR\_DIRECT\_DOWNLOAD**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150042|ViInt32|R/W|None|None|
## **Description**
Specifies whether the [niRFSG_WriteArbWaveform](#chmtopic6) function immediately writes waveforms to the device or copies the waveform to host memory for later download. NI-RFSG reads and validates this attribute when an arbitrary waveform is first allocated.

For the PXI-5670, direct download is always disabled. For all other devices, direct download is always enabled.

PXI-5671: To increase performance when using large waveforms, enable direct download. To maximize reconfigurability, disable direct download.

Perform the following steps to enable direct download:

\1. Set the I/Q rate to less than or equal to 8.33 MS/s with the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute.

\2. Set the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute to NIRFSG\_VAL\_PEAK\_POWER.

\3. Disable the [NIRFSG_ATTR_IQ_SWAP_ENABLED](#chmtopic133) attribute.

\4. Disable the [NIRFSG_ATTR_DIGITAL_EQUALIZATION_ENABLED](#chmtopic129) attribute.

**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Direct download is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Direct download is disabled.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5840/5841
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150086|ViReal64|R/W|Yes|None|
## **Description**
Specifies the maximum amount of bus bandwidth to use for data transfers.

**Units**: bytes per second

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# Streaming

# **NIRFSG\_ATTR\_STREAMING\_SPACE\_AVAILABLE\_IN\_WAVEFORM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150047|ViInt64|RO|None|None|
## **Description**
Indicates the space available, in samples, in the streaming waveform for writing new data. For optimal performance, write new data to the waveform in a fixed size that is an integer divisor of the total size of the streaming waveform. This waveform size ensures that writes do not have to wrap around from the end to the beginning of the waveform buffer. 

To read this attribute, the NI-RFSG device must be in the Committed state. 

**Units**: samples

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming
# **NIRFSG\_ATTR\_STREAMING\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150045|ViBoolean|R/W|None|None|
## **Description**
Enables and disables continuous streaming of waveform data. 

**Defined Values:**

|VI\_TRUE|Streaming is enabled.|
| :- | :- |
|VI\_FALSE|Streaming is disabled.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming
# **NIRFSG\_ATTR\_STREAMING\_WAVEFORM\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150046|ViString|R/W|None|None|
## **Description**
Specifies the name of the waveform used to continually stream data during generation. 

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Streaming Waveform Data
# **NIRFSG\_ATTR\_STREAMING\_WRITE\_TIMEOUT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150140|ViReal64|R/W|None|None|
## **Description**
Indicates the maximum amount of time allowed to complete a streaming write operation. 

**Default Value:** 10.0 seconds

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Streaming Waveform Data
# **NIRFSG\_ATTR\_DIGITAL\_EQUALIZATION\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150012|ViInt32|R/W|None|None|
## **Description**
When this attribute is enabled, NI-RFSG equalizes the waveform data to correct for variations in the response of the NI-RFSG device. Enabling digital equalization improves the modulation error rates (MER) and error vector magnitude (EVM) for signals with large bandwidths (> 500 kHz), but it increases tuning times. 

On the PXI-5670/5671, equalization is performed in the software, so tuning time is increased. On the PXIe-5672, equalization is performed in the hardware so that there is no compromise in performance.

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT. To set this attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_ENABLE is the only supported value for this device.

**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Filter is applied.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Filter is not applied|
**Default Value:**

PXI-5670/5671: NIRFSG\_VAL\_DISABLE

PXIe-5644/5645/5646, PXIe-5672, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Response and Software Equalization—Refer to this topic for more information about equalization performed in software.

Frequency Tuning Times
# **NIRFSG\_ATTR\_DIGITAL\_PATTERN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150044|ViBoolean|R/W|None|None|
## **Description**
Enables or disables digital pattern on the PXI-5421/5441 AWG module. This attribute must be set to VI\_TRUE to enable signal routing to and from the Digital Data & Control connector.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|Signal routing enabled.|
| :- | :- |
|VI\_FALSE|Signal routing disabled.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5670/5671
# **NIRFSG\_ATTR\_GENERATION\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150018|ViInt32|R/W|N/A|None|[niRFSG_ConfigureGenerationMode](#chmtopic5)|
## **Description**
Specifies whether to generate a continuous wave (CW) signal, the arbitrary waveform specified by the [NIRFSG_ATTR_ARB_SELECTED_WAVEFORM](#chmtopic152) attribute, or the script specified by the [NIRFSG_ATTR_SELECTED_SCRIPT](#chmtopic140) attribute, upon calling the [niRFSG_Initiate](#chmtopic79) function.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_CW|Configures the RF signal generator to generate a CW signal.|
| :- | :- |
|NIRFSG\_VAL\_ARB\_WAVEFORM|Configures the RF signal generator to generate the arbitrary waveform specified by the NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute.|
|NIRFSG\_VAL\_SCRIPT|Configures the RF signal generator to generate arbitrary waveforms as directed by the NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute. |
**Default Value:** NIRFSG\_VAL\_CW

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696 (CW support only), PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform

Scripting Instructions—Refer to this topic for more information about scripting.
# **NIRFSG\_ATTR\_IQ\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250452|ViReal64|R/W|None|None|
## **Description**
This attribute specifies the I/Q rate of the arbitrary waveform. The I/Q rate is coerced to a value the hardware can achieve. Read this value back after setting it to see the actual I/Q rate. NI-RFSG internally uses an FIR filter with flat response up to (0.4 × IQ rate). Given a desired signal with the maximum frequency content *f*, sample the signal at an I/Q rate greater than or equal to (*f*/0.4).

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Use this attribute to associate an I/Q rate with a waveform.|
| :- | :- |
To set this attribute, the NI-RFSG device must be in the Configuration state.

**Valid Values:**

|**Device**|**I/Q Rates**|
| :-: | :-: |
|PXIe-5644/5645|Up to 120 MS/s.|
|PXIe-5646|Up to 250 MS/s.|
|PXI-5670 |50 MS/s\*|
||100 MS/s|
|PXI-5671|50 MS/s\*|
||100 MS/s|
||\*(100 MS/s)/*n*, where *n* is divisible by 2 between 12 to 512, and divisible by 4 between 512 to 1,024 (*n* = 12, 14, 16, ..., 512, 516, 520, ..., 1,024). Setting the I/Q rate to one of these value enables the DUC.|
|PXIe-5672 |Up to 100 MS/s.|
|PXIe-5673/5673E|Up to 200 MS/s. |

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If an PXIe-5450 with module revisions A or B is used as part of your PXIe-5673/5673E, the NI-FGEN NIFGEN\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY attribute is disabled if the requested I/Q rate is less than 1.5 MS/s.|
| :- | :- |

|||
| :- | :- |
|PXIe-5820/5830/5831/5832/5840/5841|Up to 1.25 GS/s.|
|<p>Setting this attribute to 50 MS/s on the PXI-5670/5671 and PXIe-5672 has the following implications: </p><p>- NI-RFSG is forced to place the carrier frequency at 18 MHz ± 1 MHz to avoid aliasing. Forcing the IF carrier frequency to that point implies that NI-RFSG cannot select a carrier frequency that could optimize the waveform size if phase continuity is enabled.</p><p>- Output signal bandwidth must be <5 MHz to avoid aliasing. </p><p>- Close-in phase noise is higher.</p>||
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate an I/Q rate with a waveform.

Digital Upconverter
# **NIRFSG\_ATTR\_IQ\_SWAP\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250404|ViBoolean|R/W|None|None|
## **Description**
Enables or disables the inverse phase rotation of the I/Q signal by swapping the I and Q inputs.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|NI-RFSG device applies noninverse phase rotation of the I/Q signal.|
| :- | :- |
|VI\_FALSE|NI-RFSG device applies inverse phase rotation of the I/Q signal.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_MEMORY\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150061|ViInt32|RO|None|None|
## **Description**
The total amount of memory on the signal generator in bytes.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Not all onboard memory is available for waveform storage. A portion of onboard memory stores scripts that specify how the waveforms are generated. These scripts typically require less than 1 KB of onboard memory.|
| :- | :- |
**Units:** bytes

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Memory Options

Phase Continuity
# **NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150005|ViInt32|R/W|None|None|
## **Description**
Specifies whether the driver maintains phase continuity in the arbitrary waveforms. When this attribute is set to NIRFSG\_VAL\_ENABLE, NI-RFSG may increase the waveform size. When this attribute is set to NIRFSG\_VAL\_ENABLE, the [NIRFSG_ATTR_FREQUENCY_TOLERANCE](#chmtopic311) attribute specifies the maximum allowable frequency error that can be introduced when keeping the signal phase-continuous. To set the NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED attribute, the NI-RFSG device must be in the Configuration state. NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT.

PXI-5671: When using the PXI-5671 with I/Q rates less than or equal to 8.33 MS/s, an input phase-continuous signal is always phase-continuous upon output, and this attribute has no effect.

PXIe-5644/5645/5646, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841: Phase continuity is *always* enabled on this device.

**Defined Values:**

|**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED Attribute Setting**|**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED Attribute Settings with I/Q Rates > 8.33 MS/s.** ||
| :-: | :-: | :- |
||**NIRFSG\_VAL\_ARB\_WAVEFORM**|**NIRFSG\_VAL\_SCRIPT**|
|NIRFSG\_VAL\_AUTO|The arbitrary waveform may be repeated to ensure phase continuity after upconversion. This setting could cause waveform size to increase.|Warning condition—NI-RFSG cannot guarantee a phase-continuous output signal in Script mode. Phase continuity is automatically disabled in Script mode and the arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion.|
|NIRFSG\_VAL\_ENABLE|The arbitrary waveform may be repeated to ensure phase continuity after upconversion. Enabling this attribute could cause waveform size to increase.|Error condition—NI-RFSG cannot guarantee a phase-continuous output signal in Script mode.|
|NIRFSG\_VAL\_DISABLED|The arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion. The time duration of the original waveform is maintained.|The arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion. The time duration of the original waveform is maintained.|
**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Phase Continuity

Arb Waveform Mode Tuning Speed Factors
# **NIRFSG\_ATTR\_ARB\_PRE\_FILTER\_GAIN**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150025|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the AWG prefilter gain. The prefilter gain is applied to the waveform data before any other signal processing. Reduce this value to prevent overflow in the AWG interpolation filters. Other gains on the NI-RFSG device are automatically adjusted to compensate for nonunity AWG prefilter gain. The PXI-5671, PXIe-5672 must be in the Configuration state to use this attribute. However, the PXIe-5644/5645/5646, PXIe-5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841 can be in either the Configuration or the Generation state to use this attribute. 

On the PXI-5671, this attribute applies only when the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute is set to a value less than or equal to 8.33 MS/s. On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, this attribute is always applicable.

**Units**: dB

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXI-5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Pulse Shaping

# **NIRFSG\_ATTR\_ARB\_FILTER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150056|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the pulse-shaping filter type for the FIR filter. You can use this attribute only with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP. 

**Defined Values:**

|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_NONE|No filter type is applied.|
| :- | :- |
|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_ROOT\_RAISED\_COSINE|Applies a root-raised cosine filter to the data with the alpha value specified with the [NIRFSG_ATTR_ARB_FILTER_ROOT_RAISED_COSINE_ALPHA](#chmtopic139) attribute.|
|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_RAISED\_COSINE|Applies a raised cosine filter to the data with the alpha value specified with the [NIRFSG_ATTR_ARB_FILTER_RAISED_COSINE_ALPHA](#chmtopic138) attribute.|
**Default Value:** NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_NONE

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_ARB\_FILTER\_RAISED\_COSINE\_ALPHA**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150060|ViReal64|R/W|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse-shaping filter coefficients. You can use this attribute only when the [NIRFSG_ATTR_ARB_FILTER_TYPE](#chmtopic137) attribute is set to NIRFSG\_VAL\_ARB\_RAISED\_COSINE and with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP. 

**Supported Devices:** PXI-5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_ARB\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150057|ViReal64|R/W|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse-shaping FIR filter coefficients. You can use this attribute only when the [NIRFSG_ATTR_ARB_FILTER_TYPE](#chmtopic137) attribute is set to NIRFSG\_VAL\_ARB\_ROOT\_RAISED\_COSINE and with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP.

**Supported Devices:** PXI-5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_SELECTED\_SCRIPT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150023|ViString|R/W|N/A|None|None|
## **Description**
Specifies the script in onboard memory to generate upon calling the [niRFSG_Initiate](#chmtopic79) function when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_SCRIPT.

The NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute is ignored when the NIRFSG\_ATTR\_GENERATION\_MODE attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_CW. To set the NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute, the NI-RFSG device must be in the Configuration state.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform

Scripting Instructions
# **NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150007|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the arbitrary signal. This value must be less than or equal to (0.8 × [I/Q rate](#chmtopic132)).

NI-RFSG defines *signal bandwidth* as twice the maximum baseband signal deviation from 0 Hz. Usually, the baseband signal center frequency is 0 Hz. In such cases, the signal bandwidth is simply the baseband signal's minimum frequency subtracted from its maximum frequency, or *f*max - *f*min. 

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT, except for when using the PXIe-5830/5831/5832/5840/5841, which supports setting this attribute in all supported generation modes. To set the NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH attribute, the NI-RFSG device must be in the Configuration state. 

PXI-5670/5671, PXIe-5672: Based on your signal bandwidth, NI-RFSG determines whether to configure the upconverter center frequency in increments of 1 MHz or 5 MHz. Failure to configure this attribute may result in the signal being placed outside the upconverter passband.

PXIe-5644/5645/5646, PXIe-5673/5673E: This attribute is used only for error-checking purposes. Otherwise, this attribute is ignored.

PXIe-5820/5830/5831/5832/5840/5841: Based on your signal bandwidth, NI-RFSG decides the equalized bandwidth. If this attribute is not set, NI-RFSG uses the maximum available signal bandwidth. For the PXIe-5840/5841, the maximum allowed signal bandwidth depends on the upconverter center frequency. Refer to the specifications document for your device for more information about signal bandwidth. The device specifications depend on the signal bandwidth.

**Units**: hertz (Hz)

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Phase-Locked Loop Bandwidth

Frequency Tuning Times

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# **NIRFSG\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150226|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the device. The instantaneous bandwidth is the effective real-time bandwidth of the signal path for your configuration.

The [signal bandwidth](#chmtopic141), centered at the [RF frequency](#chmtopic308) must fit within the device instantaneous bandwidth, which is centered at the [upconverter center frequency](#chmtopic328).

**Units**: Hz

**Default Value**: N/A

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SOFTWARE\_SCALING\_FACTOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150052|ViReal64|R/W|None|None|
## **Description**
Specifies how much to scale the data before writing it with the [niRFSG_WriteArbWaveform](#chmtopic6) function. The resulting waveform must be smaller than 1.0 in complex magnitude. This attribute is supported only if you set the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute to NIRFSG\_VAL\_PEAK\_POWER. 

**Default Value:** 1.0

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Spurious Performance
# Waveform Attributes

# **NIRFSG\_ATTR\_WAVEFORM\_IQ\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150263|ViReal64|R/W|None|None|
## **Description**
Specifies the I/Q rate of the waveform. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate an I/Q rate with a waveform.

Digital Upconverter
# **NIRFSG\_ATTR\_WAVEFORM\_PAPR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150266|ViReal64|R/W|None|None|
## **Description**
Specifies the peak-to-average power ratio (PAPR).

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WAVEFORM\_RUNTIME\_SCALING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150265|ViReal64|R/W|None|None|
## **Description**
Specifies the waveform runtime scaling. The waveform runtime scaling is applied to the waveform data before any other signal processing.

**Units**: dB

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841, PXIe-5841 with PXIe-5655
# **NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150278|ViInt32|R/W|None|None|
## **Description**
Enables or disables RF blanking.

|**NIRFSG\_ATTR\_RF\_BLANKING\_SOURCE**|**NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**|**Behaviour**|
| :-: | :-: | :-: |
|"" (empty string)|NIRFSG\_VAL\_DISABLE|No blanking performed.|
|"" (empty string)|NIRFSG\_VAL\_ENABLE|Blanking performed based on burst start and stop values and blanking source set to private marker.|
|NIRFSG\_VAL\_MARKER0, NIRFSG\_VAL\_MARKER1, NIRFSG\_VAL\_MARKER2, or NIRFSG\_VAL\_MARKER3|NIRFSG\_VAL\_DISABLE|Blanking performed based on the marker locations for the marker that the user set in the blanking source.|
|NIRFSG\_VAL\_MARKER0, NIRFSG\_VAL\_MARKER1, NIRFSG\_VAL\_MARKER2, or NIRFSG\_VAL\_MARKER3|NIRFSG\_VAL\_ENABLE|Error is shown.|
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|RF blanking is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|RF blanking is disabled.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_WAVEFORM\_SIGNAL\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150264|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the arbitrary signal. This value must be less than or equal to (0.8 × [I/Q rate](#chmtopic132)).

**Units**: hertz (Hz)

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# Waveform Capabilities

# **NIRFSG\_ATTR\_ARB\_MAX\_NUMBER\_WAVEFORMS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250454|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the maximum number of waveforms the device can hold in memory.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MAX**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250457|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the size of the largest waveform that is allowed.

To read this attribute, the NI-RFSG device must be in the Configuration state.

For the PXI-5671 and PXIe-5672, the value of this attribute depends on the I/Q rate. Set the [I/Q rate](#chmtopic132) before reading this attribute. For the PXIe-5673/5673E, the maximum waveform size is reduced to account for the amount of device memory currently used.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Not all onboard memory is available for waveform storage. A portion of onboard memory stores scripts that specify how the waveforms are generated. These scripts typically require less than 1 KB of onboard memory.|
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250456|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the smallest allowable waveform size. For the PXI-5671 and PXIe-5672, the value of this attribute depends on the I/Q rate. Set the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute before reading this attribute.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250451|ViString|R/W|None|[niRFSG_SelectArbWaveform](#chmtopic13)|
## **Description**
Specifies the waveform in onboard memory to generate upon calling the [niRFSG_init](#chmtopic3) function when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM. The NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute is ignored when the NIRFSG\_ATTR\_GENERATION\_MODE attribute is set to NIRFSG\_VAL\_SCRIPT or NIRFSG\_VAL\_CW. To set the NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute, the NI-RFSG device must be in the Configuration state.

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_QUANTUM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250455|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the waveform quantum for the device. The number of samples in a waveform must be an integer multiple of the waveform quantum. The other restrictions on the length of the waveform are the [minimum](#chmtopic151) and [maximum](#chmtopic150) arbitrary waveform sizes. 

PXI-5671, PXIe-5672: The value of this attribute depends on the I/Q rate. Set the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute before reading this attribute.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150158|ViInt32|R/W|None|None|
## **Description**
Specifies the repeat count of a waveform when you set the [NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT_IS_FINITE](#chmtopic155) attribute to VI\_TRUE. This attribute is valid only when you set the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute to NIRFSG\_VAL\_ARB\_WAVEFORM. To set this attribute, the NI-RFSG device must be in the Configuration state. 

**Default Value:** 1

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT\_IS\_FINITE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150157|ViBoolean|R/W|None|None|
## **Description**
Specifies the repetition mode of a waveform when you set the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute to NIRFSG\_VAL\_ARB\_WAVEFORM. If you set this attribute to VI\_TRUE, the number of repetitions is determined by the [NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT](#chmtopic154) attribute. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|Repeats the waveform a finite number of times.|
| :- | :- |
|VI\_FALSE|Repeats the waveform continuously until you abort the generation.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Write Waveform Burst Detection

# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150273|ViInt32|R/W|None|None|
## **Description**
Enables the detection of burst start and burst stop locations in the waveform. You can read the detected burst start and burst stop locations using [niRFSG_Get_Waveform_Burst_Start_Locations](#chmtopic349) and [niRFSG_Get_Waveform_Burst_Stop_Locations](#chmtopic350) functions respectively.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  When you download a waveform using [niRFSG_Read_and_Download_Waveform_From_file_(TDMS)](#chmtopic351) function and if [NIRFSG_ATTR_WAVEFORM_RF_BLANKING](#chmtopic147) attribute is enabled, you must set the NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION attribute to NIRFSG\_VAL\_DISABLE.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Burst detection is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Burst detection is disabled.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:**PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_BURST\_TIME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150277|ViReal64|R/W|None|None|
## **Description**
Specifies the minimum duration of the detected bursts. Any detected burst with a duration smaller than the value of this attribute is ignored by NI-RFSG. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

**Units:** seconds(s)

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150275|ViReal64|R/W|None|None|
## **Description**
Specifies a time duration for which the signal must be quiet before a valid burst start location or after a valid burst stop location. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

The default value of this attribute is 0, which means NI-RFSG does not look for a quiet time before or after detected burst start and stop locations. This attribute is useful for detecting burst locations in signals containing multiple bursts. However, each burst must have large changes in signal power within itself. By configuring the NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME attribute to a value that is less than or equal to the minimum time between two adjacent bursts in the waveform, you can ensure that the burst start and stop locations are detected at the beginning and end of a burst respectively, rather than at the signal power change within a burst.

**Units:** seconds(s)

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150274|ViInt32|R/W|None|None|
## **Description**
Specifies the algorithm that NI-RFSG uses to detect the burst start and burst stop locations in the waveform when burst detection is enabled using the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute. When you set NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE to NIRFSG\_VAL\_AUTO, NI-RFSG automatically detects the burst start and burst stop locations by analyzing the waveform. To fine-tune the burst detection process parameters yourself, you can set this attribute to NIRFSG\_VAL\_MANUAL and specify the burst detection parameters using the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_QUIET_TIME](#chmtopic158), [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_POWER_THRESHOLD](#chmtopic160), [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_BURST_TIME](#chmtopic157) attributes. 

**Defined Values:**

|NIRFSG\_VAL\_AUTO|NI-RFSG automatically detects the burst start and burst stop locations by analyzing the waveform.|
| :- | :- |
|NIRFSG\_VAL\_MANUAL|User sets the burst detection parameters.|
**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_POWER\_THRESHOLD**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150276|ViReal64|R/W|None|None|
## **Description**
Specifies the relative power level at which burst start or stop locations are detected. The threshold is relative to the peak power in the waveform. NI-RFSG detects burst start (or burst stop) locations when the signal exceeds (or falls below) the level specified by this attribute. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

**Units:** dB

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
||ViInt32|R/W|None|None|
## **Description**
Specifies whether to perform the normalization on a waveform.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  You can not set NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION and NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attributes at the same time.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Enables normalization on a waveform to transform the waveform data so that its maximum is 1.00 and its minimum is -1.00|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Disables normalization on the waveform.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# Clock

# Clock Advanced

# **NIRFSG\_ATTR\_ARB\_OSCILLATOR\_PHASE\_DAC\_VALUE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150089|ViInt32|R/W|None|None|
## **Description**
Specifies the oscillator phase digital-to-analog converter (DAC) value on the arbitrary waveform generator (AWG). Use this attribute to reduce the trigger jitter when synchronizing multiple devices with NI-TClk. This attribute can also help maintain synchronization repeatability by writing a previous measurement's phase DAC value to the current session. This attribute is applicable only when using the [NIRFSG_ATTR_ARB_SAMPLE_CLOCK_SOURCE](#chmtopic165) attribute set to NIRFSG\_VAL\_CLK\_IN\_STR.

**Supported Devices:** PXIe-5673/5673E 

**Related Topics**

NI-TClk Overview
# **NIRFSG\_ATTR\_ARB\_ONBOARD\_SAMPLE\_CLOCK\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150029|ViInt32|R/W|None|None|
## **Description**
Specifies the Sample Clock mode on the device. To set this attribute, the device must be in the Configuration state.

PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_DIVIDE\_DOWN is the only supported value for this device.

**Valid Values:**

|NIRFSG\_VAL\_HIGH\_RESOLUTION|Sample rates are generated by a high-resolution clock.|
| :- | :- |
|NIRFSG\_VAL\_DIVIDE\_DOWN|Sample rates are generated by dividing the source frequency.|
**Default Values:**

PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_DIVIDE\_DOWN

PXIe-5673/5673E: NIRFSG\_VAL\_HIGH\_RESOLUTION

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Using the high resolution clock may result in increased phase noise.|
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Clocking Modes
# **NIRFSG\_ATTR\_ARB\_SAMPLE\_CLOCK\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150031|ViReal64|RO|None|None|
## **Description**
Returns the rate of the Sample Clock on the device.

**Units**: hertz (Hz)

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_SAMPLE\_CLOCK\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150030|ViString|R/W|None|None|
## **Description**
Specifies the Sample Clock source for the device. To set this attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_ONBOARD\_CLK\_STR is the only supported value for this device.

**Defined Values:**

|NIRFSG\_VAL\_ONBOARD\_CLK\_STR|Uses the AWG module onboard clock as the Sample Clock source.|
| :- | :- |
|NIRFSG\_VAL\_CLK\_IN\_STR|Uses the external clock as the Sample Clock source.|
**Default Value:** NIRFSG\_VAL\_ONBOARD\_CLK\_STR

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Timing Configurations
# **NIRFSG\_ATTR\_PXI\_CHASSIS\_CLK10\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150004|ViString|R/W|None|[niRFSG_ConfigurePXIChassisClk10](#chmtopic44)|
## **Description**
Specifies the clock source for driving the PXI 10 MHz backplane Reference Clock. This attribute is configurable if the PXI-5610 upconverter module is installed in *only* Slot 2 of a PXI chassis. To set this attribute, the NI-RFSG device must be in the Configuration state. 

Only certain combinations of this attribute and the [NIRFSG_ATTR_REF_CLOCK_SOURCE](#chmtopic169) attribute are valid, as shown in the following table.

|**NIRFSG\_ATTR\_PXI\_CHASSIS\_CLK10\_SOURCE Setting**|**NIRFSG\_ATTR\_REF\_CLOCK\_SOURCE Setting** |
| :-: | :-: |
|NIRFSG\_VAL\_NONE\_STR, NIRFSG\_VAL\_ONBOARD\_CLK\_STR|NIRFSG\_VAL\_ONBOARD\_CLK\_STR|
|NIRFSG\_VAL\_NONE\_STR, NIRFSG\_VAL\_REF\_IN\_STR|NIRFSG\_VAL\_REF\_IN\_STR|
|NIRFSG\_VAL\_NONE\_STR, NIRFSG\_VAL\_REF\_IN\_STR|NIRFSG\_VAL\_PXI\_CLK\_STR|
**Defined Values:**


|**Value**|**Description**|
| :-: | :-: |
|NIRFSG\_VAL\_NONE\_STR|Do not drive the PXI\_CLK10 signal.|
|NIRFSG\_VAL\_ONBOARD\_CLK\_STR|Uses the highly stable oven-controlled onboard Reference Clock to drive the PXI\_CLK signal.|
|NIRFSG\_VAL\_REF\_IN\_STR|Uses the clock present at the front panel REF IN connector to drive the PXI\_CLK signal.|
**Default Value:** NIRFSG\_VAL\_NONE\_STR

**Supported Devices:** PXI-5610, PXI-5670/5671

**Related Topics**

Timing Configurations

System Reference Clock
# **NIRFSG\_ATTR\_EXPORTED\_REF\_CLOCK\_OUTPUT\_TERMINAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150053|ViString|R/W|None|None|
## **Description**
Specifies the destination terminal for exporting the Reference Clock on the RF signal generators. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**


|**Value**|**Description**|
| :-: | :-: |
|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The Reference Clock signal is not exported.|
|NIRFSG\_VAL\_REF\_OUT\_STR|Exports the Reference Clock signal to the REF OUT connector of the device.|
|NIRFSG\_VAL\_REF\_OUT2\_STR|Exports the Reference Clock signal to the REF OUT2 connector of the device, if applicable.|
|NIRFSG\_VAL\_CLK\_OUT\_STR|Exports the Reference Clock signal to the CLK OUT connector of the device.|
**Default Value:** NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

|**Defined Output Terminal Values**|**Supported on PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841**|**Supported on PXI/PXIe-5650/5651/56521**|**Supported on PXIe-5653/5654/5654 with PXIe-5696**|**Supported on PXIe-5673**|**Supported on PXIe-5673E**|
| :- | :- | :- | :- | :- | :- |
|NIRFSG\_VAL\_REF\_OUT\_STR|√|√|√|√|√|
|NIRFSG\_VAL\_REF\_OUT2\_STR|—|√|√|—|√|
|NIRFSG\_VAL\_CLK\_OUT\_STR|—|—|—|√|√|
|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|√|√|√|√|√|

1The NIRFSG\_VAL\_REF\_OUT2\_STR output terminal value is valid for only the PXIe-5650/5651/5652, not the PXI-5650/5651/5652.

**Related Topics**

Interconnecting Multiple NI 5673E Modules
# **NIRFSG\_ATTR\_REF\_CLOCK\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250322|ViReal64|R/W|None|[niRFSG_ConfigureRefClock](#chmtopic43)|
## **Description**
Specifies the Reference Clock rate, in Hz, of the signal present at the REF IN or CLK IN connector. This property is only valid when the [NIRFSG_ATTR_REF_CLOCK_SOURCE](#chmtopic169) attribute is set to NIRFSG\_VAL\_CLK\_IN\_STR, NIRFSG\_VAL\_REF\_IN\_STR, or NIRFSG\_VAL\_REF\_IN\_2\_STR.

To set this attribute, the NI-RFSG device must be in the Configuration state. If you are using the PXIe-5654/5654 with PXIe-5696, the NI-RFSG device must be in the Committed state to read this attribute. When you read this attribute, it returns the frequency the device is locked to during the Committed state.

If you set this attribute to NIRFSG\_VAL\_AUTO, NI-RFSG uses the default Reference Clock rate for the device or automatically detects the Reference Clock rate if automatic detection is supported by the device.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Automatic detection of the Reference Clock rate is supported on only the PXIe-5654/5654 with PXIe-5696. For all other supported devices, NI-RFSG uses the default Reference Clock rate of 10 MHz.|
| :- | :- |
**Valid Values:**

PXIe-5654/5654 with PXIe-5696: Values between 1 MHz to 20 MHz in 1 MHz steps are supported in addition to the NIRFSG\_VAL\_AUTO and NIRFSG\_VAL\_10MHZ values.

PXIe-5841 with PXIe-5655: 10 MHz, 100 MHz, 270 MHz, and 3.84 MHz \* *y*, where *y* is 4, 8, 16, 24, 25, or 32.

**Defined Values:**

|NIRFSG\_VAL\_AUTO|Uses the default Reference Clock rate for the device or automatically detects the Reference Clock rate if the device supports it.|
| :- | :- |
|NIRFSG\_VAL\_10MHZ|Uses a 10 MHz Reference Clock rate.|
**Units**: hertz (Hz)

**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Timing Configurations
# **NIRFSG\_ATTR\_REF\_CLOCK\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150001|ViString|R/W|None|[niRFSG_ConfigureRefClock](#chmtopic43)|
## **Description**
Specifies the Reference Clock source. To set this attribute, the NI-RFSG device must be in the Configuration state. Only certain combinations of this attribute and the [NIRFSG_ATTR_PXI_CHASSIS_CLK10_SOURCE](#chmtopic166) attribute are valid, as shown in the following table.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The PXI-5670/5671 and PXIe-5672 devices also allow you to drive the PXI 10 MHz backplane clock on PXI chassis *only* using the NIRFSG\_ATTR\_PXI\_CHASSIS\_CLK10\_SOURCE attribute.|
| :- | :- |
**Defined Values:**


|NIRFSG\_VAL\_ONBOARD\_CLOCK\_STR|Uses the onboard Reference Clock as the clock source.<br><br>**PXIe-5830/5831—**For the PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe-3621 REF OUT connector. For the PXIe-5831/5832, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector.<br><br>**PXIe-5831/5832 with PXIe-5653—**Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector.<br><br>**PXIe-5841 with PXIe-5655—**Lock to the PXIe-5655 onboard clock. Connect the REF OUT connector on the PXIe-5655 to the PXIe-5841 REF IN connector.|
| :- | :- |
|NIRFSG\_VAL\_CLK\_IN\_STR|Uses the clock signal present at the front panel CLK IN connector as the Reference Clock source. This value is not valid for the PXIe-5644/5645/5646 or PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841/5841 with PXIe-5655.|
|NIRFSG\_VAL\_REF\_IN\_STR|Uses the clock signal present at the front panel REF IN connector as the Reference Clock source.<br><br>**PXIe-5830/5831—**For the PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe-3621 REF OUT connector. For the PXIe-5831/5832, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. For the PXIe-5830, lock the external signal to the PXIe-3621 REF IN connector. For the PXIe-5831/5832, lock the external signal to the PXIe-3622 REF IN connector.<br><br>**PXIe-5831/5832 with PXIe-5653—**Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector. Lock the external signal to the PXIe-5653 REF IN connector.<br><br>**PXIe-5841 with PXIe-5655—**Lock to the signal at the REF IN connector on the associated PXIe-5655. Connect the PXIe-5655 REF OUT connector to the PXIe-5841 REF IN connector.|
|NIRFSG\_VAL\_PXI\_CLK\_STR|Uses the PXI\_CLK signal, which is present on the PXI backplane, as the Reference Clock source.|
|NIRFSG\_VAL\_REF\_IN\_2\_STR|This value is not valid on any supported devices.|
|NIRFSG\_VAL\_PXI\_CLK\_MASTER\_STR|This value is valid on only the PXIe-5831/5832 with PXIe-5653. <br><br>**PXIe-5831/5832 with PXIe-5653—**NI-RFSG configures the PXIe-5653 to export the Reference clock and configures the PXIe-5820 and PXIe-3622 to use NIRFSG\_VAL\_PXI\_CLK\_STR as the Reference Clock source. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXI chassis REF IN connector.|
**Default Value:** NIRFSG\_VAL\_ONBOARD\_CLOCK\_STR

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Timing Configurations
# Configuration List

# **NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150096|ViString|R/W|None|[niRFSG_CreateConfigurationList](#chmtopic27)|
## **Description**
Specifies the name of the configuration list to make active. When you get or set an attribute and it is in the configuration list configuration, the attribute is set to or read from the active list step of the active configuration list.

If the NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST attribute is set to "" (empty string), no list is active.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5650/5651/5652 and PXIe-5673E, when this attribute is set to a valid list name, the [NIRFSG_ATTR_FREQUENCY_SETTLING_UNITS](#chmtopic310) attribute supports only NIRFSG\_VAL\_TIME\_AFTER\_IO as a valid value.|
| :- | :- |
**Default Value:** ""

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
# **NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST\_STEP**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150097|ViInt64|R/W|None|[niRFSG_CreateConfigurationListStep](#chmtopic28)|
## **Description**
Specifies the step in the configuration list for RF list mode that you want to make active for configuration or initiation.

Activating a list makes all attributes in the list reflect the value of the attributes that correspond to the set specified by the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](#chmtopic170) and the NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST\_STEP attributes.

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_IS\_DONE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150175|ViBoolean|RO|None|None|
## **Description**
Returns whether the configuration list is still running or done. To read this attribute, the device must be in the Generation state.

**Defined Values:**

|VI\_TRUE|The configuration list is done.|
| :- | :- |
|VI\_FALSE|The configuration list is still running.|
**Supported Devices:** PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E

**Related Topics**

RF List Mode

Using RF List Mode
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_REPEAT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150102|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the configuration list runs only once or continuously.

**Defined Values:**

|NIRFSG\_VAL\_CONTINUOUS|NI-RFSG runs the configuration list continuously.|
| :- | :- |
|NIRFSG\_VAL\_SINGLE|NI-RFSG runs the configuration list only once.|
**Default Value:** NIRFSG\_VAL\_CONTINUOUS

**Supported Devices:** PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673E

**Related Topics**

RF List Mode

Using RF List Mode
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_IN\_PROGRESS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150122|ViReal64|RO|None|None|
## **Description**
Returns the configuration list step that is currently programmed to the hardware. The list is zero-indexed. You can query this attribute only when a list is executed.

PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673E: This attribute can be read only when a configuration list is running.

PXIe-5644/5645/5646: This attribute always returns 0 when the configuration list is not running.

PXIe-5820/5830/5831/5832/5840/5841: If the configuration list is not running, this attribute returns the last step of a configuration list that is programmed to the hardware. If the device was last initiated without an active configuration list, this attribute returns 0.

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
# De Embedding

# **NIRFSG\_ATTR\_DEEMBEDDING\_TYPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the type of de-embedding to apply to measurements on the specified port.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViInt32 function to specify the name of the port to configure for de-embedding.

If you set this attribute to NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_SCALAR or NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_VECTOR, NI-RFSG adjusts the instrument settings and the returned data to remove the effects of the external network between the instrument and the DUT.

PXIe-5831/5832: NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR is only supported for TRX Ports.

**Defined Values:**

|NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_NONE (3900)|De-embedding is not applied to the measurement.|
| :- | :- |
|NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_SCALAR (3901)|De-embeds the measurement using only the gain term.|
|NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_VECTOR (3902)|De-embeds the measurement using the gain term and the reflection term.|
**Default Value**: NIRFSG\_VAL\_DEEMBEDDING\_TYPE\_SCALAR

**Valid Values for PXIe-5830/5840/5841** : NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR or NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_NONE

**Valid Values for PXIe-5831/5832:** NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_VECTOR, NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_SCALAR, or NIRFSA\_VAL\_DEEMBEDDING\_TYPE\_NONE

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DEEMBEDDING\_SELECTED\_TABLE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Selects the de-embedding table to apply to the measurements on the specified port.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViString function to specify the name of the port to configure for de-embedding.

If de-embedding is enabled, NI-RFSG uses the specified table to remove the effects of the external network between the instrument and the DUT.

Use the niRFSG_CreateDeembeddingSparameterTableArray function to create tables.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DEEMBEDDING\_GAIN**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|RO|None|
## **Description**
Returns the de-embedding gain applied to compensate for the mismatch on the specified port. If de-embedding is enabled, NI-RFSG uses the returned compensation gain to remove the effects of the external network between the instrument and the DUT.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
# Device Characteristics

# **NIRFSG\_ATTR\_AE\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150182|ViReal64|RO|None|None|
## **Description**
Returns the amplitude extender module temperature in degrees Celsius.

**Units**: degrees Celsius (°C)

**Supported Devices:** PXIe-5654 with PXIe-5696 
# **NIRFSG\_ATTR\_ARB\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150068|ViReal64|RO|None|None|
## **Description**
Returns the AWG module temperature in degrees Celsius.

PXIe-5820/5840/5841: If you query this attribute during RF list mode, list steps may take longer to complete during list execution.

**Units**: degrees Celsius (°C)

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5840/5841 
# **NIRFSG\_ATTR\_DEVICE\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150017|ViReal64|RO|None|None|
## **Description**
Returns the device temperature. If the NI-RFSG session is controlling multiple devices, this attribute returns the temperature of the primary NI RF device. The NI-RFSG session is opened using the primary RF device name.

Serial signals between the sensor and the system control unit could modulate the signal being generated, thus causing phase spurs. After the device thoroughly warms up, its temperature varies only slightly (less than 1 degree Celsius) and slowly, and it is not necessary to constantly poll this temperature sensor.

PXIe-5644/5645/5646, PXIe-5820/5840/5841: If you query this attribute during RF list mode, list steps may take longer to complete during list execution.

PXIe-5830/5831/5832: To use this attribute, you must first set the channelName parameter of the niRFSG_SetAttributeViReal64 function to using the appropriate string for your instrument configuration. Setting the niRFSG\_SetAttributeViReal64 function is not required for the PXIe-3621/3622. Refer to the following table to determine which strings are valid for your configuration.

|**Hardware Module**|**TRX Port Type**|**Active Channel String**|
| :-: | :-: | :-: |
|PXIe-3621/3622|—|if or "" (empty string)|
|PXIe-5820|—|fpga|
|First connected mmRH-5582|DIRECT TRX PORTS Only|rf0|
||SWITCHED TRX PORTS [0-7]|rf0switch0|
||SWITCHED TRX PORTS [0-7]|rf0switch1|
|Second connected mmRH-5582|DIRECT TRX PORTS Only|rf1|
||SWITCHED TRX PORTS [0-7]|rf1switch0|
||SWITCHED TRX PORTS [0-7]|rf1switch1|
**Units**: degrees Celsius (°C)

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Temperature Monitoring

Thermal Shutdown
# **NIRFSG\_ATTR\_FPGA\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150211|ViReal64|RO|None|None|
## **Description**
Returns the FPGA temperature in degrees Celsius.

Serial signals between the sensor and the system control unit can potentially modulate the signal being generated, thus causing phase spurs. After the device thoroughly warms up, its temperature varies only slightly (less than 1 degree Celsius) and slowly, and it is not necessary to constantly poll this temperature sensor.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you query this attribute during RF list mode, list steps may take longer to complete during list execution.|
| :- | :- |
**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_LO\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150075|ViReal64|RO|None|None|
## **Description**
Returns the LO module temperature in degrees Celsius.

PXIe-5840/5841: If you query this attribute during RF list mode, list steps may take longer to complete during list execution.

**Units**: degrees Celsius (°C)

**Supported Devices:** PXIe-5673/5673E, PXIe-5840/5841 
# **NIRFSG\_ATTR\_MODULE\_POWER\_CONSUMPTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150210|ViReal64|RO|None|None|
## **Description**
Returns the total power consumption of the device.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you query this attribute during RF list mode, list steps may take longer to complete during list execution.|
| :- | :- |
**Units:** watts

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_MODULE\_REVISION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150084|ViString|RO|None|None|
## **Description**
Returns the module revision letter. If the NI-RFSG session is controlling multiple modules, this attribute returns the revision letter of the primary RF module. The NI-RFSG session is opened using the primary RF device name.

**Supported Devices:** PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Identifying Module Revision
# Options

# **NIRFSG\_ATTR\_FAST\_TUNING\_OPTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150188|ViBoolean|RO|None|None|
## **Description**
Returns whether the NI RF signal generator has the fast tuning option available.

**Defined Values:**

|VI\_TRUE|The RF signal generator has the fast 100 µs tuning option.|
| :- | :- |
|VI\_FALSE|The RF signal generator has the 1 ms tuning option.|
**Supported Devices:** PXIe-5654/5654 with PXIe-5696

**Related Topics**

Frequency Tuning Times
# **NIRFSG\_ATTR\_SERIAL\_NUMBER**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150026|ViString|RO|N/A|None|None|
## **Description**
Returns the serial number of the RF module. If the NI-RFSG session is controlling multiple modules, this attribute returns the serial number of the primary RF module. 

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_TEMPERATURE\_READ\_INTERVAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150212|ViReal64|R/W|None|None|
## **Description**
Specifies the minimum time between temperature sensor readings.

**Units:** Seconds

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# Device Specific

# Vector Signal Transceiver

# Device Specific Device Characteristics

# **NIRFSG\_ATTR\_FPGA\_BITFILE\_PATH**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
## **Description**
Returns a string containing the path to the location of the current NI-RFSG instrument driver FPGA extensions bitfile, a .lvbitx file, that is programmed on the device. You can specify the bitfile location using the Driver Setup string in the **optionString** parameter of the [niRFSG_InitWithOptions](#chmtopic83) function.

NI-RFSG instrument driver FPGA extensions enable you to use pre-compiled FPGA bitfiles to customize the behavior of the vector signal transceiver FPGA while maintaining the functionality of the NI-RFSG instrument driver. 

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

NI-RFSG Instrument Driver FPGA Extensions

Driver Setup Options
# **NIRFSG\_ATTR\_FPGA\_TARGET\_NAME**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150251|ViString|RO|None|None|
## **Description**
Returns a string that contains the name of the FPGA target being used. This name can be used with the RIO open session to open a reference to the FPGA. 

This attribute is channel dependent if multiple FPGA targets are supported.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
# Device Specific Events

# **NIRFSG\_ATTR\_EVENTS\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150154|ViReal64|R/W|None|None|
## **Description**
Specifies the delay, in seconds, applied to the Started Event, Done Event, and all Marker Events with respect to the analog output of the RF signal generator. To set this attribute, the NI-RFSG device must be in the Configuration or Generation state.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   If you decrease the event delay during generation, some markers may be dropped.|
| :- | :- |
By default, markers and events are delayed to align with the waveform data generated from the device. This attribute adds an additional delay to markers and events. Use this attribute to adjust the time delay between events and the corresponding data. 

**Units:** Seconds

**Valid Values:**

PXIe-5644/5645: -1.217 μs to 67.050 μs

PXIe-5646: -0.896 μs to 64.640 μs

PXIe-5820/5830/5831/5832/5840/5841: 0 μs to 3.276 μs

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# IQ Out Port

# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_CARRIER\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150145|ViReal64|R/W|None|None|
## **Description**
Specifies the frequency of the I/Q OUT port signal. The onboard signal processing (OSP) applies the specified frequency shift to the I/Q data before the data is sent to the digital-to-analog converter (DAC). To set this attribute, the NI-RFSG device must be in the Configuration state.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** For the PXIe-5820, NI recommends using the [NIRFSG_ATTR_FREQUENCY](#chmtopic308) attribute.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**Units:** hertz (Hz)

**Valid Values:**

PXIe-5645: -60 MHz to 60 MHz

PXIe-5820: -500 MHz to 500 MHz

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_COMMON\_MODE\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150148|ViReal64|R/W|None|None|
## **Description**
Specifies the common-mode offset applied to the signals generated at each differential output terminal. This attribute applies only when you set the [NIRFSG_ATTR_IQ_OUT_PORT_TERMINAL_CONFIGURATION](#chmtopic197) attribute to NIRFSG\_VAL\_DIFFERENTIAL. Common-mode offset shifts both positive and negative terminals in the same direction.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
To set this attribute, the NI-RFSG device must be in the Configuration state.

**Units:** Volts

**Valid Values:**

PXIe-5645: -0.8 V to 0.8 V if you set the [NIRFSG_ATTR_IQ_OUT_PORT_LOAD_IMPEDANCE](#chmtopic194) attribute to 50 Ω. The valid values are -1.2 V to 1.2 V if you set the NIRFSG\_ATTR\_IQ\_OUT\_PORT\_LOAD\_IMPEDANCE attribute to 100 Ω.

PXIe-5820: -0.25 V to 1.5 V 

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The valid range is dependent on the load impedance.|
| :- | :- |
**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_LEVEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150147|ViReal64|R/W|None|None|
## **Description**
Specifies the amplitude of the generated signal in volts, peak-to-peak (Vpk-pk). For example, if you set this attribute to 1.0, the output signal ranges from -0.5 volts to 0.5 volts.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

To set this attribute, the NI-RFSG device must be in the Configuration state.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
Refer to the specifications document for your device for allowable output levels. 

**Units:** Volts, peak-to-peak (Vpk-pk)

**Valid Values:**

PXIe-5645: 1 Vpk-pk maximum if you set the [NIRFSG_ATTR_IQ_OUT_PORT_TERMINAL_CONFIGURATION](#chmtopic197) attribute to NIRFSG\_VAL\_DIFFERENTIAL, and 0.5 Vpk-pk maximum if you set the NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TERMINAL\_CONFIGURATION attribute to NIRFSG\_VAL\_SINGLE\_ENDED.

PXIe-5820: 3.4 Vpk-pk maximum for signal bandwidth less than 160 MHz, and 2 Vpk-pk maximum for signal bandwidth greater than 160 MHz.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The valid values are only applicable when you set the [NIRFSG_ATTR_IQ_OUT_PORT_LOAD_IMPEDANCE](#chmtopic194) attribute to 50 Ω and when you set the [NIRFSG_ATTR_IQ_OUT_PORT_OFFSET](#chmtopic195) attribute to 0.|
| :- | :- |
**Default Value:** 0.5 volts

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_LOAD\_IMPEDANCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150163|ViReal64|R/W|None|None|
## **Description**
Specifies the load impedance connected to the I/Q OUT port. To set this attribute, the NI-RFSG device must be in the Configuration state.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**Units:** Ohms

**Valid Values:** Any value greater than 0. Values greater than or equal to 1 megaohms (MΩ) are interpreted as high impedance.

**Default Value:** 50 Ω if you set the [NIRFSG_ATTR_IQ_OUT_PORT_TERMINAL_CONFIGURATION](#chmtopic197) attribute to NIRFSG\_VAL\_SINGLE\_ENDED, and 100 Ω if you set the NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TERMINAL\_CONFIGURATION attribute to NIRFSG\_VAL\_DIFFERENTIAL.

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150149|ViReal64|R/W|None|None|
## **Description**
Specifies the value, in volts, that the signal generator adds to the arbitrary waveform data. To set this attribute, the NI-RFSG device must be in the Configuration state.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

PXIe-5645: The waveform may be scaled in DSP prior to adding offset and the device state may be changed in order to accommodate the requested offset.

PXIe-5820: The waveform is not automatically scaled in DSP. To prevent DSP overflows, use the [NIRFSG_ATTR_ARB_PRE_FILTER_GAIN](#chmtopic136) attribute to scale the waveform to provide additional headroom for offsets. 

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**Units:** Volts

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150161|ViReal64|RO|None|None|
## **Description**
Returns the temperature, in degrees Celsius, of the I/Q Out circuitry on the device.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you query this attribute during RF list mode, list steps may take longer to complete during list execution.|
| :- | :- |
**Units:** Degrees Celsius

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSG\_ATTR\_IQ\_OUT\_PORT\_TERMINAL\_CONFIGURATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150146|ViInt32|R/W|None|None|
## **Description**
Specifies whether to use the I/Q OUT port for differential configuration or single-ended configuration. If you set this attribute to NIRFSG\_VAL\_SINGLE\_ENDED, you must terminate the negative I and Q output connectors with a 50 Ohm termination.

If you set this attribute to NIRFSG\_VAL\_SINGLE\_ENDED, the positive I and Q connectors generate the resulting waveform. If you set this attribute to NIRFSG\_VAL\_DIFFERENTIAL, both the positive and negative I and Q connectors generate the resulting waveform.

To use this attribute, you must use the channelName parameter of the niRFSG_SetAttributeViInt32 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_DIFFERENTIAL|Sets the terminal configuration to differential.|
| :- | :- |
|NIRFSG\_VAL\_SINGLE\_ENDED|Sets the terminal configuration to single-ended.|
**Default Value:** NIRFSG\_VAL\_DIFFERENTIAL

PXIe-5820: The only valid value for this attribute is NIRFSG\_VAL\_DIFFERENTIAL. 

**Supported Devices:** PXIe-5645, PXIe-5820

**Related Topics**

Differential and Single-Ended Operation (I/O Interface)
# Device Specific Vector Signal Transceiver Signal Path

# **NIRFSG\_ATTR\_ABSOLUTE\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150225|ViReal64|R/W|None|None|
## **Description**
Specifies the sub-Sample Clock delay, in seconds, to apply to the I/Q waveform. Use this attribute to reduce the trigger jitter when synchronizing multiple devices with NI-TClk. This attribute can also help maintain synchronization repeatability by writing the absolute delay value of a previous measurement to the current session.

To set this attribute, the NI-RFSG device must be in the Configuration state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If this attribute is set, NI-TClk cannot perform any sub-Sample Clock adjustment.|
| :- | :- |


|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The resolution of this attribute is a function of the I/Q sample period at 15E(-6) times that sample period. |
| :- | :- |
**Units:** Seconds

**Valid Values:** Plus or minus half of one Sample Clock period

**Supported Devices:** PXIe-5820/5840/5841
# **NIRFSG\_ATTR\_INTERPOLATION\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150153|ViReal64|R/W|None|None|
## **Description**
Specifies the delay, in seconds, to apply to the I/Q waveform. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Units:** Seconds

**Valid Values:** Plus or minus half of one I/Q sample period 

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150151|ViReal64|R/W|None|None|
## **Description**
Specifies the step size for tuning the local oscillator (LO) phase-locked loop (PLL).

When the [NIRFSG_ATTR_LO_PLL_FRACTIONAL_MODE_ENABLED](#chmtopic202) attribute is enabled, the specified step size affects the fractional spur performance of the device. When the NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute is disabled, the specified step size affects the phase noise performance of the device.

The valid values for this attribute depend on the NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute.

**PXIe-5644/5645/5646**—If you disable the NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute, the specified value is coerced to the nearest valid value. 

**PXIe-5840/5841**—If you disable the NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute, the specified value is coerced to the nearest valid value that is less than or equal to the desired step size.

|NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED <br>**Attribute Setting**|NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE <br>**Attribute Valid Values on PXIe-5644/5645**|NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE <br>**Attribute Valid Values on PXIe-5646**|NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE <br>**Attribute Valid Values on PXIe-5840/5841**|NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE <br>**Attribute Valid Values on PXIe-5830/5831/5832**||NIRFSG\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE <br>**Attribute Valid Values on PXIe-5841 with PXIe-5655\***|
| :- | :- | :- | :- | :- | :- | :- |
|||||LO1|LO2||
|NIRFSG\_VAL\_ENABLE|50 kHz to 24 MHz|50 kHz to 25 MHz|50 kHz to 100 MHz|8 Hz to 400 MHz|4 Hz to 400 MHz|1 nHz to 50 MHz|
|NIRFSG\_VAL\_DISABLE|4 MHz, 5 MHz, 6 MHz, 12 MHz, or 24 MHz|2 MHz, 5 MHz, 10 MHz, or 25 MHz|1 MHz, 5 MHz, 10 MHz, 25 MHz, 50 MHz, or 100 MHz|—|—||
|\* Values up to 100 MHz are coerced to 50 MHz.|||||||
**Units:** hertz (Hz)

**Default Values:**

PXIe-5644/5645/5646: 200 kHz

PXIe-5830: 2 MHz

PXIe-5831/5832 (RF port): 8 MHz

PXIe-5831/5832 (IF port): 2 MHz, 4 MHz

PXIe-5840/5841:

- Fractional mode: 500 kHz
- Integer mode: 10 MHz for frequencies less than or equal to 4 GHz. 20 MHz for frequencies greater than 4 GHz.

PXIe-5841 with PXIe-5655: 500 kHz

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_LO\_VCO\_FREQUENCY\_STEP\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150257|ViReal64|R/W|None|None|
## **Description**
Specifies the step size for tuning the internal voltage-controlled oscillator (VCO) used to generate the LO signal. 

**Valid Values**:

LO1: 1 Hz to 50 MHz

LO2: 1 Hz to 100 MHz

**Default Value**: 1 MHz

**Supported Devices**: PXIe-5830/5831/5832
# **NIRFSG\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150152|ViInt32|R/W|None|None|
## **Description**
Specifies whether to use fractional mode for the local oscillator (LO) phase-locked loop (PLL). This attribute enables or disables fractional frequency tuning in the LO. Fractional mode provides a finer frequency step resolution and allows smaller values for the [NIRFSG_ATTR_LO_FREQUENCY_STEP_SIZE](#chmtopic200) attribute. However, fractional mode may introduce non-harmonic spurs.

This attribute applies only if you set the [NIRFSG_ATTR_LO_SOURCE](#chmtopic203) attribute to NIRFSG\_VAL\_LO\_SOURCE\_ONBOARD\_STR.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViInt32 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5841 with PXIe-5655, this attribute is ignored if the PXIe-5655 is used as the LO source.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Enables fractional mode for the LO PLL.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Disables fractional mode for the LO PLL.|
**Default Value:** NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841

**Related Topics**

Refer to the local oscillators topic appropriate to your device for more information about using fractional mode.
# **NIRFSG\_ATTR\_LO\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150150|ViString|R/W|None|None|
## **Description**
Specifies whether to use the internal or external local oscillator (LO) source. If the NIRFSG\_ATTR\_LO\_SOURCE attribute is set to "" (empty string), NI-RFSG uses the internal LO source. To set this attribute, the NI-RFSG device must be in the Configuration state.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViString function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** For the PXIe-5841 with PXIe-5655, RF list mode is not supported when this attribute is set to NIRFSG\_VAL\_LO\_SOURCE\_SG\_SA\_SHARED\_STR.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_LO\_SOURCE\_ONBOARD\_STR|Uses an internal LO as the LO source. If you specify an internal LO source, the LO is generated inside the device itself. <br><br>**PXIe-5831/5832—**This configuration uses the onboard LO of the PXIe-3622, using the LO2 stage. <br><br>**PXIe-5831/5832 with PXIe-5653—**This configuration uses the onboard LO of the PXIe-5653 when associated with the PXIe-3622. <br><br>**PXIe-5841 with PXIe-5655—**This configuration uses the onboard LO of the PXIe-5655. |
| :- | :- |
|NIRFSG\_VAL\_LO\_SOURCE\_LO\_IN\_STR|Uses an external LO as the LO source. Connect a signal to the LO IN connector on the device and use the [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) attribute to specify the LO frequency.|
|NIRFSG\_VAL\_LO\_SOURCE\_SECONDARY\_STR|Uses the PXIe-5831/5840 internal LO as the LO source. This value is valid only on the PXIe-5831 with PXIe-5653 and PXIe-5832 with PXIe-5653.|
|NIRFSG\_VAL\_LO\_SOURCE\_SG\_SA\_SHARED\_STR|Uses the same internal LO during NI-RFSA and NI-RFSG sessions. NI-RFSG selects an internal synthesizer and the synthesizer signal is switched to both the RF In and RF Out mixers. This value is valid only on the PXIe-5830/5831/5832/5841 with PXIe-5655. |
|NIRFSG\_VAL\_LO\_SOURCE\_AUTOMATIC\_SG\_SA\_SHARED\_STR|NI-RFSG internally makes the configuration to share the LO between NI-RFSA and NI-RFSG. This value is valid only on the PXIe-5820/5830/5831/5832/5840/5841. |
**Default Value:** NIRFSG\_VAL\_LO\_SOURCE\_ONBOARD\_STR

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 LO Sharing Using NI-RFSA and NI-RFSG

PXIe-5831/5832 LO Sharing Using NI-RFSA and NI-RFSG
# **NIRFSG\_ATTR\_OUTPUT\_PORT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150144|ViInt32|R/W|None|None|
## **Description**
Specifies the connector(s) to use to generate the signal. To set this attribute, the NI-RFSG device must be in the Configuration state.

You must write complex I and Q data for all options. The Q data has no effect if you set this attribute to I Only and set the [NIRFSG_ATTR_IQ_OUT_PORT_CARRIER_FREQUENCY](#chmtopic191) attribute to 0. If you set the NIRFSG\_ATTR\_IQ\_OUT\_PORT\_CARRIER\_FREQUENCY attribute to a value other than 0, the onboard signal processing (OSP) frequency shifts I and Q as a complex value and outputs the real portion of the result on the I connector(s) of the device.

If you set the NIRFSG\_ATTR\_OUTPUT\_PORT attribute to NIRFSG\_VAL\_I\_ONLY or NIRFSG\_VAL\_IQ\_OUT, the [NIRFSG_ATTR_IQ_OUT_PORT_TERMINAL_CONFIGURATION](#chmtopic197) attribute applies.

**Defined Values:**

|NIRFSG\_VAL\_RF\_OUT|Enables the RF OUT port. This value is not valid for the PXIe-5820.|
| :- | :- |
|NIRFSG\_VAL\_IQ\_OUT|Enables the I/Q OUT port. This value is valid on only the PXIe-5645 and PXIe-5820.|
|NIRFSG\_VAL\_CAL\_OUT|Enables the CAL OUT port.|
|NIRFSG\_VAL\_I\_ONLY|Enables the I connectors of the I/Q OUT port. This value is valid on only the PXIe-5645.|
**Default Value:**

PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841: NIRFSG\_VAL\_RF\_OUT

PXIe-5820: NIRFSG\_VAL\_IQ\_OUT

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_RELATIVE\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150220|ViReal64|R/W|None|None|
## **Description**
Specifies the delay, in seconds, to apply to the I/Q waveform.

Relative delay allows for delaying the generated signal from one device relative to the generated signal of another device after those devices have been synchronized. You can achieve a negative relative delay by delaying both synchronized devices by the same value (1 μs) before generation begins and then changing the relative delay to a smaller amount than the initial value on only one of the devices.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  To obtain a negative relative delay when synchronizing the PXIe-5840/5841 with a module that does not support this attribute, use the NITCLK\_ATTR\_SAMPLE\_CLOCK\_DELAY attribute. |
| :- | :- |
To set this attribute, the NI-RFSG device must be in the Configuration or Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The resolution of this attribute is a function of the I/Q sample period at 15E(-6) of the sample period but not worse than one Sample Clock period. |
| :- | :- |
**Units:** Seconds

**Valid Values:** 0 μs to 3.2 μs

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

NI-TClk Overview
# **NIRFSG\_ATTR\_RF\_BLANKING\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150162|ViString|R/W|None|None|
## **Description**
Specifies the Marker Event at which RF blanking occurs. RF blanking quickly attenuates the RF OUT signal. Use Marker Events to toggle the state of RF blanking. The RF Output always starts in the unblanked state.

To set this attribute, the NI-RFSG device must be in the Configuration state.

You can specify Marker Events by using scripts to trigger blanking at a certain point in a waveform. For example, if you set this attribute to NIRFSG\_VAL\_MARKER0, and marker0 occurs on samples 1,000 and 2,000 of a script, then the RF Output will be blanked (attenuated) between samples 1,000 and 2,000.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The shortest supported blanking interval is eight microseconds.|
| :- | :- |
PXIe-5645: This attribute is ignored if you are using the I/Q ports.

PXIe-5830/5831/5832: The only valid value for this attribute is "" (empty string).

PXIe-5840/5841: RF blanking does not occur for frequencies below 120 MHz.

**Valid Values:**

|"" (empty string)|RF blanking is disabled.|
| :- | :- |
|NIRFSG\_VAL\_MARKER0|RF blanking is tied to marker0.|
|NIRFSG\_VAL\_MARKER1|RF blanking is tied to marker1.|
|NIRFSG\_VAL\_MARKER2|RF blanking is tied to marker2.|
|NIRFSG\_VAL\_MARKER3|RF blanking is tied to marker3.|
**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_SELECTED\_PORTS**
## ** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150241|ViString|R/W|None|None|
## **Description**
Specifies the port to configure.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  When using RF list mode, ports cannot be shared with NI-RFSA.|
| :- | :- |
**Valid Values**:

PXIe-5644/5645/5646, PXIe-5820/5840/5841: "" (empty string)

PXIe-5830: if0, if1

PXIe-5831/5832: if0, if1, rf*<0-1>*/port*<x>*, where *0-1* indicates one (*0*) or two (*1*) mmRH-5582 connections and *x* is the port number on the mmRH-5582 front panel.

**Default Value:**

PXIe-5644/5645/5646, PXIe-5820/5840/5841: "" (empty string)

PXIe-5830/5831/5832: if0

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

[NIRFSG_ATTR_AVAILABLE_PORTS](#chmtopic208)
# **NIRFSG\_ATTR\_AVAILABLE\_PORTS**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150249|ViString|RO|None|None|
## **Description**
Returns a comma-separated list of the ports available for use based on your instrument configuration.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# Device Specific Vector Signal Transceiver Triggers

# **NIRFSG\_ATTR\_SYNC\_SAMPLE\_CLOCK\_DIST\_LINE**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViString|R/W|None|None|
## **Description**
Specifies which external trigger line distributes the Sample Clock sync signal. When synchronizing the Sample Clock between multiple devices, configure all devices to use the same Sample Clock sync distribution line.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5646

**Related Topics**

Synchronization Using NI-RFSA and NI-RFSG—Refer to this topic for more information about PXIe-5646 device synchronization.
# **NIRFSG\_ATTR\_SYNC\_SAMPLE\_CLOCK\_MASTER**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the device is the master device when synchronizing the Sample Clock between multiple devices. The master device distributes the Sample Clock sync signal to all devices in the system through the Sample Clock sync distribution line.

When synchronizing the Sample Clock, one device must always be designated as the master. The master device actively drives the Sample Clock sync distribution line.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Sample Clock.|
| :- | :- |
|VI\_FALSE|The device is not the master for synchronizing the Sample Clock.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5646

**Related Topics**

Synchronization Using NI-RFSA and NI-RFSG—Refer to this topic for more information about PXIe-5646 device synchronization.
# **NIRFSG\_ATTR\_SYNC\_SCRIPT\_TRIGGER\_DIST\_LINE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150143|ViString|R/W|None|None|
## **Description**
Specifies which external trigger line distributes the synchronized Script Trigger signal. When synchronizing the Script Trigger, configure all devices to use the same Script Trigger distribution line.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646

**Related Topics**

Script Trigger

Synchronizing Sample Clock and Sampled Reference Clock Signals

Refer to the Synchronization Using NI-RFSA and NI-RFSG topic appropriate to your device for more information about device synchronization for vector signal transceivers.
# **NIRFSG\_ATTR\_SYNC\_SCRIPT\_TRIGGER\_MASTER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150142|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the device is the master device when synchronizing the Script Trigger.

The master device distributes the synchronized Script Trigger to all devices in the system through the Script Trigger distribution line.

When synchronizing the Script trigger, one device must always be designated as the master. The master device actively drives the Script Trigger distribution line. For slave devices, set the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute to NIRFSG\_VAL\_DIGITAL\_EDGE, and set the [NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE](#chmtopic337) attribute to sync\_script.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Script Trigger.|
| :- | :- |
|VI\_FALSE|The device is not the master for synchronizing the Script Trigger.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646

**Related Topics**

Script Trigger

Synchronizing Sample Clock and Sampled Reference Clock Signals

Refer to the Synchronization Using NI-RFSA and NI-RFSG topic appropriate to your device for more information about device synchronization for vector signal transceivers.
# **NIRFSG\_ATTR\_SYNC\_START\_TRIGGER\_DIST\_LINE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150156|ViString|R/W|None|None|
## **Description**
Specifies which external trigger line distributes the synchronized Start Trigger signal. When synchronizing the Start Trigger, configure all devices to use the same Start Trigger distribution line.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646

**Related Topics**

Start Trigger

Refer to the Synchronization Using NI-RFSA and NI-RFSG topic appropriate to your device for more information about device synchronization for vector signal transceivers.
# **NIRFSG\_ATTR\_SYNC\_START\_TRIGGER\_MASTER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150155|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the device is the master device when synchronizing the Start Trigger. The master device distributes the synchronized Start Trigger to all devices in the system through the Start Trigger distribution line.

When synchronizing the Start Trigger, one device must always be designated as the master. The master device actively drives the Start Trigger distribution line. For slave devices, set the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute to NIRFSG\_VAL\_DIGITAL\_EDGE, and set the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic344) attribute to sync\_script.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Start Trigger.|
| :- | :- |
|VI\_FALSE|The device is not the master for synchronizing the Start Trigger.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646

**Related Topics**

Start Trigger

Refer to the Synchronization Using NI-RFSA and NI-RFSG topic appropriate to your device for more information about device synchronization for vector signal transceivers.
# Device Specific Vector Signal Transceiver Upconverter

# **NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150160|ViReal64|R/W|None|None|
## **Description**
This attribute offsets the [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) from the RF frequency. Use this attribute to keep the local oscillator (LO) leakage at a determined offset from the RF signal.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  You cannot set the NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY attribute or the [NIRFSG_ATTR_ARB_CARRIER_FREQUENCY](#chmtopic117) attribute at the same time as the NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET attribute.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Resetting this attribute disables the upconverter frequency offset.|
| :- | :- |
**Valid Values:**

PXIe-5644/5645: -42 MHz to 42 MHz

PXIe-5646: -100 MHz to 100 MHz

PXIe-5830/5831/5832/5840/5841: -625 MHz to 625 MHz

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# Events

# **NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_SETTLED\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150129|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination terminal for exporting the Configuration Settled event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|TRIG IN/OUT terminal.|
**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_CONFIGURATION\_SETTLED\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150194|ViString|RO|None|None|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5820/5830/5831/5832/5840/5841

**Default Values**:

PXIe-5654/5654 with PXIe-5696: /*ModuleName*/ConfigurationSettledEvent, where *ModuleName* is the name of your device in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/ConfigurationSettledEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/ConfigurationSettledEvent, where *ModuleName* is the name of your device in MAX.

**Related Topics**

Events

Syntax for Terminal Names
# **NIRFSG\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150063|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Done event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150113|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/DoneEvent, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/DoneEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/DoneEvent, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Marker

# **NIRFSG\_ATTR\_MARKER\_EVENT\_OUTPUT\_BEHAVIOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150206|ViInt32|R/W|None|None|
## **Description**
Specifies the output behavior for the Marker Event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_PULSE|Specifies the Marker Event output behavior as pulse. |
| :- | :- |
|NIRFSG\_VAL\_TOGGLE|Specifies the Marker Event output behavior as toggle. |
**Default Value:** NIRFSG\_VAL\_PULSE

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_MARKER\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150064|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Marker Event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events

PFI Lines

PXI Trigger Lines
# Pulse

# **NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH\_UNITS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150208|ViInt32|R/W|None|None|
## **Description**
Specifies the pulse width units for the Marker Event. This attribute is valid only when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_PULSE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_SECONDS|Specifies the Marker Event pulse width units as seconds. |
| :- | :- |
|NIRFSG\_VAL\_SAMPLE\_CLOCK\_PERIODS|Specifies the Marker Event pulse width units as Sample Clock periods. |
**Default Value:** NIRFSG\_VAL\_SECONDS

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150207|ViReal64|R/W|None|None|
## **Description**
Specifies the pulse width value for the Marker Event. Use the [NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH_UNITS](#chmtopic222) attribute to set the units for the pulse width value. This attribute is valid only when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_PULSE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Default Value:** 200 ns

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_MARKER\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150115|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/Marker*X*Event, where *AWGName* is the name of your associated AWG module in MAX and *X* is Marker Event 0 through 3.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/Marker*X*Event, where *BasebandModule* is the name of the baseband module of your device in MAX and *X* is Marker Event 0 through 3.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/Marker*X*Event, where *ModuleName* is the name of your device in MAX and *X* is Marker Event 0 through 3.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Toggle

# **NIRFSG\_ATTR\_MARKER\_EVENT\_TOGGLE\_INITIAL\_STATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150209|ViInt32|R/W|None|None|
## **Description**
Specifies the initial state for the Marker Event when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_TOGGLE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_DIGITAL\_LOW|Specifies the initial state of the Marker Event toggle behavior as digital low. |
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_HIGH|Specifies the initial state of the Marker Event toggle behavior as digital high. |
**Default Value:** NIRFSG\_VAL\_DIGITAL\_LOW

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_STARTED\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150065|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Started event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_STARTED\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150112|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/StartedEvent, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/StartedEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/StartedEvent, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Timer

# **NIRFSG\_ATTR\_TIMER\_EVENT\_INTERVAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150100|ViReal64|R/W|None|None|
## **Description**
Specifies the time before the timer emits an event after the task is started and specifies the time interval between Timer events after the first event.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5820/5840/5841, this attribute must be set for the timer to start. If you do not set this attribute, the timer is disabled.|
| :- | :- |
**Units**: seconds (s)

**Default Value:** 0

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# External_calibration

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
# Inherent_ivi_attributes

# Advanced_session_information

# **NIRFSG\_ATTR\_LOGICAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050305|ViString|RO|None|None|
## **Description**
Returns a string that contains the logical name you specified when opening the current IVI session. You can pass a logical name to the [niRFSG_init](#chmtopic3) function or the [niRFSG_InitWithOptions](#chmtopic83) function. The IVI Configuration Utility must contain an entry for the logical name. The logical name entry refers to a driver session section in the IVI Configuration file. The driver session section specifies a physical device and initial user options.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_IO\_RESOURCE\_DESCRIPTOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050304|ViString|RO|None|None|
## **Description**
Returns a string that contains the resource name NI-RFSG uses to identify the physical device. If you initialize NI-RFSG with a logical name, this attribute contains the resource name that corresponds to the entry in the IVI Configuration Utility. If you initialize NI-RFSG with the resource name, this attribute contains that value.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DRIVER\_SETUP**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050007|ViString|RO|None|None|
## **Description**
Returns a string that contains the initial values for attributes that are specific to NI-RFSG.

The Driver Setup string is in the following format: 

*Tag*:*Value*

*Tag* is the name of the Driver Setup string attribute. *Value* is the value set to the attribute. If multiple attributes are set, their assignments are separated with a semicolon.

This attribute only returns the Driver Setup string that has already been defined. Refer to the [niRFSG_InitWithOptions](#chmtopic83) function for additional information about the **optionString** parameter.

**Default Value:** "" (empty string)

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5840/5841

**Related Topics**

Driver Setup Options—Refer to this topic for more information about configuring the Driver Setup string.
# Driver_capabilities

# **NIRFSG\_ATTR\_GROUP\_CAPABILITIES**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050401|ViString|RO|None|None|
## **Description**
Returns a string that contains a comma-separated list of class-extension groups that NI-RFSG implements.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050327|ViString|RO|None|None|
## **Description**
Returns a string that contains a model code of the NI-RFSG device. For drivers that support more than one device, this attribute contains a comma-separated list of supported devices.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Driver_identification

# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050515|ViInt32|RO|None|None|
## **Description**
Returns the major version number of the class specification with which NI-RFSG is compliant.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050516|ViInt32|RO|None|None|
## **Description**
Returns the minor version number of the class specification with which NI-RFSG is compliant.

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050514|ViString|RO|None|None|
## **Description**
Returns a string that contains a brief description of NI-RFSG. This attribute returns **National Instruments RF Signal Generator Instrument Driver**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050302|ViString|RO|None|None|
## **Description**
Returns a string that contains the prefix for NI-RFSG. The name of each user-callable function in NI-RFSG starts with this prefix. This attribute returns **niRFSG**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050513|ViString|RO|None|None|
## **Description**
Returns a string that contains the name of the vendor that supplies NI-RFSG. This attribute returns **National Instruments**.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SPECIFIC\_DRIVER\_REVISION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050551|ViString|RO|None|None|
## **Description**
Returns a string that contains additional version information about NI-RFSG. For example, NI-RFSG can return **Driver: NI-RFSG 14.5.0, Compiler: MSVC 9.00, Components: IVI Engine 4.00, VISA-Spec 4.00** as the value of this attribute.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Instrument_identification

# **NIRFSG\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050510|ViString|RO|None|[niRFSG_revision_query](#chmtopic95)|
## **Description**
Returns a string that contains the firmware revision information for the NI-RFSG device you are currently using.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INSTRUMENT\_MANUFACTURER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050511|ViString|RO|None|None|
## **Description**
Returns a string that contains the name of the manufacturer of the NI-RFSG device you are currently using.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INSTRUMENT\_MODEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050512|ViString|RO|None|None|
## **Description**
Returns a string that contains the model number or name of the NI-RFSG device that you are currently using. For drivers that support more than one device, this attribute returns a comma-separated list of supported devices.

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# User_options

# **NIRFSG\_ATTR\_CACHE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050004|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to cache the value of attributes. When caching is enabled, NI-RFSG tracks the current NI-RFSG device settings and avoids sending redundant commands to the device. NI-RFSG can always cache or never cache particular attributes, regardless of the setting of this attribute. Call the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|Enables caching.|
| :- | :- |
|VI\_FALSE|Disables caching.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_INTERCHANGE\_CHECK**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050021|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to perform interchangeability checking and retrieve interchangeability warnings.

**Defined Values:**

|VI\_TRUE|Interchange check is enabled. |
| :- | :- |
|VI\_FALSE|Interchange check is disabled. |
**Default Value:** VI\_FALSE

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Enabling interchangeability check is not supported.|
| :- | :- |
**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_QUERY\_INSTRUMENT\_STATUS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050003|ViBoolean|R/W|None|None|
## **Description**
Specifies whether NI-RFSG queries the NI-RFSG device status after each operation. Querying the device status is useful for debugging. After you validate your program, set this attribute to VI\_FALSE to disable status checking and maximize performance.

NI-RFSG can choose to ignore status checking for particular attributes, regardless of the setting of this attribute. Use the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|NI-RFSG queries the instrument status after each operation.|
| :- | :- |
|VI\_FALSE|NI-RFSG does not query the instrument status.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_RANGE\_CHECK**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050002|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to validate attribute values and function parameters. Range checking parameters is very useful for debugging. After you validate your program, set this attribute to VI\_FALSE to disable range checking and maximize performance. NI-RFSG can choose to ignore range checking for particular attributes, regardless of the setting of this attribute. Use the [niRFSG_InitWithOptions](#chmtopic83) function to override the default value.

**Defined Values:**

|VI\_TRUE|Enable range checking.|
| :- | :- |
|VI\_FALSE|Disable range checking.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_RECORD\_COERCIONS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050006|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the IVI engine keeps a list of the value coercions it makes for integer and real type attributes.

**Defined Values:**

|VI\_TRUE|The IVI engine keeps a list of coercions.|
| :- | :- |
|VI\_FALSE|The IVI engine does not keep a list of coercions.|
**Default Value:** VI\_FALSE

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Enabling record value coercions is not supported.|
| :- | :- |
**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_SIMULATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1050005|ViBoolean|R0|None|None|
## **Description**
Returns whether NI-RFSG simulates I/O operations. This attribute is useful for debugging applications without using hardware. After a session is opened, you cannot change the simulation state. Use the [niRFSG_InitWithOptions](#chmtopic83) function to enable simulation.

**Defined Values:**

|VI\_TRUE|Simulation is enabled.|
| :- | :- |
|VI\_FALSE|Simulation is disabled.|
**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Iq_impairment

# **NIRFSG\_ATTR\_IQ\_IMPAIRMENT\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150069|ViBoolean|R/W|None|None|
## **Description**
Enables or disables I/Q impairment. The [NIRFSG_ATTR_IQ_I_OFFSET](#chmtopic253), [NIRFSG_ATTR_IQ_Q_OFFSET](#chmtopic256), [NIRFSG_ATTR_IQ_GAIN_IMBALANCE](#chmtopic252), and [NIRFSG_ATTR_IQ_SKEW](#chmtopic254) attributes are ignored when the NIRFSG\_ATTR\_IQ\_IMPAIRMENT\_ENABLED attribute is disabled.

**Defined Values:**

|VI\_TRUE|I/Q impairment is enabled.|
| :- | :- |
|VI\_FALSE|I/Q impairment is disabled.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_IQ\_GAIN\_IMBALANCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150072|ViReal64|R/W|None|None|
## **Description**
Specifies the gain imbalance of the I/Q modulator (I versus Q).

Gain imbalance is calculated with the following equation:

![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.002.png)

**Units**: dB

**Valid Values:** -6 dB to 6 dB

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Impairment Calibration

Spurious Performance
# **NIRFSG\_ATTR\_IQ\_I\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150070|ViReal64|R/W|None|None|
## **Description**
When using a National Instruments AWG module or vector signal transceiver (VST), this attribute specifies the I-signal DC offset. Units are either percent (%) or volts (V), depending on the [NIRFSG_ATTR_IQ_OFFSET_UNITS](#chmtopic255) attribute setting.

PXIe-5673/5673E: Actual AWG signal offset is equal to the I/Q modulator offset correction plus the value specified by this attribute. When using an external AWG (non–National Instruments AWG), this attribute is read-only and indicates the I/Q modulator I-offset. Units are volts, as specified by the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute.

**Valid Values:** -100 to 100% or -0.2 V to 0.2 V

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Impairment Calibration
# **NIRFSG\_ATTR\_IQ\_SKEW**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150073|ViReal64|R/W|None|None|
## **Description**
Specifies the adjustment of the phase angle between the I and Q vectors. If the skew is zero, the phase angle is 90 degrees. 

This attribute is ignored when the [NIRFSG_ATTR_IQ_IMPAIRMENT_ENABLED](#chmtopic251) attribute is disabled.

**Units**: degrees (°)

**Valid Values:** -30° to 30° 

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Impairment Calibration
# **NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150081|ViInt32|R/W|None|None|
## **Description**
Specifies the units of the [NIRFSG_ATTR_IQ_I_OFFSET](#chmtopic253) attribute and [NIRFSG_ATTR_IQ_Q_OFFSET](#chmtopic256) attribute. Offset units are either percent or volts.

The AWG or VST offset is the specified percentage of the AWG or VST peak power level when the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute is set to NIRFSG\_VAL\_PERCENT. Given perfect carrier leakage suppression, the following equation is satisfied

![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.003.png)

or equivalently

![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.003.png)

If the NIRFSG\_ATTR\_IQ\_I\_OFFSET attribute is set to 100%, NIRFSG\_ATTR\_IQ\_Q\_OFFSET attribute is set to 0%, and [NIRFSG_ATTR_POWER_LEVEL](#chmtopic324) attribute set to 0 dBm, the desired RF signal is at 0 dBm and the carrier leakage is also at 0 dBm.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For any devices except PXIe-5820, if the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute is set to NIRFSG\_VAL\_VOLTS, a 0.1 I offset results in a 0.1 V offset in the output. For PXIe-5820 devices, 0.1 I offset results in a 10% offset in the output.|
| :- | :- |
The AWG or VST peak power level changes when settings change in other attributes such as the NIRFSG\_ATTR\_POWER\_LEVEL, [NIRFSG_ATTR_FREQUENCY](#chmtopic308), [NIRFSG_ATTR_IQ_SKEW](#chmtopic254), [NIRFSG_ATTR_IQ_GAIN_IMBALANCE](#chmtopic252), [NIRFSG_ATTR_ATTENUATOR_HOLD_ENABLED](#chmtopic302), and [NIRFSG_ATTR_ARB_PRE_FILTER_GAIN](#chmtopic136) attributes. When the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute is set to NIRFSG\_VAL\_PERCENT, the actual AWG or VST offset changes as the AWG or VST peak power level changes to satisfy the preceding equations. These changes are useful if you are intentionally adding carrier leakage to test the tolerance of a receiver. When the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute is set to NIRFSG\_VAL\_PERCENT, the carrier leakage, in dBc, remains at a consistent level.

If you are trying to eliminate residual carrier leakage due to calibration inaccuracies or drift, set the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute to NIRFSG\_VAL\_VOLTS. Offset correction voltage is applied to the I/Q modulator or VST, regardless of changes to the AWG or VST peak power level.

|NIRFSG\_VAL\_PERCENT|Specifies the NIRFSG\_ATTR\_IQ\_I\_OFFSET and NIRFSG\_ATTR\_IQ\_Q\_OFFSET attribute units as percent.|
| :- | :- |
|NIRFSG\_VAL\_VOLTS|Specifies the NIRFSG\_ATTR\_IQ\_I\_OFFSET and NIRFSG\_ATTR\_IQ\_Q\_OFFSET attribute units as volts.|
**Default Value**: NIRFSG\_VAL\_PERCENT

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_IQ\_Q\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150071|ViReal64|R/W|None|None|
## **Description**
When using a National Instruments AWG module or VST device, this attribute specifies the Q-signal DC offset. Units are either percent (%) or volts (V), depending on the [NIRFSG_ATTR_IQ_OFFSET_UNITS](#chmtopic255) attribute setting.

PXIe-5673/5673E: Actual AWG signal offset is equal to the I/Q modulator offset correction plus the value specified by this attribute. When using an external AWG (non–National Instruments AWG), the NIRFSG\_ATTR\_IQ\_Q\_OFFSET attribute is read-only and indicates the I/Q modulator Q-offset. Units are volts, as indicated by the NIRFSG\_ATTR\_IQ\_OFFSET\_UNITS attribute.

**Valid Values**: -100% to 100% or -0.2 V to 0.2 V

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Impairment Calibration
# Load_configurations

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
# Modulation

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
# Obsolete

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
# Peer To Peer

# **NIRFSG\_ATTR\_P2P\_DATA\_TRANSFER\_PERMISSION\_INITIAL\_CREDITS**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|1150135|ViInt64|R/W|Yes|None|
## **Description**
Specifies the initial amount of data that the writer peer can transfer over the bus into the configured endpoint when the peer-to-peer data stream is enabled. If this attribute is not set and the endpoint is empty, credits equal to the full endpoint size are issued to the writer peer. If data is written to the endpoint using the [niRFSG_WriteP2PEndpointI16](#chmtopic55) function prior to enabling the stream, credits equal to the remaining space available in the endpoint are issued to the writer peer. This attribute is coerced up by NI-RFSG to 8-byte boundaries. This attribute is endpoint-based.

**Units**: samples per channel

**Default Value:** 1,024

**Supported Devices:** PXIe-5673E 

**Related Topics**

Configuring a Peer-to-Peer Endpoint

Configuring Flow Control
# **NIRFSG\_ATTR\_P2P\_DATA\_TRANSFER\_PERMISSION\_INTERVAL**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|1150134|ViInt64|R/W|Yes|None|
## **Description**
Specifies the interval at which the RF signal generator issues credits to allow the writer peer to transfer data over the bus into the configured endpoint. This attribute is coerced up by NI-RFSG to the nearest 128-byte boundary. This attribute is endpoint-based. 

**Units**: samples per channel

**Supported Devices:** PXIe-5673E

**Related Topics**

Configuring a Peer-to-Peer Endpoint

Configuring Flow Control
# **NIRFSG\_ATTR\_P2P\_ENABLED**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150123|ViBoolean|R/W|Endpoint|None|None|
## **Description**
Specifies whether the RF signal generator reads data from the peer-to-peer endpoint. This attribute is endpoint-based.

**Defined Values:**

|VI\_TRUE|Peer-to-peer data streaming is enabled.|
| :- | :- |
|VI\_FALSE|Peer-to-peer data streaming is disabled.|
**Default Value**: VI\_FALSE

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint
# **NIRFSG\_ATTR\_P2P\_ENDPOINT\_COUNT**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|1150127|ViInt32|RO|None|None|
## **Description**
Returns the number of peer-to-peer FIFO endpoints supported by the device.

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint
# **NIRFSG\_ATTR\_P2P\_ENDPOINT\_SIZE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150124|ViInt32|RO|Endpoint|None|None|
## **Description**
Returns the size, in samples, of the device endpoint. This attribute is endpoint-based. 

**Units**: samples (s)

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint
# **NIRFSG\_ATTR\_P2P\_GENERATION\_FIFO\_SAMPLE\_QUANTUM**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150219|ViInt64|RO|Endpoint|None|None|
## **Description**
Returns how many samples NI-RFSG pulls from the peer-to-peer FIFO per read. You can use this attribute to determine how many samples to send across the peer-to-peer bus to ensure that no samples are ignored. If you send a number of samples that is not a multiple of this value, the remaining samples are not read from the FIFO during generation. This attribute is endpoint-based.

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_P2P\_IS\_FINITE\_GENERATION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150217|ViBoolean|R/W|Endpoint|None|None|
## **Description**
Specifies whether peer-to-peer should continuously generate data from the peer-to-peer stream or from only a finite number of samples, according to the [NIRFSG_ATTR_P2P_NUMBER_OF_SAMPLES_TO_GENERATE](#chmtopic290) attribute. To use this attribute, peer-to-peer must be enabled. This attribute is endpoint-based.

**Defined Values:**

|VI\_TRUE|Data is generated from only a finite number of samples.|
| :- | :- |
|VI\_FALSE|Data is continuously generated from the peer-to-peer stream.|
**Default Value**: VI\_FALSE

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_P2P\_MOST\_SPACE\_AVAILABLE\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150126|ViInt32|RO|Endpoint|None|None|
## **Description**
Returns the largest number of samples per channel available in the endpoint since this attribute was last read. You can use this attribute to determine how much endpoint space to use as a buffer against bus traffic latencies by reading the attribute and keeping track of the largest value returned. This attribute is endpoint-based.

If you want to minimize the latency for data to move through the endpoint and be generated by the RF signal generator, use the [NIRFSG_ATTR_P2P_DATA_TRANSFER_PERMISSION_INITIAL_CREDITS](#chmtopic282) attribute to grant fewer initial credits than the default of the entire endpoint size. 

**Units**: samples per channel

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint
# **NIRFSG\_ATTR\_P2P\_NUMBER\_OF\_SAMPLES\_TO\_GENERATE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150218|ViInt64|R/W|Endpoint|None|None|
## **Description**
Specifies how many samples are generated from the peer-to-peer subsystem when it is enabled. To use this attribute, peer-to-peer must be enabled and set to finite generation. This attribute is endpoint-based.

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint
# **NIRFSG\_ATTR\_P2P\_SPACE\_AVAILABLE\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150125|ViInt32|RO|Endpoint|None|None|
## **Description**
Returns the current space available in the endpoint. You can use this attribute when priming the endpoint with initial data using the niRFSG_WriteP2PEndpointI16 function to determine how many samples you can write. You also can use this attribute to characterize the performance and measure the latency of the peer-to-peer stream as data moves across the bus. This attribute is endpoint-based.

**Units**: samples per channel

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint

Starting Peer-to-Peer Generation
# RF

# Rf_advanced

# **NIRFSG\_ATTR\_AMP\_PATH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150185|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the amplification path to use. The low harmonic path provides greater second and third harmonic spurious response, and the high power path provides higher output power. 

NI-RFSG automatically sets the value of this attribute based on power and frequency settings. Setting this attribute overrides the value chosen by NI-RFSG.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Resetting this attribute reverts back to the default unset behavior.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_HIGH\_POWER|Sets the amplification path to use the high power path. |
| :- | :- |
|NIRFSG\_VAL\_LOW\_HARMONIC|Sets the amplification path to use the low harmonic path. |
**Default Value:** NIRFSG\_VAL\_LOW\_HARMONIC

**Supported Devices:** PXIe-5654 with PXIe-5696

**Related Topics**

Low Harmonic Path Versus High Power Path
# **NIRFSG\_ATTR\_CORRECTION\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150104|ViReal64|R/W|None|None|
## **Description**
Specifies the temperature, in degrees Celsius, to use for adjusting the device settings to correct for temperature changes. If you set this attribute, NI-RFSG uses the value you specify and therefore no longer uses the actual device temperature as the correction temperature. If you do not set this attribute, NI-RFSG checks the current device temperature in the Committed state and automatically sets the value of this attribute.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Resetting this attribute reverts back to the default unset behavior.|
| :- | :- |


|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Use this attribute only when your application requires the same settings to be used every time, regardless of the temperature variation. In these cases, it is best to ensure that the temperature does not vary too much.|
| :- | :- |
PXIe-5820/5830/5831/5832/5840/5841: This attribute is read only.

**Units**: Degrees Celsius

**Supported Devices**: PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_PULSE\_MODULATION\_MODE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150190|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the pulse modulation mode to use. 

**Defined Values:**

|NIRFSG\_VAL\_OPTIMAL\_MATCH|Provides for a more optimal power output match for the device during the off cycle of the pulse mode operation. |
| :- | :- |
|NIRFSG\_VAL\_HIGH\_ISOLATION|Allows for the best on/off power ratio of the pulsed signal. |
**Default Value:** NIRFSG\_VAL\_HIGH\_ISOLATION

**Supported Devices:** PXIe-5654/5654 with PXIe-5696
# **NIRFSG\_ATTR\_REF\_PLL\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150133|ViInt32|R/W|None|None|
## **Description**
Configures the loop bandwidth of the reference PLL.

**Defined Values:**

|NIRFSG\_VAL\_NARROW|Uses the narrowest loop bandwidth setting for the PLL. Setting this attribute to NIRFSG\_VAL\_NARROW allows the PXIe-5653 to lock to a reference with worse phase noise than the PXIe-5653 and utilize the better phase noise of the PXIe-5653.|
| :- | :- |
|NIRFSG\_VAL\_MEDIUM|Uses the medium loop bandwidth setting for the PLL.|
|NIRFSG\_VAL\_WIDE|Uses the widest loop bandwidth setting for the PLL. Setting this attribute to NIRFSG\_VAL\_WIDE on the PXIe-5653 allows the reference PLL to lock to a better reference with better phase noise than the PXIe-5653 and utilize the better phase noise of the reference.|
**Default Value:** NIRFSG\_VAL\_NARROW

**Supported Devices:** PXIe-5653

**Related Topics**

Phase-Locked Loop Bandwidth
# **NIRFSG\_ATTR\_THERMAL\_CORRECTION\_HEADROOM\_RANGE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the expected thermal operating range of the instrument from the self-calibration temperature, in degrees Celsius, returned from the [NIRFSG_ATTR_DEVICE_TEMPERATURE](#chmtopic180) attribute.

For example, if this property is set to 5.0, and the device is self-calibrated at 35 °C, then you can expect to run the device from 30 °C to 40 °C with corrected accuracy and no overflows. Setting this property with a smaller value can result in improved dynamic range, but you must ensure thermal stability while the instrument is running. Operating the instrument outside of the specified range may cause degraded performance or DSP overflows.

**Units:** degrees Celsius (°C)

**Default Value**:

**PXIe-5830/5831/5832**: 5

**PXIe-5840/5841**: 10

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_THERMAL\_CORRECTION\_TEMPERATURE\_RESOLUTION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the temperature change, in degrees Celsius, that is required before NI-RFSG recalculates the thermal correction settings when entering the Generation state.

**Units:** degrees Celsius (°C)

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841

**Default Values:**

PXIe-5830/5831/5832: 0.2

PXIe-5840/5841: 1.0
# **NIRFSG\_ATTR\_YIG\_MAIN\_COIL\_DRIVE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150118|ViBoolean|R/W|None|None|
## **Description**
Adjusts the dynamics of the current driving the YIG main coil.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Setting this attribute to NIRFSG\_VAL\_FAST on the PXIe-5653 allows the frequency to settle significantly faster for some frequency transitions at the expense of increased phase noise.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_SLOW|Adjusts the YIG main coil for an underdamped response.|
| :- | :- |
|NIRFSG\_VAL\_FAST|Adjusts the YIG main coil for an overdamped response.|
**Default Value:** NIRFSG\_VAL\_SLOW

**Supported Devices:** PXIe-5653
# **NIRFSG\_ATTR\_ALC\_CONTROL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150179|ViInt32|R/W|None|None|
## **Description**
Enables or disables the automatic leveling control (ALC). 

PXIe-5654 with PXIe-5696: If this attribute is enabled, the ALC is closed (closed-loop mode) and allows for better amplitude accuracy and wider amplitude dynamic range. If this attribute is disabled, the ALC is open (open-loop mode), which is ideal when using modulation. Disabling the NIRFSG\_ATTR\_ALC\_CONTROL attribute also allows for NI-RFSG to perform an automatic power search.

PXIe-5654: NIRFSG\_VAL\_DISABLE is the only supported value for this device. The PXIe-5654 does not support the ALC when used as a stand-alone device. 

**Defined Values:**

|NIRFSG\_VAL\_DISABLE|Disables ALC.|
| :- | :- |
|NIRFSG\_VAL\_ENABLE|Enables the ALC.|
**Default Value:**

PXIe-5654: NIRFSG\_VAL\_DISABLE

PXIe-5654 with PXIe-5696: NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXIe-5654/5654 with PXIe-5696

**Related Topics**

Power Level Adjustment

ALC Closed Loop Versus Open Loop

Power Search
# **NIRFSG\_ATTR\_ALLOW\_OUT\_OF\_SPECIFICATION\_USER\_SETTINGS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150014|ViInt32|R/W|None|None|
## **Description**
Enables or disables warnings or errors when you set the frequency, power, and bandwidth values beyond the limits of the NI-RFSG device specifications. When you enable the NIRFSG\_ATTR\_ALLOW\_OUT\_OF\_SPECIFICATION\_USER\_SETTINGS attribute, the driver does not report out-of-specification warnings or errors.

To set this attribute, the NI-RFSG device must be in the Configuration state.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Accuracy cannot be guaranteed outside of device specifications, and results may vary by module.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_DISABLED|Disables out-of-specification user settings.|
| :- | :- |
|NIRFSG\_VAL\_ENABLE|Enables out-of-specification user settings.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:** PXI/PXIe-5650/5651/5652, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_AMPLITUDE\_SETTLING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150137|ViReal64|R/W|None|None|
## **Description**
Configures the amplitude settling accuracy in decibels. NI-RFSG waits until the RF power settles within the specified accuracy level after calling the [niRFSG_Initiate](#chmtopic79) function or [niRFSG_WaitUntilSettled](#chmtopic85) function or prior to advancing to next step if using RF list mode.

Any specified amplitude settling value that is above the acceptable minimum value is coerced down to the closest valid value.

PXI/PXIe-5650/5651/5652: This attribute is for NI internal use only.

**Units**: dB

**Default Value:**

PXIe-5654: 4

PXIe-5654 with PXIe-5696 (ALC disabled): 4

PXIe-5654 with PXIe-5696 (ALC enabled): 0.2

PXIe-5820/5830/5831/5832/5840/5841: 0.5

**Valid Values:**

PXIe-5654: 1.5, 2, 4

PXIe-5654 with PXIe-5696 (ALC disabled): 1.5, 2, 4

PXIe-5654 with PXIe-5696 (ALC enabled): 0.2, 0.5

PXIe-5820/5830/5831/5832/5840/5841: 0.01 to 1

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Amplitude Settling Times
# **NIRFSG\_ATTR\_ATTENUATOR\_HOLD\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150009|ViBoolean|R/W|None|None|
## **Description**
Specifies whether attenuator hold is enabled. While this attribute is set to VI\_TRUE, changing the power level causes NI-RFSG to scale the digital data sent to the AWG instead of adjusting the attenuators. Changing power levels in this manner allows the device to increase or decrease the power level in more accurate increments, but it may affect signal-to-noise ratios (noise density). 

Setting the NIRFSG\_ATTR\_ATTENUATOR\_HOLD\_ENABLED attribute to VI\_TRUE limits the power levels that can be attained. With attenuator hold enabled, the power level must satisfy the following conditions:

- Power level less than or equal to [maximum power level](#chmtopic303)
- Power level greater than or equal to (maximum power level -70 dB)
- Power level greater than or equal to -145 dBm

To set this attribute, the NI-RFSG device must be in the Configuration state.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The frequency cannot be changed on the PXI-5670/5671 or PXIe-5672 while this attribute is set to VI\_TRUE.|
| :- | :- |
**Defined Values:**

|VI\_TRUE|Enables attenuator hold.|
| :- | :- |
|VI\_FALSE|Disables attenuator hold.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E

**Related Topics**

Attenuator Hold

Settling Times
# **NIRFSG\_ATTR\_ATTENUATOR\_HOLD\_MAX\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150010|ViReal64|R/W|None|None|
## **Description**
Specifies the maximum power level of the RF output signal when the [NIRFSG_ATTR_ATTENUATOR_HOLD_ENABLED](#chmtopic302) attribute is set to VI\_TRUE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Units**: dBm

**Defined Values**:
Refer to the specifications document for your device for allowable maximum power levels.

**Default Value:**

PXI-5670/5671, PXIe-5672: 17

PXIe-5673/5673E: 10

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E

**Related Topics**

Attenuator Hold

Settling Times
# **NIRFSG\_ATTR\_ATTENUATOR\_SETTING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150173|ViReal64|RW|None|None|
## **Description**
Specifies the level of attenuation in the attenuator path. Setting this attribute overrides the value chosen by NI-RFSG. Not all power levels are achievable if you set this attribute. 

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Resetting this attribute reverts back to the default unset behavior.|
| :- | :- |
**Units**: dB

**Valid Values**: 0 dB to 110 dB in steps of 10

**Supported Devices:** PXIe-5654 with PXIe-5696 
# **NIRFSG\_ATTR\_AUTO\_POWER\_SEARCH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150196|ViInt32|R/W|None|None|
## **Description**
Enables or disables automatic power search. When this attribute is enabled, a power search performs after the device is initiated, after output power is enabled, or when the frequency or power level changes while the device is generating. When this attribute is disabled, NI-RFSG does not perform a power search unless you call the [niRFSG_PerformPowerSearch](#chmtopic93) function.

This attribute is ignored when the [NIRFSG_ATTR_ALC_CONTROL](#chmtopic299) attribute is enabled.

PXIe-5654: NIRFSG\_VAL\_DISABLE is the only supported value for this device.

**Defined Values:**

|NIRFSG\_VAL\_DISABLE|Disables automatic power search.|
| :- | :- |
|NIRFSG\_VAL\_ENABLE|Enables automatic power search.|
**Default Value:**

PXIe-5654: NIRFSG\_VAL\_DISABLE

PXIe-5654 with PXIe-5696: NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXIe-5654/5654 with PXIe-5696

**Related Topics**

Power Search
# **NIRFSG\_ATTR\_AUTOMATIC\_THERMAL\_CORRECTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150008|ViInt32|R/W|None|None|
## **Description**
Enables or disables automatic thermal correction. When this attribute is enabled, changes to settings cause NI-RFSG to check whether the device temperature has changed and adjusts the settings as needed. When this attribute is disabled, you must explicitly call the [niRFSG_PerformThermalCorrection](#chmtopic97) function to adjust the device for temperature changes. 

**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Automatic thermal correction is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLED|Automatic thermal correction is disabled.|
**Default Value:** NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXI-5610, PXIe-5611, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Temperature Monitoring

Settling Times
# **NIRFSG\_ATTR\_EXTERNAL\_GAIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150085|ViReal64|R/W|None|None|
## **Description**
Specifies the external amplification or attenuation, if any, between the RF signal generator and the device under test.

Positive values for this attribute represent amplification, and negative values for this attribute represent attenuation.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Setting this attribute adjusts the actual device output power to compensate for any amplification or attenuation between the RF signal generator and the device under test.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |
**Valid Values:** -INF dB to +INF dB

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250001|ViReal64|R/W|None|[niRFSG_ConfigureRF](#chmtopic4)|
## **Description**
Specifies the frequency of the generated RF signal. For arbitrary waveform generation, this attribute specifies the center frequency of the signal.

The PXI-5670/5671, PXIe-5672, and PXIe-5820 must be in the Configuration state to use this attribute. However, the PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673/5673E, and PXIe-5830/5831/5832/5840/5841 can be in the Configuration or the Generation state to use this attribute.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |
**Units**: hertz (Hz)

**Defined Values**:
Refer to the specifications document for your device allowable frequency settings.

**Default Value:**

PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E: 100 MHz

PXIe-5653: 4 GHz

PXIe-5820: 0 Hz

PXIe-5830/5831/5832: 6.5 GHz

PXIe-5840/5841: 1 GHz

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

NI-RFSG Instrument Driver Programming Flow
# **NIRFSG\_ATTR\_FREQUENCY\_SETTLING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150083|ViInt32|R/W|None|None|
## **Description**
Specifies the frequency settling time. Interpretation of this value depends on the [NIRFSG_ATTR_FREQUENCY_SETTLING_UNITS](#chmtopic310) attribute.

**Valid Values:**

The valid values for this attribute depend on the NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS attribute.

|**Device**|**NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS Attribute Value**|||
| :-: | :-: | :- | :- |
||**NIRFSG\_VAL\_TIME\_AFTER\_LOCK**|**NIRFSG\_VAL\_TIME\_AFTER\_IO**|**NIRFSG\_VAL\_PPM2**|
|PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5673/5673E|2 microseconds1 to 80 milliseconds, resolution of approximately 2 microseconds|0 microseconds to 80 milliseconds,<br>resolution of 1 microsecond|1.0, 0.1, 0.01|
|PXIe-5653|||1.0, 0.1, 0.01, 0.001|
|PXIe-5654/5654 with PXIe-5696|Not supported|0 microseconds to 65,535 microseconds, resolution of<br>1 microsecond|1.0, 0.1, 0.01|
|PXIe-5830/5831/5832/5840/5841|1 microsecond1 to 10 seconds,<br>resolution of 1 microsecond|0 microseconds to 10 seconds, resolution of 1 microsecond|1.0 to 0.01|
|PXIe-5831/5832 with PXIe-5653 (using PXIe-3622 LO)3||||
|PXIe-5831/5832 with PXIe-5653 (using PXIe-5653 LO)3|2 microseconds1 to 80 milliseconds, resolution of approximately 2 microseconds|0 microseconds to 80 milliseconds, resolution of 1 microsecond||
|1To ensure that the PLL lock stabilizes when the NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS attribute is set to NIRFSG\_VAL\_TIME\_AFTER\_LOCK, NI recommends a time of 128 microseconds, minimum, if the [NIRFSG_ATTR_LOOP_BANDWIDTH](#chmtopic318) attribute is set to NIRFSG\_VAL\_NARROW, and 16 microseconds, minimum, if the NIRFSG\_ATTR\_LOOP\_BANDWIDTH attribute is set to NIRFSG\_VAL\_WIDE.<br>2Any specified PPM value that is above the acceptable minimum value is coerced down to the closest valid value.<br>3The valid values for this configuration depend on the module used as the LO source. Refer to the [NIRFSG_ATTR_LO_SOURCE](#chmtopic203) attribute for more information. ||||
**Default Value**: 1.0

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673/5673E, PXIe-5830/5831/5832/5840/5841

**Related Topics**

Settling Times

Events
# **NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150082|ViInt32|R/W|None|None|
## **Description**
Specifies the interpretation of the value passed to the [NIRFSG_ATTR_FREQUENCY_SETTLING](#chmtopic309) attribute.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** If you set this attribute to NIRFSG\_VAL\_TIME\_AFTER\_IO, the definition of settled for the Configuration Settled event changes.|
| :- | :- |
PXIe-5650/5651/5652/5653, PXIe-5673E: When the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](#chmtopic170) attribute is set to a valid list name, the NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS attribute supports only NIRFSG\_VAL\_TIME\_AFTER\_IO as a valid value.

PXIe-5654/5654 with PXIe-5696: The NIRFSG\_ATTR\_FREQUENCY\_SETTLING\_UNITS attribute supports only NIRFSG\_VAL\_TIME\_AFTER\_IO and NIRFSG\_VAL\_PPM as valid values.

|NIRFSG\_VAL\_TIME\_AFTER\_LOCK|Specifies the time to wait after the frequency PLL locks.|
| :- | :- |
|NIRFSG\_VAL\_TIME\_AFTER\_IO|Specifies the time to wait after all writes occur to change the frequency.|
|NIRFSG\_VAL\_PPM|Specifies the minimum frequency accuracy when settling completes. Units are in parts per million (PPM or 1E-6). |
**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673/5673E, PXIe-5830/5831/5832/5840/5841

**Default Value**: NIRFSG\_VAL\_PPM

**Related Topics**

Events
# **NIRFSG\_ATTR\_FREQUENCY\_TOLERANCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150006|ViReal64|R/W|None|None|
## **Description**
Specifies the allowable frequency error introduced during the software upconversion process. NI-RFSG may introduce a frequency error up to the specified amount to optimize computational speed and onboard memory usage while upconverting phase-continuous signals. 

If the [NIRFSG_ATTR_PHASE_CONTINUITY_ENABLED](#chmtopic135) attribute is set to NIRFSG\_VAL\_DISABLE, the NIRFSG\_ATTR\_FREQUENCY\_TOLERANCE attribute is ignored, and the driver does not introduce a frequency error. On devices that do not use software upconversion, this attribute is ignored. The PXI-5670 always uses software upconversion, and the PXI-5671 uses software upconversion for I/Q rates greater than 8.33 MS/s. 

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Units**: hertz (Hz)

**Default Value:** 50

**Supported Devices:** PXI-5670/5671

**Related Topics**

Phase Continuity
# **NIRFSG\_ATTR\_LO\_FREQUENCY**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150199|ViReal64|R/W|None|None|
## **Description**
Specifies the frequency of the LO source. 

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** This attribute is read/write if you are using an external LO. Otherwise, this attribute is read-only.|
| :- | :- |
To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Configuration

PXIe-5831/5832 Frequency and Bandwidth Configuration
# **NIRFSG\_ATTR\_LO\_IN\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150067|ViReal64|RO|None|None|
## **Description**
Specifies the power level of the signal at the LO IN front panel connector.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is read/write if you are using an external LO. Otherwise, this attribute is read-only.|
| :- | :- |


|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5644/5645/5646, this attribute is always read-only.|
| :- | :- |
To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Units**: dBm

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5830/5831/5832/5840/5841

**Related Topics**

LO OUT
# **NIRFSG\_ATTR\_LO\_OUT\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150013|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the local oscillator signal is present at the LO OUT front panel connector. The local oscillator signal remains at the LO OUT front panel connector until this attribute is set to VI\_FALSE, even if the [NIRFSG_ATTR_OUTPUT_ENABLED](#chmtopic319) attribute is set to VI\_FALSE, the [niRFSG_Abort](#chmtopic81) function is called, or the NI-RFSG session is closed. 

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViBoolean function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Defined Values:**

|VI\_TRUE|The local oscillator signal is present at the LO OUT front panel connector.|
| :- | :- |
|VI\_FALSE|The local oscillator signal is not present at the LO OUT front panel connector.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5830/5831/5832/5840/5841 

**Related Topics**

LO OUT
# **NIRFSG\_ATTR\_LO\_OUT\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150066|ViReal64|R/W|None|None|
## **Description**
Specifies the power level of the signal at the LO OUT front panel connector.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5644/5645/5646 and PXIe-5673/5673E, this attribute is always read-only.|
| :- | :- |
To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViReal64 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Units**: dBm

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5830/5831/5832/5840/5841 

**Related Topics**

LO OUT
# **NIRFSG\_ATTR\_RF\_IN\_LO\_EXPORT\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to enable the RF IN LO OUT terminal on the PXIe-5840/5841.

Set this attribute to NIRFSG\_VAL\_ENABLE to export the LO signal from the RF IN LO OUT terminal.

When this attribute is enabled, if the [NIRFSG_ATTR_LO_SOURCE](#chmtopic203) attribute is set to NIRFSG\_VAL\_LO\_IN\_STR and you do not set the [NIRFSG_ATTR_LO_FREQUENCY](#chmtopic312) or [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) attributes, NI-RFSG rounds the LO frequency to approximately an LO step size as if the source was NIRFSG\_VAL\_ONBOARD\_STR. This ensures that when you configure NI-RFSA and NI-RFSG with compatible settings that result in the same LO frequency, the rounding also is compatible.

**Defined Values:**


|NIRFSG\_VAL\_DISABLE|The RF In local oscillator signal is not present at the front panel LO OUT connector.|
| :- | :- |
|NIRFSG\_VAL\_ENABLE|The RF In local oscillator signal is present at the front panel LO OUT connector.|
|NIRFSG\_VAL\_UNSPECIFIED|The RF IN local oscillator signal may or may not be present at the front panel LO OUT connector, because NI-RFSA may be controlling it.|
**Default Value:** NIRFSA\_VAL\_UNSPECIFIED

**Supported Devices**: PXIe-5840/5841
# **NIRFSG\_ATTR\_LO\_OUT\_EXPORT\_CONFIGURE\_FROM\_RFSA**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to allow NI-RFSA to control the NI-RFSG LO out export.

Set this attribute to NIRFSG\_VAL\_ENABLE to allow NI-RFSA to control the LO out export. Use the NIRFSA\_ATTR\_RF\_OUT\_LO\_EXPORT\_ENABLED attribute to control the LO out export from NI-RFSA.

**Defined Values:**


|NIRFSG\_VAL\_DISABLE|Do not allow NI-RFSA to control the NI-RFSG local oscillator export.|
| :- | :- |
|NIRFSG\_VAL\_ENABLE|Allow NI-RFSA to control the NI-RFSG local oscillator export.|
**Default Value:** NIRFSG\_VAL\_DISABLE

**Supported Devices**: PXIe-5840/5841
# **NIRFSG\_ATTR\_LOOP\_BANDWIDTH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150027|ViInt32|R/W|N/A|None|None|
## **Description**
Configures the loop bandwidth of the tuning PLLs. This attribute is ignored on the PXI-5610, PXI-5670/5671, and PXIe-5672 for signal bandwidths greater than or equal to 10 MHz. This attribute is ignored on the PXI/PXIe-5650/5651/5652 for RF frequencies less than 50 MHz. 

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Setting this attribute to NIRFSG\_VAL\_WIDE on the PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, or the PXIe-<br>5673/5673E allows the frequency to settle significantly faster at the expense of increased phase noise. Setting this attribute to NIRFSG\_VAL\_MEDIUM is not a valid option on the PXI/PXIe-5650/5651/5652 or PXIe-5673/5673E. NIRFSG\_VAL\_MEDIUM is the only supported value for the PXIe-5840/5841.|
| :- | :- |
To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSG_SetAttributeViInt32 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Defined Values:**

|NIRFSG\_VAL\_NARROW|Uses the narrowest loop bandwidth setting for the PLL. |
| :- | :- |
|NIRFSG\_VAL\_MEDIUM|Uses the medium loop bandwidth setting for the PLL. |
|NIRFSG\_VAL\_WIDE|Uses the widest loop bandwidth setting for the PLL. |
**Default Value:**

PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841: NIRFSG\_VAL\_MEDIUM

PXI/PXIe-5650/5651/5652, PXIe-5673/5673E: NIRFSG\_VAL\_NARROW

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5830/5831/5832/5840/5841

**Related Topics**

Phase-Locked Loop Bandwidth

Modulation Implementation

Sinusoidal Tone Versus Modulation Operation
# **NIRFSG\_ATTR\_OUTPUT\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250004|ViBoolean|R/W|None|[niRFSG_ConfigureOutputEnabled](#chmtopic58)|
## **Description**
Specifies whether signal output is enabled. Setting the NIRFSG\_ATTR\_OUTPUT\_ENABLED attribute to VI\_FALSE while in the Generation state stops signal output, although generation continues internally. For the PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653, PXI-5670/5671, and PXIe-5672/5673/5673E, setting the NIRFSG\_ATTR\_OUTPUT\_ENABLED attribute while in the Committed state does not transition the device to the Configuration state, but output changes immediately.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5653, this attribute controls only the LO1 terminal.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |


|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   When the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](#chmtopic170) attribute is set to a valid list name, setting the NIRFSG\_ATTR\_OUTPUT\_ENABLED attribute transitions the device to the Configuration state.|
| :- | :- |
**Defined Values:**

|VI\_TRUE|Enables signal output.|
| :- | :- |
|VI\_FALSE|Disables signal output.|
**Default Value:** VI\_TRUE

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Output Enabled

NI-RFSG Instrument Driver Programming Flow
# **NIRFSG\_ATTR\_PEAK\_ENVELOPE\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150011|ViReal64|RO|None|None|
## **Description**
Returns the maximum instantaneous power of the RF output signal.

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is valid only when the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute is set to NIRFSG\_VAL\_AVERAGE\_POWER.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The [NIRFSG_ATTR_ARB_DIGITAL_GAIN](#chmtopic115) attribute is not included in the calculation of the NIRFSG\_ATTR\_PEAK\_ENVELOPE\_POWER attribute.|
| :- | :- |
**Units**: dBm

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150132|ViReal64|R/W|None|None|
## **Description**
Specifies the adjustment for the [NIRFSG_ATTR_POWER_LEVEL](#chmtopic324) attribute. This attribute is valid only when you set the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute to NIRFSG\_VAL\_PEAK\_POWER. The value of the NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT attribute adds to the NIRFSG\_ATTR\_POWER\_LEVEL attribute. The NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT attribute typically specifies the peak-to-average power ratio (PAPR) of a waveform. If the PAPR is specified, the specified power level becomes the average power level of the waveform, even if the NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attribute is set to NIRFSG\_VAL\_PEAK\_POWER.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5673/5673E only, use this attribute to associate a peak power adjustment with a waveform.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5673/5673E, PXIe-5830/5831/5832/5840/5841 

**Related Topics**

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate a peak power adjustment with a waveform.
# **NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT\_INHERITANCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150141|ViInt32|R/W|None|None|
## **Description**
Determines the inheritance behavior of the NIRFSG\_ATTR\_PEAK\_POWER\_ADJUSTMENT attribute when a script inherits values from specified waveforms.

**Defined Values:**

|NIRFSG\_VAL\_EXACT\_MATCH|Errors out if different values are detected in the script.|
| :- | :- |
|NIRFSG\_VAL\_MINIMUM|Uses the minimum value found in the script.|
**Default Value:** NIRFSG\_VAL\_EXACT\_MATCH

**Supported Devices:** PXIe-5673/5673E

**Related Topics**

Assigning Properties or Attributes to a Waveform
# **NIRFSG\_ATTR\_PHASE\_OFFSET**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150024|ViReal64|R/W|None|None|
## **Description**
Specifies the phase of the RF output signal. Use this attribute to align the phase of the RF output with the phase of the RF output of another device, as long as the two devices are phase-coherent.

**Units**: degrees (°)

**Default Value:** 0

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653, PXIe-5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Phase Synchronization and Phase Coherency
# **NIRFSG\_ATTR\_POWER\_LEVEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250002|ViReal64|R/W|None|[niRFSG_ConfigureRF](#chmtopic4)|
## **Description**
Specifies either the average power level or peak power level of the generated RF signal, depending on the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute setting.

The PXI-5670/5671 and PXIe-5672 must be in the Configuration state to use this attribute. However, the PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673/5673E and PXIe-5830/5831/5832/5840/5841 can be in the Configuration or the Generation state to use this attribute.

Refer to the specifications document for your device for allowable power level settings.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5653, this attribute is read-only.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |
**Units**: dBm

**Default Values:**

PXIe-5644/5645/5646, PXIe-5673/5673E: -100

PXI/PXIe-5650/5651/5652: -90

PXIe-5654: -7

PXIe-5654 with PXIe-5696: -110

PXI-5670/5671, PXIe-5672: -145

PXIe-5830/5831/5832/5840/5841: -174

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150043|ViInt32|R/W|None|[niRFSG_ConfigurePowerLevelType](#chmtopic20)|
## **Description**
Specifies how NI-RFSG interprets the value of the [NIRFSG_ATTR_POWER_LEVEL](#chmtopic324) attribute. The NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attribute also affects how waveforms are scaled.

**Defined Values:**

|NIRFSG\_VAL\_AVERAGE\_POWER|Indicates the desired power averaged in time. The driver maximizes the dynamic range by scaling the I/Q waveform so that its peak magnitude is equal to one. If your write more than one waveform, NI-RFSG scales each waveform without preserving the power level ratio between the waveforms. This value is not valid for the PXIe-5820. |
| :- | :- |
|NIRFSG\_VAL\_PEAK\_POWER|Indicates the maximum power level of the RF signal averaged over one period of the RF carrier frequency (the peak envelope power). This setting requires that the magnitude of the I/Q waveform must always be less than or equal to one. When using peak power, the power level of the RF signal matches the specified power level at moments when the magnitude of the I/Q waveform equals one. If you write more than one waveform, the relative scaling between waveforms is preserved. In peak power mode, waveforms are scaled according to the [NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR](#chmtopic143) attribute. You can use the [NIRFSG_ATTR_PEAK_POWER_ADJUSTMENT](#chmtopic321) attribute in conjunction with the NIRFSG\_ATTR\_POWER\_LEVEL attribute when the NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attribute is set to NIRFSG\_VAL\_PEAK\_POWER. |
PXI-5670/5671: While in Script generation mode, if this attribute is set to NIRFSG\_VAL\_AVERAGE\_POWER, NI-RFSG scales each waveform so that all waveforms have the same average power. The average power level of each waveform matches the value set with the NIRFSG\_ATTR\_POWER\_LEVEL attribute. You can disable this scaling operation by setting the NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attribute to NIRFSG\_VAL\_PEAK\_POWER.

PXIe-5644/5645/5646, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841: While in Script generation mode, this attribute must be set to NIRFSG\_VAL\_PEAK\_POWER.
## **Converting from Average Power to Peak Power**
Typically, this attribute is set to NIRFSG\_VAL\_AVERAGE\_POWER. However, some instrument modes require this attribute to be set to NIRFSG\_VAL\_PEAK\_POWER. Use the following equations to calculate the equivalent peak power given the desired average power for your waveform:

![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.004.png)

![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.005.png)

Where 1 is the highest possible magnitude in the waveform.

**Default Value:**

PXIe-5820: NIRFSG\_VAL\_PEAK\_POWER

All other devices: NIRFSG\_VAL\_AVERAGE\_POWER

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Spurious Performance

Optimizing for Low Power Generation
# **NIRFSG\_ATTR\_PULSE\_MODULATION\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250051|ViBoolean|R/W|None|None|
## **Description**
Enables or disables pulse modulation.

PXIe-5654/5654 with PXIe-5696: If this attribute is enabled and the signal at the PULSE IN front panel connector is high, the device generates a signal. If the signal is low, output generation is disabled.

PXIe-5673/5673E: If this attribute is enabled and the signal at the PLS MOD front panel connector is high, the device generates a signal. If the signal is low, output generation is disabled.

**Defined Values:**

|VI\_TRUE|Enables pulse modulation.|
| :- | :- |
|VI\_FALSE|Disables pulse modulation.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5673/5673E 

**Related Topics**

Pulse Modulation
# Rf_upconverter

# **NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET\_MODE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150248|ViInt32|R/W|None|None|
## **Description**
Specifies whether to allow NI-RFSG to select the upconverter frequency offset. You can either set an offset yourself or let NI-RFSG select one for you.

Placing the upconverter center frequency outside the bandwidth of your waveform can help avoid issues such as LO leakage. 

To set an offset yourself, set this attribute to NIRFSG\_VAL\_AUTOMATIC or NIRFSG\_VAL\_USER\_DEFINED, and set either the [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) or the [NIRFSG_ATTR_UPCONVERTER_FREQUENCY_OFFSET](#chmtopic327) attribute.

To allow NI-RFSG to automatically select the upconverter frequency offset, set this attribute to NIRFSG\_VAL\_AUTOMATIC or NIRFSG\_VAL\_ENABLED and set the [NIRFSG_ATTR_SIGNAL_BANDWIDTH](#chmtopic141) to describe the bandwidth of your waveform. The signal bandwidth must be no greater than half the value of the [NIRFSG_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic142) attribute, minus a device-specific guard band. Do not set the NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY or NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET attributes. If all conditions are met, NI-RFSG places the upconverter center frequency outside the signal bandwidth. Set this attribute to NIRFSG\_VAL\_ENABLED if you want to receive an error any time NI-RFSG is unable to apply automatic offset.

When you set an offset yourself or do not use an offset, the reference frequency for gain is near the upconverter center frequency, and NIRFSG\_UPCONVERTER\_FREQUENCY\_OFFSET\_MODE returns NIRFSG\_VAL\_USER\_DEFINED. When NI-RFSG automatically sets an offset, the reference frequency for gain is near the [RF frequency](#chmtopic308), and NIRFSG\_UPCONVERTER\_FREQUENCY\_OFFSET\_MODE returns NIRFSG\_VAL\_ENABLED.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Below 120 MHz, the PXIe-5841 does not use an LO and NIRFSG\_VAL\_ENABLED is unavailable. Refer to the *PXIe-5841 Automatic Frequency Offset* topic for more information about using an automatic offset with an external LO.|
| :- | :- |
**Defined Values:**


|NIRFSG\_VAL\_ENABLE|NI-RFSG places the upconverter center frequency outside of the signal bandwidth if the NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH attribute has been set and can be avoided. NI-RFSG returns an error if the NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH attribute has not been set, or if the signal bandwidth is too large.|
| :- | :- |
|NIRFSG\_VAL\_AUTO|NI-RFSG places the upconverter center frequency outside of the signal bandwidth if the NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH attribute has been set and can be avoided.|
|NIRFSG\_VAL\_USER\_DEFINED|NI-RFSG uses the offset that you specified with the NIRFSG\_ATTR\_UPCONVERTER\_FREQUENCY\_OFFSET or NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY attributes.|
**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices**: PXIe-5830/5831/5832/5841

**Related Topics**

PXIe-5830 Automatic Frequency Offset

PXIe-5831/5832 Automatic Frequency Offset

PXIe-5841 Automatic Frequency Offset
# **NIRFSG\_ATTR\_UPCONVERTER\_CENTER\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1154098|ViReal64|R/W|None|None|
## **Description**
Indicates the center frequency of the passband containing the upconverted RF signal. Writing a value to this attribute while using the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, or PXIe-5820/5840/5841 device enables in-band retuning. In-band retuning increases the speed of frequency sweeps by reducing the amount of upconverter retunes.

**Units**: hertz (Hz)

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** This attribute is read/write on the PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, and is read-only on the PXI-5670/5671.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** Resetting this attribute disables in-band retuning, however, for the PXIe-5820, in-band retuning is always enabled.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** For the PXIe-5820, the only valid value for this attribute is 0.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note** Setting this attribute while the PXIe-5644/5645/5646, PXIe-5673/5673E, or PXIe-5820/5830/5831/5832/5840/5841 device is generating has no effect until a dynamic attribute is set.|
| :- | :- |
**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_UPCONVERTER\_GAIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1154097|ViReal64|R/W|None|None|
## **Description**
Specifies the gain the upconverter applies to the signal.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This attribute is read/write on the PXI-5610 and PXIe-5611 and is read-only on the PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841.|
| :- | :- |
**Units**: dB

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Self_calibration

# **NIRFSG\_ATTR\_SELF\_CALIBRATION\_TEMPERATURE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150136|ViReal64|R|None|None|
## **Description**
Indicates, in degrees Celsius, the temperature of the device at the time of the last self calibration. 

**Supported Devices:** PXIe-5644/5645/5646
# Triggers

# Configuration_list_step

# Digital_edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150103|ViInt32|R/W|None|None|
## **Description**
Specifies the active edge for the Configuration List Step trigger. This attribute is valid only when the [NIRFSG_ATTR_CONFIGURATION_LIST_STEP_TRIGGER_TYPE](#chmtopic335) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set this attribute, the NI-RFSG device must be in the Configuration state.

|NIRFSG\_VAL\_RISING\_EDGE|Specifies the rising edge as the active edge. The rising edge occurs when the signal transitions from low level to high level. |
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150099|ViString|R/W|None|None|
## **Description**
Specifies the source terminal for the Configuration List Step Trigger. This attribute is valid only when the NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TYPE attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE.

**Defined Values**: 

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5840/5841.|
|NIRFSG\_VAL\_MARKER0\_EVENT\_STR |The trigger is received from the Marker Event 0.|
|NIRFSG\_VAL\_MARKER1\_EVENT\_STR|The trigger is received from the Marker Event 1.|
|NIRFSG\_VAL\_MARKER2\_EVENT\_STR|The trigger is received from the Marker Event 2.|
|NIRFSG\_VAL\_MARKER3\_EVENT\_STR|The trigger is received from the Marker Event 3.|
|NIRFSG\_VAL\_TIMER\_EVENT\_STR |The trigger is received from the Timer Event.|
|NIRFSG\_VAL\_TRIG\_IN\_STR |The trigger is received on the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

PFI Lines

PXI Trigger Lines

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_OUTPUT\_TERMINAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150105|ViString|R/W|None|None|
## **Description**
Specifies the destination terminal for exporting the Configuration List Step trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|The signal is exported to the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150117|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the fully-qualified signal name as a string.

**Default Values**:

PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696: /*ModuleName*/ConfigurationListStepTrigger, where *ModuleName* is the name of your device in MAX.

PXIe-5673E: /*AWGName*/ConfigurationListStepTrigger, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5820/5830/5831/5832/5840/5841: /*ModuleName*/ao/0/ConfigurationListStepTrigger, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Syntax for Terminal Names
# **NIRFSG\_ATTR\_CONFIGURATION\_LIST\_STEP\_TRIGGER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150098|ViInt32|R/W|None|None|
## **Description**
Specifies the type of trigger to use as the Configuration List Step Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|Generation starts immediately, but the list does not advance.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|Data operation does not start until a digital edge is detected. The source of the digital edge is specified in the [NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE](#chmtopic332) attribute, and the active edge is always rising.|
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
# Script

# Script_digital_edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150021|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the active edge for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_EDGE attribute, the NI-RFSG device must be in the Configuration state. 

**Defined Values:**

|NIRFSG\_VAL\_RISING\_EDGE|Asserts the trigger when the signal transitions from low level to high level.|
| :- | :- |
|NIRFSG\_VAL\_FALLING\_EDGE|Asserts the trigger when the signal transitions from high level to low level.|
**Default Value:** NIRFSG\_VAL\_RISING\_EDGE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Digital Edge Trigger
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_SCRIPT\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150020|ViString|R/W|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the source terminal for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_SYNC\_SCRIPT\_TRIGGER\_STR|The trigger is received on the Sync Script trigger line. This value is valid on only the PXIe-5644/5645/5646.|

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

PFI Lines

PXI Trigger Lines
# Digital_level

# **NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_ACTIVE\_LEVEL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150055|ViInt32|R/W|None|None|
## **Description**
Specifies the active level for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_LEVEL.

**Defined Values:**

|NIRFSG\_VAL\_ACTIVE\_HIGH |Trigger when the digital trigger signal is high.|
| :- | :- |
|NIRFSG\_VAL\_ACTIVE\_LOW|Trigger when the digital trigger signal is low.|
**Default Value:** NIRFSG\_VAL\_ACTIVE\_HIGH 

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Digital Level Trigger
# **NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150054|ViString|R/W|None|None|
## **Description**
Specifies the source terminal for the Script Trigger. This attribute is used when the [NIRFSG_ATTR_SCRIPT_TRIGGER_TYPE](#chmtopic342) attribute is set to NIRFSG\_VAL\_DIGITAL\_LEVEL. The NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE attribute is not case-sensitive.

To set the NIRFSG\_ATTR\_DIGITAL\_LEVEL\_SCRIPT\_TRIGGER\_SOURCE attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXIe DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_EXPORTED\_SCRIPT\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150022|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Script Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger—Refer to this topic for information about trigger delay.

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150116|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/ScriptTrigger*X*, where *AWGName* is the name of your associated AWG module in MAX and *X* is Script Trigger 0 through 3.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/ScriptTrigger*X*, where *BasebandModule* is the name of the baseband module of your device in MAX and *X* is Script Trigger 0 through 3.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/ScriptTrigger*X*, where *ModuleName* is the name of your device in MAX and *X* is Script Trigger 0 through 3.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Syntax for Terminal Names
# **NIRFSG\_ATTR\_SCRIPT\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150019|ViInt32|R/W|N/A|None|[niRFSG_ConfigureDigitalEdgeScriptTrigger](#chmtopic36)|
## **Description**
Specifies the Script Trigger type. Depending upon the value of this attribute, more attributes may be needed to fully configure the trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|No trigger is configured. Signal generation starts immediately.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|The data operation does not start until a digital edge is detected. The source of the digital edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic344) attribute, and the active edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE](#chmtopic343) attribute. |
|NIRFSG\_VAL\_DIGITAL\_LEVEL|The data operation does not start until the digital level is detected. The source of the digital level is specified in the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE](#chmtopic339) attribute, and the active level is specified in the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL](#chmtopic338) attribute. |
|NIRFSG\_VAL\_SOFTWARE|The data operation does not start until a software trigger occurs. You can create a software event by calling the [niRFSG_SendSoftwareEdgeTrigger](#chmtopic39) function. |



**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Trigger Types
# Start

# Start_digital_edge

# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250459|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)|
## **Description**
Specifies the active edge for the Start Trigger. This attribute is used when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE attribute, the NI-RFSG device must be in the Configuration state. 

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values:**

|NIRFSG\_VAL\_RISING\_EDGE|Occurs when the signal transitions from low level to high level.|
| :- | :- |
|NIRFSG\_VAL\_FALLING\_EDGE|Occurs when the signal transitions from high level to low level.|
**Default Value:** NIRFSG\_VAL\_RISING\_EDGE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Digital Edge Trigger
# **NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150002|ViString|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)|
## **Description**
Specifies the source terminal for the Start Trigger. This attribute is used when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_DIGITAL\_EDGE. The NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE attribute is not case-sensitive. To set the NIRFSG\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values**:

|NIRFSG\_VAL\_PFI0\_STR|The trigger is received on PFI 0.|
| :- | :- |
|NIRFSG\_VAL\_PFI1\_STR|The trigger is received on PFI 1.|
|NIRFSG\_VAL\_PFI2\_STR|The trigger is received on PFI 2.|
|NIRFSG\_VAL\_PFI3\_STR|The trigger is received on PFI 3.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The trigger is received on PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The trigger is received on PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The trigger is received on PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The trigger is received on PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The trigger is received on PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The trigger is received on PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The trigger is received on PXI trigger line 6.|
|NIRFSG\_VAL\_PXI\_TRIG7\_STR|The trigger is received on PXI trigger line 7.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|The trigger is received on the PXI star trigger line. This value is not valid on the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARB\_STR|The trigger is received on the PXI DStar B trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_SYNC\_START\_TRIGGER\_STR|The trigger is received on the Sync Start trigger line. This value is valid on only the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_TRIG\_IN\_STR|The trigger is received on the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150003|ViString|R/W|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Start Trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5654/5654 with PXIe-5696: The Start Trigger is valid only with a timer-based list when RF list mode is enabled.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|The signal is exported to the TRIG IN/OUT terminal. This value is valid on only the PXIe-5654/5654 with PXIe-5696.|
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

PFI Lines

PXI Trigger Lines
# Fifo_fullness

# **NIRFSG\_ATTR\_P2P\_ENDPOINT\_FULLNESS\_START\_TRIGGER\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data Type**|**Access**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|1150128|ViInt32|R/W|Yes|None|
## **Description**
Specifies the number of samples the endpoint must receive before the device starts generation. If no level is specified, NI-RFSG automatically sets this value to -1. This attribute applies only when the [NIRFSG_ATTR_START_TRIGGER_TYPE](#chmtopic348) attribute is set to NIRFSG\_VAL\_P2P\_ENDPOINT\_FULLNESS.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Due to an additional internal FIFO in the RF signal generator, the writer peer actually needs to write 2,304 bytes more than the quantity of data specified by this attribute to satisfy the trigger level.|
| :- | :- |
**Default Value:** -1, which allows NI-RFSG to select the appropriate fullness value.

**Supported Devices:** PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger
# **NIRFSG\_ATTR\_START\_TRIGGER\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150114|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXIe-5654/5654 with PXIe-5696: /*ModuleName*/StartTrigger, where *ModuleName* is the name of your device in MAX.

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/StartTrigger, where *ModuleName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/StartTrigger, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/StartTrigger, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Syntax for Terminal Names
# **NIRFSG\_ATTR\_START\_TRIGGER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250458|ViInt32|R/W|None|[niRFSG_ConfigureDigitalEdgeStartTrigger](#chmtopic32)<br>[niRFSG_ConfigureSoftwareStartTrigger](#chmtopic31)<br>[niRFSG_DisableStartTrigger](#chmtopic34)|
## **Description**
Specifies the Start Trigger type. Depending upon the value of this attribute, more attributes may be needed to fully configure the trigger. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_NONE|No trigger is configured.|
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_EDGE|The data operation does not start until a digital edge is detected. The source of the digital edge is specified with the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic344) attribute, and the active edge is specified in the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE](#chmtopic343) attribute. |
|NIRFSG\_VAL\_SOFTWARE|The data operation does not start until a software event occurs. You may create a software trigger by calling the [niRFSG_SendSoftwareEdgeTrigger](#chmtopic39) function. |
|NIRFSG\_VAL\_P2P\_ENDPOINT\_FULLNESS|The data operation does not start until the endpoint reaches the threshold specified in the [NIRFSG_ATTR_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL](#chmtopic346) attribute. |
**Default Value:** NIRFSG\_VAL\_NONE

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Start Trigger

Trigger Types
