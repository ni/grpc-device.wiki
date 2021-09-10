# Channel Attributes - Counter Input

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_CI\_Max**](#DAQmx_CI_Max)
  - [**DAQmx\_CI\_Min**](#DAQmx_CI_Min)
  - [**DAQmx\_CI\_CustomScaleName**](#DAQmx_CI_CustomScaleName)
  - [**DAQmx\_CI\_MeasType**](#DAQmx_CI_MeasType)
  - [**Frequency**](#counter_input_frequency)
    - [**DAQmx\_CI\_Freq\_Units**](#DAQmx_CI_Freq_Units)
    - [**Input**](#counter_frequency_input)
      - [**DAQmx\_CI\_Freq\_Term**](#DAQmx_CI_Freq_Term)
      - [**DAQmx\_CI\_Freq\_TermCfg**](#DAQmx_CI_Freq_TermCfg)
      - [**DAQmx\_CI\_Freq\_LogicLvlBehavior**](#DAQmx_CI_Freq_LogicLvlBehavior)
      - [**DAQmx\_CI\_Freq\_ThreshVoltage**](#DAQmx_CI_Freq_ThreshVoltage)
      - [**DAQmx\_CI\_Freq\_Hyst**](#DAQmx_CI_Freq_Hyst)
      - [**Digital Filter**](#counter_input_frequency_digital_filter)
        - [**DAQmx\_CI\_Freq\_DigFltr\_Enable**](#DAQmx_CI_Freq_DigFltr_Enable)
        - [**DAQmx\_CI\_Freq\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Freq_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_frequency_timebase)
          - [**DAQmx\_CI\_Freq\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Freq_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_Freq\_DigFltr\_TimebaseRate**](#DAQmx_CI_Freq_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_frequency_digital_synchronization)
        - [**DAQmx\_CI\_Freq\_DigSync\_Enable**](#DAQmx_CI_Freq_DigSync_Enable)
    - [**DAQmx\_CI\_Freq\_StartingEdge**](#DAQmx_CI_Freq_StartingEdge)
    - [**Measurement Specifications**](#frequency_measurements_specifications)
      - [**DAQmx\_CI\_Freq\_MeasMeth**](#DAQmx_CI_Freq_MeasMeth)
      - [**DAQmx\_CI\_Freq\_EnableAveraging**](#DAQmx_CI_Freq_EnableAveraging)
      - [**High Frequency**](#high_frequency)
        - [**DAQmx\_CI\_Freq\_MeasTime**](#DAQmx_CI_Freq_MeasTime)
      - [**Large Range**](#frequency_large_range)
        - [**DAQmx\_CI\_Freq\_Div**](#DAQmx_CI_Freq_Div)
  - [**Period**](#period)
    - [**DAQmx\_CI\_Period\_Units**](#DAQmx_CI_Period_Units)
    - [**Input**](#counter_period_input)
      - [**DAQmx\_CI\_Period\_Term**](#DAQmx_CI_Period_Term)
      - [**DAQmx\_CI\_Period\_TermCfg**](#DAQmx_CI_Period_TermCfg)
      - [**DAQmx\_CI\_Period\_LogicLvlBehavior**](#DAQmx_CI_Period_LogicLvlBehavior)
      - [**DAQmx\_CI\_Period\_ThreshVoltage**](#DAQmx_CI_Period_ThreshVoltage)
      - [**DAQmx\_CI\_Period\_Hyst**](#DAQmx_CI_Period_Hyst)
      - [**Digital Filter**](#counter_input_period_digital_filter)
        - [**DAQmx\_CI\_Period\_DigFltr\_Enable**](#DAQmx_CI_Period_DigFltr_Enable)
        - [**DAQmx\_CI\_Period\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Period_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_period_timebase)
          - [**DAQmx\_CI\_Period\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Period_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_Period\_DigFltr\_TimebaseRate**](#DAQmx_CI_Period_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_period_digital_synchronization)
        - [**DAQmx\_CI\_Period\_DigSync\_Enable**](#DAQmx_CI_Period_DigSync_Enable)
    - [**DAQmx\_CI\_Period\_StartingEdge**](#DAQmx_CI_Period_StartingEdge)
    - [**Measurement Specifications**](#period_measurements_specifications)
      - [**DAQmx\_CI\_Period\_MeasMeth**](#DAQmx_CI_Period_MeasMeth)
      - [**DAQmx\_CI\_Period\_EnableAveraging**](#DAQmx_CI_Period_EnableAveraging)
      - [**High Frequency**](#period_high_frequency)
        - [**DAQmx\_CI\_Period\_MeasTime**](#DAQmx_CI_Period_MeasTime)
      - [**Large Range**](#period_large_range)
        - [**DAQmx\_CI\_Period\_Div**](#DAQmx_CI_Period_Div)
  - [**Count Edges**](#count_edges)
    - [**Input**](#counter_count_edges_input)
      - [**DAQmx\_CI\_CountEdges\_Term**](#DAQmx_CI_CountEdges_Term)
      - [**DAQmx\_CI\_CountEdges\_TermCfg**](#DAQmx_CI_CountEdges_TermCfg)
      - [**DAQmx\_CI\_CountEdges\_LogicLvlBehavior**](#DAQmx_CI_CountEdges_LogicLvlBehavior)
      - [**DAQmx\_CI\_CountEdges\_ThreshVoltage**](#DAQmx_CI_CountEdges_ThreshVoltage)
      - [**DAQmx\_CI\_CountEdges\_Hyst**](#DAQmx_CI_CountEdges_Hyst)
      - [**Digital Filter**](#counter_input_count_edges_digital_filter)
        - [**DAQmx\_CI\_CountEdges\_DigFltr\_Enable**](#DAQmx_CI_CountEdges_DigFltr_Enable)
        - [**DAQmx\_CI\_CountEdges\_DigFltr\_MinPulseWidth**](#DAQmx_CI_CountEdges_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_count_edges_timebase)
          - [**DAQmx\_CI\_CountEdges\_DigFltr\_TimebaseSrc**](#DAQmx_CI_CountEdges_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_CountEdges\_DigFltr\_TimebaseRate**](#DAQmx_CI_CountEdges_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_count_edges_digital_synchronization)
        - [**DAQmx\_CI\_CountEdges\_DigSync\_Enable**](#DAQmx_CI_CountEdges_DigSync_Enable)
    - [**Count Direction**](#count_direction)
      - [**DAQmx\_CI\_CountEdges\_Dir**](#DAQmx_CI_CountEdges_Dir)
      - [**Input**](#counter_count_direction_input)
        - [**DAQmx\_CI\_CountEdges\_DirTerm**](#DAQmx_CI_CountEdges_DirTerm)
        - [**DAQmx\_CI\_CountEdges\_CountDir\_TermCfg**](#DAQmx_CI_CountEdges_CountDir_TermCfg)
        - [**DAQmx\_CI\_CountEdges\_CountDir\_LogicLvlBehavior**](#DAQmx_CI_CountEdges_CountDir_LogicLvlBehavior)
        - [**DAQmx\_CI\_CountEdges\_CountDir\_ThreshVoltage**](#DAQmx_CI_CountEdges_CountDir_ThreshVoltage)
        - [**DAQmx\_CI\_CountEdges\_CountDir\_Hyst**](#DAQmx_CI_CountEdges_CountDir_Hyst)
        - [**Digital Filter**](#counter_input_count_direction_digital_filter)
          - [**DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_Enable**](#DAQmx_CI_CountEdges_CountDir_DigFltr_Enable)
          - [**DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_MinPulseWidth**](#DAQmx_CI_CountEdges_CountDir_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_input_count_direction_timebase)
            - [**DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_TimebaseSrc**](#DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_TimebaseRate**](#DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_input_count_direction_digital_synchronization)
          - [**DAQmx\_CI\_CountEdges\_CountDir\_DigSync\_Enable**](#DAQmx_CI_CountEdges_CountDir_DigSync_Enable)
    - [**DAQmx\_CI\_CountEdges\_InitialCnt**](#DAQmx_CI_CountEdges_InitialCnt)
    - [**DAQmx\_CI\_CountEdges\_ActiveEdge**](#DAQmx_CI_CountEdges_ActiveEdge)
    - [**Count Reset**](#count_reset)
      - [**DAQmx\_CI\_CountEdges\_CountReset\_Enable**](#DAQmx_CI_CountEdges_CountReset_Enable)
      - [**DAQmx\_CI\_CountEdges\_CountReset\_ResetCount**](#DAQmx_CI_CountEdges_CountReset_ResetCount)
      - [**Input**](#counter_count_reset_input)
        - [**DAQmx\_CI\_CountEdges\_CountReset\_Term**](#DAQmx_CI_CountEdges_CountReset_Term)
        - [**DAQmx\_CI\_CountEdges\_CountReset\_TermCfg**](#DAQmx_CI_CountEdges_CountReset_TermCfg)
        - [**DAQmx\_CI\_CountEdges\_CountReset\_LogicLvlBehavior**](#DAQmx_CI_CountEdges_CountReset_LogicLvlBehavior)
        - [**DAQmx\_CI\_CountEdges\_CountReset\_ThreshVoltage**](#DAQmx_CI_CountEdges_CountReset_ThreshVoltage)
        - [**DAQmx\_CI\_CountEdges\_CountReset\_Hyst**](#DAQmx_CI_CountEdges_CountReset_Hyst)
        - [**Digital Filter**](#counter_input_count_reset_digital_filter)
          - [**DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_Enable**](#DAQmx_CI_CountEdges_CountReset_DigFltr_Enable)
          - [**DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_MinPulseWidth**](#DAQmx_CI_CountEdges_CountReset_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_input_count_reset_timebase)
            - [**DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_TimebaseSrc**](#DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_TimebaseRate**](#DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_input_count_reset_digital_synchronization)
          - [**DAQmx\_CI\_CountEdges\_CountReset\_DigSync\_Enable**](#DAQmx_CI_CountEdges_CountReset_DigSync_Enable)
      - [**DAQmx\_CI\_CountEdges\_CountReset\_ActiveEdge**](#DAQmx_CI_CountEdges_CountReset_ActiveEdge)
    - [**Gate**](#gate)
      - [**DAQmx\_CI\_CountEdges\_Gate\_Enable**](#DAQmx_CI_CountEdges_Gate_Enable)
      - [**Input**](#counter_gate_input)
        - [**DAQmx\_CI\_CountEdges\_Gate\_Term**](#DAQmx_CI_CountEdges_Gate_Term)
        - [**DAQmx\_CI\_CountEdges\_Gate\_TermCfg**](#DAQmx_CI_CountEdges_Gate_TermCfg)
        - [**DAQmx\_CI\_CountEdges\_Gate\_LogicLvlBehavior**](#DAQmx_CI_CountEdges_Gate_LogicLvlBehavior)
        - [**DAQmx\_CI\_CountEdges\_Gate\_ThreshVoltage**](#DAQmx_CI_CountEdges_Gate_ThreshVoltage)
        - [**DAQmx\_CI\_CountEdges\_Gate\_Hyst**](#DAQmx_CI_CountEdges_Gate_Hyst)
        - [**Digital Filter**](#counter_input_gate_digital_filter)
          - [**DAQmx\_CI\_CountEdges\_Gate\_DigFltrEnable**](#DAQmx_CI_CountEdges_Gate_DigFltrEnable)
          - [**DAQmx\_CI\_CountEdges\_Gate\_DigFltrMinPulseWidth**](#DAQmx_CI_CountEdges_Gate_DigFltrMinPulseWidth)
          - [**Timebase**](#counter_input_gate_timebase)
            - [**DAQmx\_CI\_CountEdges\_Gate\_DigFltrTimebaseSrc**](#DAQmx_CI_CountEdges_Gate_DigFltrTimebaseSrc)
            - [**DAQmx\_CI\_CountEdges\_Gate\_DigFltrTimebaseRate**](#DAQmx_CI_CountEdges_Gate_DigFltrTimebaseRate)
      - [**DAQmx\_CI\_CountEdges\_GateWhen**](#DAQmx_CI_CountEdges_GateWhen)
  - [**Duty Cycle**](#duty_cycle)
    - [**Input**](#counter_duty_cycle_input)
      - [**DAQmx\_CI\_DutyCycle\_Term**](#DAQmx_CI_DutyCycle_Term)
      - [**DAQmx\_CI\_DutyCycle\_TermCfg**](#DAQmx_CI_DutyCycle_TermCfg)
      - [**DAQmx\_CI\_DutyCycle\_LogicLvlBehavior**](#DAQmx_CI_DutyCycle_LogicLvlBehavior)
      - [**Digital Filter**](#counter_input_duty_cycle_digital_filter)
        - [**DAQmx\_CI\_DutyCycle\_DigFltr\_Enable**](#DAQmx_CI_DutyCycle_DigFltr_Enable)
        - [**DAQmx\_CI\_DutyCycle\_DigFltr\_MinPulseWidth**](#DAQmx_CI_DutyCycle_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_duty_cycle_timebase)
          - [**DAQmx\_CI\_DutyCycle\_DigFltr\_TimebaseSrc**](#DAQmx_CI_DutyCycle_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_DutyCycle\_DigFltr\_TimebaseRate**](#DAQmx_CI_DutyCycle_DigFltr_TimebaseRate)
    - [**DAQmx\_CI\_DutyCycle\_StartingEdge**](#DAQmx_CI_DutyCycle_StartingEdge)
  - [**Position**](#counter_position)
    - [**Angular Encoder**](#counter_position_angular_encoder)
      - [**DAQmx\_CI\_AngEncoder\_Units**](#DAQmx_CI_AngEncoder_Units)
      - [**DAQmx\_CI\_AngEncoder\_PulsesPerRev**](#DAQmx_CI_AngEncoder_PulsesPerRev)
      - [**DAQmx\_CI\_AngEncoder\_InitialAngle**](#DAQmx_CI_AngEncoder_InitialAngle)
    - [**Linear Encoder**](#counter_position_linear_encoder)
      - [**DAQmx\_CI\_LinEncoder\_Units**](#DAQmx_CI_LinEncoder_Units)
      - [**DAQmx\_CI\_LinEncoder\_DistPerPulse**](#DAQmx_CI_LinEncoder_DistPerPulse)
      - [**DAQmx\_CI\_LinEncoder\_InitialPos**](#DAQmx_CI_LinEncoder_InitialPos)
    - [**DAQmx\_CI\_Encoder\_DecodingType**](#DAQmx_CI_Encoder_DecodingType)
    - [**A Input**](#counter_position_a_input)
      - [**DAQmx\_CI\_Encoder\_AInputTerm**](#DAQmx_CI_Encoder_AInputTerm)
      - [**DAQmx\_CI\_Encoder\_AInputTermCfg**](#DAQmx_CI_Encoder_AInputTermCfg)
      - [**DAQmx\_CI\_Encoder\_AInputLogicLvlBehavior**](#DAQmx_CI_Encoder_AInputLogicLvlBehavior)
      - [**Digital Filter**](#counter_input_a_input_digital_filter)
        - [**DAQmx\_CI\_Encoder\_AInput\_DigFltr\_Enable**](#DAQmx_CI_Encoder_AInput_DigFltr_Enable)
        - [**DAQmx\_CI\_Encoder\_AInput\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Encoder_AInput_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_a_input_timebase)
          - [**DAQmx\_CI\_Encoder\_AInput\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Encoder_AInput_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_Encoder\_AInput\_DigFltr\_TimebaseRate**](#DAQmx_CI_Encoder_AInput_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_a_input_digital_synchronization)
        - [**DAQmx\_CI\_Encoder\_AInput\_DigSync\_Enable**](#DAQmx_CI_Encoder_AInput_DigSync_Enable)
    - [**B Input**](#counter_position_b_input)
      - [**DAQmx\_CI\_Encoder\_BInputTerm**](#DAQmx_CI_Encoder_BInputTerm)
      - [**DAQmx\_CI\_Encoder\_BInputTermCfg**](#DAQmx_CI_Encoder_BInputTermCfg)
      - [**DAQmx\_CI\_Encoder\_BInputLogicLvlBehavior**](#DAQmx_CI_Encoder_BInputLogicLvlBehavior)
      - [**Digital Filter**](#counter_input_b_input_digital_filter)
        - [**DAQmx\_CI\_Encoder\_BInput\_DigFltr\_Enable**](#DAQmx_CI_Encoder_BInput_DigFltr_Enable)
        - [**DAQmx\_CI\_Encoder\_BInput\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Encoder_BInput_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_b_input_timebase)
          - [**DAQmx\_CI\_Encoder\_BInput\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Encoder_BInput_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_Encoder\_BInput\_DigFltr\_TimebaseRate**](#DAQmx_CI_Encoder_BInput_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_b_input_digital_synchronization)
        - [**DAQmx\_CI\_Encoder\_BInput\_DigSync\_Enable**](#DAQmx_CI_Encoder_BInput_DigSync_Enable)
    - [**Z Input**](#z_input)
      - [**DAQmx\_CI\_Encoder\_ZInputTerm**](#DAQmx_CI_Encoder_ZInputTerm)
      - [**DAQmx\_CI\_Encoder\_ZInputTermCfg**](#DAQmx_CI_Encoder_ZInputTermCfg)
      - [**DAQmx\_CI\_Encoder\_ZInputLogicLvlBehavior**](#DAQmx_CI_Encoder_ZInputLogicLvlBehavior)
      - [**Digital Filter**](#counter_input_z_input_digital_filter)
        - [**DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_Enable**](#DAQmx_CI_Encoder_ZInput_DigFltr_Enable)
        - [**DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Encoder_ZInput_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_z_input_timebase)
          - [**DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_TimebaseRate**](#DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_z_input_digital_synchronization)
        - [**DAQmx\_CI\_Encoder\_ZInput\_DigSync\_Enable**](#DAQmx_CI_Encoder_ZInput_DigSync_Enable)
    - [**DAQmx\_CI\_Encoder\_ZIndexEnable**](#DAQmx_CI_Encoder_ZIndexEnable)
    - [**DAQmx\_CI\_Encoder\_ZIndexVal**](#DAQmx_CI_Encoder_ZIndexVal)
    - [**DAQmx\_CI\_Encoder\_ZIndexPhase**](#DAQmx_CI_Encoder_ZIndexPhase)
  - [**Pulse Width**](#pulse_width)
    - [**DAQmx\_CI\_PulseWidth\_Units**](#DAQmx_CI_PulseWidth_Units)
    - [**Input**](#counter_pulse_width_input)
      - [**DAQmx\_CI\_PulseWidth\_Term**](#DAQmx_CI_PulseWidth_Term)
      - [**DAQmx\_CI\_PulseWidth\_TermCfg**](#DAQmx_CI_PulseWidth_TermCfg)
      - [**DAQmx\_CI\_PulseWidth\_LogicLvlBehavior**](#DAQmx_CI_PulseWidth_LogicLvlBehavior)
      - [**Digital Filter**](#counter_input_pulse_width_digital_filter)
        - [**DAQmx\_CI\_PulseWidth\_DigFltr\_Enable**](#DAQmx_CI_PulseWidth_DigFltr_Enable)
        - [**DAQmx\_CI\_PulseWidth\_DigFltr\_MinPulseWidth**](#DAQmx_CI_PulseWidth_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_pulse_width_timebase)
          - [**DAQmx\_CI\_PulseWidth\_DigFltr\_TimebaseSrc**](#DAQmx_CI_PulseWidth_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_PulseWidth\_DigFltr\_TimebaseRate**](#DAQmx_CI_PulseWidth_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_pulse_width_synchronization)
        - [**DAQmx\_CI\_PulseWidth\_DigSync\_Enable**](#DAQmx_CI_PulseWidth_DigSync_Enable)
    - [**DAQmx\_CI\_PulseWidth\_StartingEdge**](#DAQmx_CI_PulseWidth_StartingEdge)
  - [**Timestamp**](#timestamp)
    - [**DAQmx\_CI\_Timestamp\_Units**](#DAQmx_CI_Timestamp_Units)
    - [**DAQmx\_CI\_Timestamp\_InitialSeconds**](#DAQmx_CI_Timestamp_InitialSeconds)
    - [**Gps**](#gps)
      - [**DAQmx\_CI\_GPS\_SyncMethod**](#DAQmx_CI_GPS_SyncMethod)
      - [**DAQmx\_CI\_GPS\_SyncSrc**](#DAQmx_CI_GPS_SyncSrc)
  - [**Velocity**](#counter_velocity)
    - [**Angular Encoder**](#counter_velocity_angular_encoder)
      - [**DAQmx\_CI\_Velocity\_AngEncoder\_Units**](#DAQmx_CI_Velocity_AngEncoder_Units)
      - [**DAQmx\_CI\_Velocity\_AngEncoder\_PulsesPerRev**](#DAQmx_CI_Velocity_AngEncoder_PulsesPerRev)
    - [**Linear Encoder**](#counter_velocity_linear_encoder)
      - [**DAQmx\_CI\_Velocity\_LinEncoder\_Units**](#DAQmx_CI_Velocity_LinEncoder_Units)
      - [**DAQmx\_CI\_Velocity\_LinEncoder\_DistPerPulse**](#DAQmx_CI_Velocity_LinEncoder_DistPerPulse)
    - [**DAQmx\_CI\_Velocity\_Encoder\_DecodingType**](#DAQmx_CI_Velocity_Encoder_DecodingType)
    - [**A Input**](#counter_velocity_a_input)
      - [**DAQmx\_CI\_Velocity\_Encoder\_AInputTerm**](#DAQmx_CI_Velocity_Encoder_AInputTerm)
      - [**DAQmx\_CI\_Velocity\_Encoder\_AInputTermCfg**](#DAQmx_CI_Velocity_Encoder_AInputTermCfg)
      - [**DAQmx\_CI\_Velocity\_Encoder\_AInputLogicLvlBehavior**](#DAQmx_CI_Velocity_Encoder_AInputLogicLvlBehavior)
      - [**Digital Filter**](#a_input_digital_filter)
        - [**DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_Enable**](#DAQmx_CI_Velocity_Encoder_AInputDigFltr_Enable)
        - [**DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_MinPulseWidth**](#DAQmx_CI_Velocity_Encoder_AInputDigFltr_MinPulseWidth)
        - [**DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_TimebaseSrc**](#DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseSrc)
        - [**DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_TimebaseRate**](#DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseRate)
    - [**B Input**](#counter_velocity_b_input)
      - [**DAQmx\_CI\_Velocity\_Encoder\_BInputTerm**](#DAQmx_CI_Velocity_Encoder_BInputTerm)
      - [**DAQmx\_CI\_Velocity\_Encoder\_BInputTermCfg**](#DAQmx_CI_Velocity_Encoder_BInputTermCfg)
      - [**DAQmx\_CI\_Velocity\_Encoder\_BInputLogicLvlBehavior**](#DAQmx_CI_Velocity_Encoder_BInputLogicLvlBehavior)
      - [**Digital Filter**](#b_input_digital_filter)
        - [**DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_Enable**](#DAQmx_CI_Velocity_Encoder_BInputDigFltr_Enable)
        - [**DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_MinPulseWidth**](#DAQmx_CI_Velocity_Encoder_BInputDigFltr_MinPulseWidth)
        - [**DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_TimebaseSrc**](#DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseSrc)
        - [**DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_TimebaseRate**](#DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseRate)
    - [**Advanced**](#velocity_advanced)
      - [**DAQmx\_CI\_Velocity\_MeasTime**](#DAQmx_CI_Velocity_MeasTime)
      - [**DAQmx\_CI\_Velocity\_Div**](#DAQmx_CI_Velocity_Div)
  - [**Two Edge Separation**](#two_edge_separation)
    - [**DAQmx\_CI\_TwoEdgeSep\_Units**](#DAQmx_CI_TwoEdgeSep_Units)
    - [**First**](#two_edge_separation_first)
      - [**Input**](#two_edge_separation_first_input)
        - [**DAQmx\_CI\_TwoEdgeSep\_FirstTerm**](#DAQmx_CI_TwoEdgeSep_FirstTerm)
        - [**DAQmx\_CI\_TwoEdgeSep\_FirstTermCfg**](#DAQmx_CI_TwoEdgeSep_FirstTermCfg)
        - [**DAQmx\_CI\_TwoEdgeSep\_FirstLogicLvlBehavior**](#DAQmx_CI_TwoEdgeSep_FirstLogicLvlBehavior)
        - [**Digital Filter**](#two_edge_separation_first_digital_filter)
          - [**DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_Enable**](#DAQmx_CI_TwoEdgeSep_First_DigFltr_Enable)
          - [**DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_MinPulseWidth**](#DAQmx_CI_TwoEdgeSep_First_DigFltr_MinPulseWidth)
          - [**Timebase**](#two_edge_separation_first_timebase)
            - [**DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_TimebaseSrc**](#DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_TimebaseRate**](#DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#two_edge_separation_first_synchronization)
          - [**DAQmx\_CI\_TwoEdgeSep\_First\_DigSync\_Enable**](#DAQmx_CI_TwoEdgeSep_First_DigSync_Enable)
      - [**DAQmx\_CI\_TwoEdgeSep\_FirstEdge**](#DAQmx_CI_TwoEdgeSep_FirstEdge)
    - [**Second**](#two_edge_separation_second)
      - [**Input**](#two_edge_separation_second_input)
        - [**DAQmx\_CI\_TwoEdgeSep\_SecondTerm**](#DAQmx_CI_TwoEdgeSep_SecondTerm)
        - [**DAQmx\_CI\_TwoEdgeSep\_SecondTermCfg**](#DAQmx_CI_TwoEdgeSep_SecondTermCfg)
        - [**DAQmx\_CI\_TwoEdgeSep\_SecondLogicLvlBehavior**](#DAQmx_CI_TwoEdgeSep_SecondLogicLvlBehavior)
        - [**Digital Filter**](#two_edge_separation_second_digital_filter)
          - [**DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_Enable**](#DAQmx_CI_TwoEdgeSep_Second_DigFltr_Enable)
          - [**DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_MinPulseWidth**](#DAQmx_CI_TwoEdgeSep_Second_DigFltr_MinPulseWidth)
          - [**Timebase**](#two_edge_separation_second_timebase)
            - [**DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_TimebaseSrc**](#DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_TimebaseRate**](#DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#two_edge_separation_second_synchronization)
          - [**DAQmx\_CI\_TwoEdgeSep\_Second\_DigSync\_Enable**](#DAQmx_CI_TwoEdgeSep_Second_DigSync_Enable)
      - [**DAQmx\_CI\_TwoEdgeSep\_SecondEdge**](#DAQmx_CI_TwoEdgeSep_SecondEdge)
  - [**Semi-Period**](#semi-period)
    - [**DAQmx\_CI\_SemiPeriod\_Units**](#DAQmx_CI_SemiPeriod_Units)
    - [**Input**](#semi-period_input)
      - [**DAQmx\_CI\_SemiPeriod\_Term**](#DAQmx_CI_SemiPeriod_Term)
      - [**DAQmx\_CI\_SemiPeriod\_TermCfg**](#DAQmx_CI_SemiPeriod_TermCfg)
      - [**DAQmx\_CI\_SemiPeriod\_LogicLvlBehavior**](#DAQmx_CI_SemiPeriod_LogicLvlBehavior)
      - [**Digital Filter**](#semi-period_digital_filter)
        - [**DAQmx\_CI\_SemiPeriod\_DigFltr\_Enable**](#DAQmx_CI_SemiPeriod_DigFltr_Enable)
        - [**DAQmx\_CI\_SemiPeriod\_DigFltr\_MinPulseWidth**](#DAQmx_CI_SemiPeriod_DigFltr_MinPulseWidth)
        - [**Timebase**](#semi-period_timebase)
          - [**DAQmx\_CI\_SemiPeriod\_DigFltr\_TimebaseSrc**](#DAQmx_CI_SemiPeriod_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_SemiPeriod\_DigFltr\_TimebaseRate**](#DAQmx_CI_SemiPeriod_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#semi-period_digital_synchronization)
        - [**DAQmx\_CI\_SemiPeriod\_DigSync\_Enable**](#DAQmx_CI_SemiPeriod_DigSync_Enable)
    - [**DAQmx\_CI\_SemiPeriod\_StartingEdge**](#DAQmx_CI_SemiPeriod_StartingEdge)
  - [**Pulse**](#counter_input_pulse)
    - [**Frequency**](#input_pulse_frequency)
      - [**DAQmx\_CI\_Pulse\_Freq\_Units**](#DAQmx_CI_Pulse_Freq_Units)
      - [**Input**](#counter_input_pulse_frequency_input)
        - [**DAQmx\_CI\_Pulse\_Freq\_Term**](#DAQmx_CI_Pulse_Freq_Term)
        - [**DAQmx\_CI\_Pulse\_Freq\_TermCfg**](#DAQmx_CI_Pulse_Freq_TermCfg)
        - [**DAQmx\_CI\_Pulse\_Freq\_LogicLvlBehavior**](#DAQmx_CI_Pulse_Freq_LogicLvlBehavior)
        - [**Digital Filter**](#counter_input_pulse_frequency_digital_filter)
          - [**DAQmx\_CI\_Pulse\_Freq\_DigFltr\_Enable**](#DAQmx_CI_Pulse_Freq_DigFltr_Enable)
          - [**DAQmx\_CI\_Pulse\_Freq\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Pulse_Freq_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_input_pulse_frequency_timebase)
            - [**DAQmx\_CI\_Pulse\_Freq\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Pulse_Freq_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_Pulse\_Freq\_DigFltr\_TimebaseRate**](#DAQmx_CI_Pulse_Freq_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_input_pulse_frequency_digital_synchronization)
          - [**DAQmx\_CI\_Pulse\_Freq\_DigSync\_Enable**](#DAQmx_CI_Pulse_Freq_DigSync_Enable)
      - [**DAQmx\_CI\_Pulse\_Freq\_Start\_Edge**](#DAQmx_CI_Pulse_Freq_Start_Edge)
    - [**Time**](#counter_input_pulse_time)
      - [**DAQmx\_CI\_Pulse\_Time\_Units**](#DAQmx_CI_Pulse_Time_Units)
      - [**Input**](#counter_input_pulse_time_input)
        - [**DAQmx\_CI\_Pulse\_Time\_Term**](#DAQmx_CI_Pulse_Time_Term)
        - [**DAQmx\_CI\_Pulse\_Time\_TermCfg**](#DAQmx_CI_Pulse_Time_TermCfg)
        - [**DAQmx\_CI\_Pulse\_Time\_LogicLvlBehavior**](#DAQmx_CI_Pulse_Time_LogicLvlBehavior)
        - [**Digital Filter**](#counter_input_pulse_time_digital_filter)
          - [**DAQmx\_CI\_Pulse\_Time\_DigFltr\_Enable**](#DAQmx_CI_Pulse_Time_DigFltr_Enable)
          - [**DAQmx\_CI\_Pulse\_Time\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Pulse_Time_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_input_pulse_time_timebase)
            - [**DAQmx\_CI\_Pulse\_Time\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Pulse_Time_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_Pulse\_Time\_DigFltr\_TimebaseRate**](#DAQmx_CI_Pulse_Time_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_input_pulse_time_digital_synchronization)
          - [**DAQmx\_CI\_Pulse\_Time\_DigSync\_Enable**](#DAQmx_CI_Pulse_Time_DigSync_Enable)
      - [**DAQmx\_CI\_Pulse\_Time\_StartEdge**](#DAQmx_CI_Pulse_Time_StartEdge)
    - [**Ticks**](#input_pulse_ticks)
      - [**Input**](#counter_input_pulse_ticks_input)
        - [**DAQmx\_CI\_Pulse\_Ticks\_Term**](#DAQmx_CI_Pulse_Ticks_Term)
        - [**DAQmx\_CI\_Pulse\_Ticks\_TermCfg**](#DAQmx_CI_Pulse_Ticks_TermCfg)
        - [**DAQmx\_CI\_Pulse\_Ticks\_LogicLvlBehavior**](#DAQmx_CI_Pulse_Ticks_LogicLvlBehavior)
        - [**Digital Filter**](#counter_input_pulse_ticks_digital_filter)
          - [**DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_Enable**](#DAQmx_CI_Pulse_Ticks_DigFltr_Enable)
          - [**DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_MinPulseWidth**](#DAQmx_CI_Pulse_Ticks_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_input_pulse_ticks_timebase)
            - [**DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_TimebaseSrc**](#DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseSrc)
            - [**DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_TimebaseRate**](#DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_input_pulse_ticks_digital_synchronization)
          - [**DAQmx\_CI\_Pulse\_Ticks\_DigSync\_Enable**](#DAQmx_CI_Pulse_Ticks_DigSync_Enable)
      - [**DAQmx\_CI\_Pulse\_Ticks\_StartEdge**](#DAQmx_CI_Pulse_Ticks_StartEdge)
  - [**General Properties**](#counter_input_general_properties)
    - [**Counter Input Timebase**](#counter_input_timebase)
      - [**DAQmx\_CI\_CtrTimebaseSrc**](#DAQmx_CI_CtrTimebaseSrc)
      - [**DAQmx\_CI\_CtrTimebaseRate**](#DAQmx_CI_CtrTimebaseRate)
      - [**DAQmx\_CI\_CtrTimebaseActiveEdge**](#DAQmx_CI_CtrTimebaseActiveEdge)
      - [**Digital Filter**](#digital_filter)
        - [**DAQmx\_CI\_CtrTimebase\_DigFltr\_Enable**](#DAQmx_CI_CtrTimebase_DigFltr_Enable)
        - [**DAQmx\_CI\_CtrTimebase\_DigFltr\_MinPulseWidth**](#DAQmx_CI_CtrTimebase_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_input_counter_timebase)
          - [**DAQmx\_CI\_CtrTimebase\_DigFltr\_TimebaseSrc**](#DAQmx_CI_CtrTimebase_DigFltr_TimebaseSrc)
          - [**DAQmx\_CI\_CtrTimebase\_DigFltr\_TimebaseRate**](#DAQmx_CI_CtrTimebase_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_input_counter_digital_synchronization)
        - [**DAQmx\_CI\_CtrTimebase\_DigSync\_Enable**](#DAQmx_CI_CtrTimebase_DigSync_Enable)
    - [**Input Configuration**](#counter_input_configuration)
      - [**DAQmx\_CI\_ThreshVoltage**](#DAQmx_CI_ThreshVoltage)
    - [**Filter**](#counter_filter)
      - [**DAQmx\_CI\_Filter\_Enable**](#DAQmx_CI_Filter_Enable)
      - [**DAQmx\_CI\_Filter\_Freq**](#DAQmx_CI_Filter_Freq)
      - [**DAQmx\_CI\_Filter\_Response**](#DAQmx_CI_Filter_Response)
      - [**DAQmx\_CI\_Filter\_Order**](#DAQmx_CI_Filter_Order)
      - [**DAQmx\_CI\_FilterDelay**](#DAQmx_CI_FilterDelay)
      - [**DAQmx\_CI\_FilterDelayUnits**](#DAQmx_CI_FilterDelayUnits)
    - [**More**](#counter_input_more)
      - [**DAQmx\_CI\_Count**](#DAQmx_CI_Count)
      - [**DAQmx\_CI\_OutputState**](#DAQmx_CI_OutputState)
      - [**DAQmx\_CI\_TCReached**](#DAQmx_CI_TCReached)
      - [**DAQmx\_CI\_CtrTimebaseMasterTimebaseDiv**](#DAQmx_CI_CtrTimebaseMasterTimebaseDiv)
      - [**DAQmx\_CI\_SampClkOverrunBehavior**](#DAQmx_CI_SampClkOverrunBehavior)
      - [**DAQmx\_CI\_SampClkOverrunSentinelVal**](#DAQmx_CI_SampClkOverrunSentinelVal)
      - [**Advanced**](#counter_input_advanced)
        - [**Data Transfer And Memory**](#counter_input_data_transfer_and_memory)
          - [**DAQmx\_CI\_DataXferMech**](#DAQmx_CI_DataXferMech)
          - [**DAQmx\_CI\_DataXferReqCond**](#DAQmx_CI_DataXferReqCond)
          - [**DAQmx\_CI\_UsbXferReqSize**](#DAQmx_CI_UsbXferReqSize)
          - [**DAQmx\_CI\_UsbXferReqCount**](#DAQmx_CI_UsbXferReqCount)
          - [**DAQmx\_CI\_MemMapEnable**](#DAQmx_CI_MemMapEnable)
          - [**DAQmx\_CI\_NumPossiblyInvalidSamps**](#DAQmx_CI_NumPossiblyInvalidSamps)
        - [**DAQmx\_CI\_DupCountPrevent**](#DAQmx_CI_DupCountPrevent)
        - [**DAQmx\_CI\_Prescaler**](#DAQmx_CI_Prescaler)
        - [**DAQmx\_CI\_MaxMeasPeriod**](#DAQmx_CI_MaxMeasPeriod)

# **DAQmx\_CI\_Max**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum value you expect to measure. This value is in the units you specify with a units property. When you query this property, it returns the coerced maximum value that the hardware can measure with the current settings.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Min**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the minimum value you expect to measure. This value is in the units you specify with a units property. When you query this property, it returns the coerced minimum value that the hardware can measure with the current settings.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CustomScaleName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a custom scale for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_MeasType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the measurement to take with the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_CountEdges|10125|Count edges of a digital signal.|
| :- | :- | :- |
|DAQmx\_Val\_Freq|10179|Measure the frequency of a digital signal.|
|DAQmx\_Val\_Period|10256|Measure the period of a digital signal.|
|DAQmx\_Val\_PulseWidth|10359|Measure the width of a pulse of a digital signal.|
|DAQmx\_Val\_SemiPeriod|10289|Measure the time between state transitions of a digital signal.|
|DAQmx\_Val\_PulseFrequency|15864|Pulse measurement, returning the result as frequency and duty cycle.|
|DAQmx\_Val\_PulseTime|15865|Pulse measurement, returning the result as high time and low time.|
|DAQmx\_Val\_PulseTicks|15866|Pulse measurement, returning the result as high ticks and low ticks.|
|DAQmx\_Val\_DutyCycle|16070|Measure the duty cycle of a digital signal.|
|DAQmx\_Val\_Position\_AngEncoder|10360|Angular position measurement using an angular encoder.|
|DAQmx\_Val\_Position\_LinEncoder|10361|Linear position measurement using a linear encoder.|
|DAQmx\_Val\_Velocity\_AngEncoder|16078|Angular velocity measurement using an angular encoder.|
|DAQmx\_Val\_Velocity\_LinEncoder|16079|Linear velocity measurement using a linear encoder.|
|DAQmx\_Val\_TwoEdgeSep|10267|Measure time between edges of two digital signals.|
|DAQmx\_Val\_GPS\_Timestamp|10362|Timestamp measurement, synchronizing the counter to a GPS receiver.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Counter Input Frequency

# **DAQmx\_CI\_Freq\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return frequency measurements.|

**Valid values**

|DAQmx\_Val\_Hz|10373|Hertz.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Frequency Input

# **DAQmx\_CI\_Freq\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize waveform repetitions. Select a voltage level that occurs only once within the entire period of a waveform. You also can select a voltage that occurs only once while the voltage rises or falls.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level to apply to [DAQmx_CI_Freq_ThreshVoltage](#chmtopic315). When [DAQmx_CI_Freq_StartingEdge](#chmtopic322) is rising, the source signal must first fall below [DAQmx_CI_Freq_ThreshVoltage](#chmtopic315) minus the hysteresis before a rising edge is detected at [DAQmx_CI_Freq_ThreshVoltage](#chmtopic315). When [DAQmx_CI_Freq_StartingEdge](#chmtopic322) is falling, the source signal must first rise above [DAQmx_CI_Freq_ThreshVoltage](#chmtopic315) plus the hysteresis before a falling edge is detected at [DAQmx_CI_Freq_ThreshVoltage](#chmtopic315).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Frequency Digital Filter

# **DAQmx\_CI\_Freq\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Frequency Timebase

# **DAQmx\_CI\_Freq\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Frequency Digital Synchronization

# **DAQmx\_CI\_Freq\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_StartingEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies between which edges to measure the frequency of the signal.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Frequency Measurements Specifications

# **DAQmx\_CI\_Freq\_MeasMeth**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the method to use to measure the frequency of the signal.|

**Valid values**

|DAQmx\_Val\_LowFreq1Ctr|10105|Use one counter that uses a constant timebase to measure the input signal.|
| :- | :- | :- |
|DAQmx\_Val\_HighFreq2Ctr|10157|Use two counters, one of which counts pulses of the signal to measure during the specified measurement time.|
|DAQmx\_Val\_LargeRng2Ctr|10205|Use one counter to divide the frequency of the input signal to create a lower-frequency signal that the second counter can more easily measure.|
|DAQmx\_Val\_DynAvg|16065|Uses one counter with configuration options to control the amount of averaging or filtering applied to the counter measurements. Set filtering options to balance measurement accuracy and noise versus latency.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Freq\_EnableAveraging**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable averaging mode for Sample Clock-timed frequency measurements.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# High Frequency

# **DAQmx\_CI\_Freq\_MeasTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the length of time to measure the frequency of the signal if [DAQmx_CI_Freq_MeasMeth](#chmtopic323) is DAQmx\_Val\_HighFreq2Ctr. Measurement accuracy increases with increased measurement time and with increased signal frequency. If you measure a high-frequency signal for too long, however, the count register could roll over, which results in an incorrect measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Frequency Large Range

# **DAQmx\_CI\_Freq\_Div**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the value by which to divide the input signal if [DAQmx_CI_Freq_MeasMeth](#chmtopic323) is DAQmx\_Val\_LargeRng2Ctr. The larger the divisor, the more accurate the measurement. However, too large a value could cause the count register to roll over, which results in an incorrect measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Period

# **DAQmx\_CI\_Period\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the unit to use to return period measurements.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Period Input

# **DAQmx\_CI\_Period\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize waveform repetitions. Select a voltage level that occurs only once within the entire period of a waveform. You also can select a voltage that occurs only once while the voltage rises or falls.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level to apply to [DAQmx_CI_Period_ThreshVoltage](#chmtopic331). When [DAQmx_CI_Period_StartingEdge](#chmtopic338) is rising, the source signal must first fall below [DAQmx_CI_Period_ThreshVoltage](#chmtopic331) minus the hysteresis before a rising edge is detected at [DAQmx_CI_Period_ThreshVoltage](#chmtopic331). When [DAQmx_CI_Period_StartingEdge](#chmtopic338) is falling, the source signal must first rise above [DAQmx_CI_Period_ThreshVoltage](#chmtopic331) plus the hysteresis before a falling edge is detected at [DAQmx_CI_Period_ThreshVoltage](#chmtopic331).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Period Digital Filter

# **DAQmx\_CI\_Period\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Period Timebase

# **DAQmx\_CI\_Period\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Period Digital Synchronization

# **DAQmx\_CI\_Period\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_StartingEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies between which edges to measure the period of the signal.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Period Measurements Specifications

# **DAQmx\_CI\_Period\_MeasMeth**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the method to use to measure the period of the signal.|

**Valid values**

|DAQmx\_Val\_LowFreq1Ctr|10105|Use one counter that uses a constant timebase to measure the input signal.|
| :- | :- | :- |
|DAQmx\_Val\_HighFreq2Ctr|10157|Use two counters, one of which counts pulses of the signal to measure during the specified measurement time.|
|DAQmx\_Val\_LargeRng2Ctr|10205|Use one counter to divide the frequency of the input signal to create a lower-frequency signal that the second counter can more easily measure.|
|DAQmx\_Val\_DynAvg|16065|Uses one counter with configuration options to control the amount of averaging or filtering applied to the counter measurements. Set filtering options to balance measurement accuracy and noise versus latency.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Period\_EnableAveraging**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable averaging mode for Sample Clock-timed period measurements.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Period High Frequency

# **DAQmx\_CI\_Period\_MeasTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the length of time to measure the period of the signal if [DAQmx_CI_Period_MeasMeth](#chmtopic339) is DAQmx\_Val\_HighFreq2Ctr. Measurement accuracy increases with increased measurement time and with increased signal frequency. If you measure a high-frequency signal for too long, however, the count register could roll over, which results in an incorrect measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Period Large Range

# **DAQmx\_CI\_Period\_Div**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the value by which to divide the input signal if [DAQmx_CI_Period_MeasMeth](#chmtopic339) is DAQmx\_Val\_LargeRng2Ctr. The larger the divisor, the more accurate the measurement. However, too large a value could cause the count register to roll over, which results in an incorrect measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Count Edges

# Counter Count Edges Input

# **DAQmx\_CI\_CountEdges\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize waveform repetitions. Select a voltage level that occurs only once within the entire period of a waveform. You also can select a voltage that occurs only once while the voltage rises or falls.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level to apply to [DAQmx_CI_CountEdges_ThreshVoltage](#chmtopic346). When [DAQmx_CI_CountEdges_ActiveEdge](#chmtopic365) is rising, the source signal must first fall below [DAQmx_CI_CountEdges_ThreshVoltage](#chmtopic346) minus the hysteresis before a rising edge is detected at [DAQmx_CI_CountEdges_ThreshVoltage](#chmtopic346). When [DAQmx_CI_CountEdges_ActiveEdge](#chmtopic365) is falling, the source signal must first rise above [DAQmx_CI_CountEdges_ThreshVoltage](#chmtopic346) plus the hysteresis before a falling edge is detected at [DAQmx_CI_CountEdges_ThreshVoltage](#chmtopic346).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Edges Digital Filter

# **DAQmx\_CI\_CountEdges\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Edges Timebase

# **DAQmx\_CI\_CountEdges\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Edges Digital Synchronization

# **DAQmx\_CI\_CountEdges\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Count Direction

# **DAQmx\_CI\_CountEdges\_Dir**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to increment or decrement the counter on each edge.|

**Valid values**

|DAQmx\_Val\_CountUp|10128|Increment counter.|
| :- | :- | :- |
|DAQmx\_Val\_CountDown|10124|Decrement counter.|
|DAQmx\_Val\_ExtControlled|10326|The state of a digital line controls the count direction. Each counter has a default count direction terminal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Count Direction Input

# **DAQmx\_CI\_CountEdges\_DirTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source terminal of the digital signal that controls the count direction if [DAQmx_CI_CountEdges_Dir](#chmtopic353) is DAQmx\_Val\_ExtControlled.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level applied to the Count Direction terminal. When the signal is above this threshold, the counter counts up. When the signal is below this threshold, the counter counts down.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level applied to the [DAQmx_CI_CountEdges_CountDir_ThreshVoltage](#chmtopic357). The source signal must fall below [DAQmx_CI_CountEdges_CountDir_ThreshVoltage](#chmtopic357) minus the hysteresis before a change in count direction occurs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Direction Digital Filter

# **DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Direction Timebase

# **DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountDir\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Direction Digital Synchronization

# **DAQmx\_CI\_CountEdges\_CountDir\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_InitialCnt**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the starting value from which to count.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_ActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edges to increment or decrement the counter.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Count Reset

# **DAQmx\_CI\_CountEdges\_CountReset\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to reset the count on the active edge specified with [DAQmx_CI_CountEdges_CountReset_Term](#chmtopic368).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_ResetCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the value to reset the count to.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Count Reset Input

# **DAQmx\_CI\_CountEdges\_CountReset\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to reset the count.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize the counter reset event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level applied to [DAQmx_CI_CountEdges_CountReset_ThreshVoltage](#chmtopic371). When [DAQmx_CI_CountEdges_CountReset_ActiveEdge](#chmtopic378) is rising, the source signal must first fall below [DAQmx_CI_CountEdges_CountReset_ThreshVoltage](#chmtopic371) minus the hysteresis before a rising edge is detected at [DAQmx_CI_CountEdges_CountReset_ThreshVoltage](#chmtopic371). When [DAQmx_CI_CountEdges_CountReset_ActiveEdge](#chmtopic378) is falling, the source signal must first rise above [DAQmx_CI_CountEdges_CountReset_ThreshVoltage](#chmtopic371) plus the hysteresis before a falling edge is detected at [DAQmx_CI_CountEdges_CountReset_ThreshVoltage](#chmtopic371).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Reset Digital Filter

# **DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Reset Timebase

# **DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Count Reset Digital Synchronization

# **DAQmx\_CI\_CountEdges\_CountReset\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_CountReset\_ActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the signal to reset the count.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Gate

# **DAQmx\_CI\_CountEdges\_Gate\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the functionality to gate the counter input signal for a count edges measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Gate Input

# **DAQmx\_CI\_CountEdges\_Gate\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the gate terminal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the gate terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the gate input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize the counter gate signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level applied to the [DAQmx_CI_CountEdges_Gate_ThreshVoltage](#chmtopic383). When [DAQmx_CI_CountEdges_GateWhen](#chmtopic389) is High, the source signal must fall below [DAQmx_CI_CountEdges_Gate_ThreshVoltage](#chmtopic383) minus the hysteresis before the counter resumes counting. When [DAQmx_CI_CountEdges_GateWhen](#chmtopic389) is Low, the source signal must rise above [DAQmx_CI_CountEdges_Gate_ThreshVoltage](#chmtopic383) plus the hysteresis before the counter resumes counting.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Gate Digital Filter

# **DAQmx\_CI\_CountEdges\_Gate\_DigFltrEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the gate input signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_DigFltrMinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the digital filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Gate Timebase

# **DAQmx\_CI\_CountEdges\_Gate\_DigFltrTimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_Gate\_DigFltrTimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CountEdges\_GateWhen**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the counter gates input pulses while the signal is high or low.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Duty Cycle

# Counter Duty Cycle Input

# **DAQmx\_CI\_DutyCycle\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DutyCycle\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DutyCycle\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Duty Cycle Digital Filter

# **DAQmx\_CI\_DutyCycle\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DutyCycle\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the digital filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Duty Cycle Timebase

# **DAQmx\_CI\_DutyCycle\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DutyCycle\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DutyCycle\_StartingEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies which edge of the input signal to begin the duty cycle measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Position

# Counter Position Angular Encoder

# **DAQmx\_CI\_AngEncoder\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return angular position measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Degrees|10146|Degrees.|
| :- | :- | :- |
|DAQmx\_Val\_Radians|10273|Radians.|
|DAQmx\_Val\_Ticks|10304|Ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_AngEncoder\_PulsesPerRev**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of pulses the encoder generates per revolution. This value is the number of pulses on either signal A or signal B, not the total number of pulses on both signal A and signal B.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_AngEncoder\_InitialAngle**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the starting angle of the encoder. This value is in the units you specify with [DAQmx_CI_AngEncoder_Units](#chmtopic398).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Position Linear Encoder

# **DAQmx\_CI\_LinEncoder\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return linear encoder measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Meters|10219|Meters.|
| :- | :- | :- |
|DAQmx\_Val\_Inches|10379|Inches.|
|DAQmx\_Val\_Ticks|10304|Ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_LinEncoder\_DistPerPulse**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the distance to measure for each pulse the encoder generates on signal A or signal B. This value is in the units you specify with [DAQmx_CI_LinEncoder_Units](#chmtopic401).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_LinEncoder\_InitialPos**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the position of the encoder when the measurement begins. This value is in the units you specify with [DAQmx_CI_LinEncoder_Units](#chmtopic401).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_DecodingType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies how to count and interpret the pulses the encoder generates on signal A and signal B. DAQmx\_Val\_X1, DAQmx\_Val\_X2, and DAQmx\_Val\_X4 are valid for quadrature encoders only. DAQmx\_Val\_TwoPulseCounting is valid for two-pulse encoders only.|

**Valid values**

|DAQmx\_Val\_X1|10090|If signal A leads signal B, count the rising edges of signal A. If signal B leads signal A, count the falling edges of signal A.|
| :- | :- | :- |
|DAQmx\_Val\_X2|10091|Count the rising and falling edges of signal A.|
|DAQmx\_Val\_X4|10092|Count the rising and falling edges of signal A and signal B.|
|DAQmx\_Val\_TwoPulseCounting|10313|Increment the count on rising edges of signal A. Decrement the count on rising edges of signal B.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Position A Input

# **DAQmx\_CI\_Encoder\_AInputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which signal A is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_AInputTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_AInputLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input A Input Digital Filter

# **DAQmx\_CI\_Encoder\_AInput\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_AInput\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input A Input Timebase

# **DAQmx\_CI\_Encoder\_AInput\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_AInput\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input A Input Digital Synchronization

# **DAQmx\_CI\_Encoder\_AInput\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Position B Input

# **DAQmx\_CI\_Encoder\_BInputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which signal B is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_BInputTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_BInputLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input B Input Digital Filter

# **DAQmx\_CI\_Encoder\_BInput\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_BInput\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input B Input Timebase

# **DAQmx\_CI\_Encoder\_BInput\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_BInput\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input B Input Digital Synchronization

# **DAQmx\_CI\_Encoder\_BInput\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Z Input

# **DAQmx\_CI\_Encoder\_ZInputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which signal Z is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZInputTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZInputLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Z Input Digital Filter

# **DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Z Input Timebase

# **DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZInput\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Z Input Digital Synchronization

# **DAQmx\_CI\_Encoder\_ZInput\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZIndexEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to use Z indexing for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZIndexVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the value to which to reset the measurement when signal Z is high and signal A and signal B are at the states you specify with [DAQmx_CI_Encoder_ZIndexPhase](#chmtopic431). Specify this value in the units of the measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Encoder\_ZIndexPhase**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the states at which signal A and signal B must be while signal Z is high for NI-DAQmx to reset the measurement. If signal Z is never high while signal A and signal B are high, for example, you must choose a phase other than DAQmx\_Val\_AHighBHigh.|

**Valid values**

|DAQmx\_Val\_AHighBHigh|10040|Reset the measurement when signal A and signal B are high.|
| :- | :- | :- |
|DAQmx\_Val\_AHighBLow|10041|Reset the measurement when signal A is high and signal B is low.|
|DAQmx\_Val\_ALowBHigh|10042|Reset the measurement when signal A is low and signal B high.|
|DAQmx\_Val\_ALowBLow|10043|Reset the measurement when signal A and signal B are low.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Pulse Width

# **DAQmx\_CI\_PulseWidth\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return pulse width measurements.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Pulse Width Input

# **DAQmx\_CI\_PulseWidth\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_PulseWidth\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_PulseWidth\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Width Digital Filter

# **DAQmx\_CI\_PulseWidth\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_PulseWidth\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Width Timebase

# **DAQmx\_CI\_PulseWidth\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_PulseWidth\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Width Synchronization

# **DAQmx\_CI\_PulseWidth\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_PulseWidth\_StartingEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the input signal to begin each pulse width measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Timestamp

# **DAQmx\_CI\_Timestamp\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return timestamp measurements.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Timestamp\_InitialSeconds**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of seconds that elapsed since the beginning of the current year. This value is ignored if [DAQmx_CI_GPS_SyncMethod](#chmtopic444) is DAQmx\_Val\_IRIGB.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Gps

# **DAQmx\_CI\_GPS\_SyncMethod**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the method to use to synchronize the counter to a GPS receiver.|

**Valid values**

|DAQmx\_Val\_IRIGB|10070|Use the IRIG-B synchronization method. The GPS receiver sends one synchronization pulse per second, as well as information about the number of days, hours, minutes, and seconds that elapsed since the beginning of the current year.|
| :- | :- | :- |
|DAQmx\_Val\_PPS|10080|Use the PPS synchronization method. The GPS receiver sends one synchronization pulse per second, but does not send any timing information. The timestamp measurement returns the number of seconds that elapsed since the device powered up unless you set [DAQmx_CI_Timestamp_InitialSeconds](#chmtopic443).|
|DAQmx\_Val\_None|10230|Do not synchronize the counter to a GPS receiver. The timestamp measurement returns the number of seconds that elapsed since the device powered up unless you set [DAQmx_CI_Timestamp_InitialSeconds](#chmtopic443).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_GPS\_SyncSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which the GPS synchronization signal is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Velocity

# Counter Velocity Angular Encoder

# **DAQmx\_CI\_Velocity\_AngEncoder\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return angular velocity counter measurements.|

**Valid values**

|DAQmx\_Val\_RPM|16080|Revolutions per minute.|
| :- | :- | :- |
|DAQmx\_Val\_RadiansPerSecond|16081|Radians per second.|
|DAQmx\_Val\_DegreesPerSecond|16082|Degrees per second.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_AngEncoder\_PulsesPerRev**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of pulses the encoder generates per revolution. This value is the number of pulses on either signal A or signal B, not the total number of pulses on both signal A and signal B.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Velocity Linear Encoder

# **DAQmx\_CI\_Velocity\_LinEncoder\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return linear encoder velocity measurements from the channel.|

**Valid values**

|DAQmx\_Val\_MetersPerSecond|15959|Meters per second.|
| :- | :- | :- |
|DAQmx\_Val\_InchesPerSecond|15960|Inches per second.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_LinEncoder\_DistPerPulse**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the distance to measure for each pulse the encoder generates on signal A or signal B. This value is in the units you specify in CI.Velocity.LinEncoder.DistUnits.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_DecodingType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies how to count and interpret the pulses the encoder generates on signal A and signal B. X1, X2, and X4 are valid for quadrature encoders only. Two Pulse Counting is valid for two-pulse encoders only.|

**Valid values**

|DAQmx\_Val\_X1|10090|If signal A leads signal B, count the rising edges of signal A. If signal B leads signal A, count the falling edges of signal A.|
| :- | :- | :- |
|DAQmx\_Val\_X2|10091|Count the rising and falling edges of signal A.|
|DAQmx\_Val\_X4|10092|Count the rising and falling edges of signal A and signal B.|
|DAQmx\_Val\_TwoPulseCounting|10313|Increment the count on rising edges of signal A. Decrement the count on rising edges of signal B.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Velocity A Input

# **DAQmx\_CI\_Velocity\_Encoder\_AInputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which signal A is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_AInputTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_AInputLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior of the input terminal.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# A Input Digital Filter

# **DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the digital filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_AInputDigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Velocity B Input

# **DAQmx\_CI\_Velocity\_Encoder\_BInputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which signal B is connected.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_BInputTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_BInputLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior of the input terminal.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# B Input Digital Filter

# **DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the digital filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Encoder\_BInputDigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Velocity Advanced

# **DAQmx\_CI\_Velocity\_MeasTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the length of time to measure the velocity of the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Velocity\_Div**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the value by which to divide the input signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation

# **DAQmx\_CI\_TwoEdgeSep\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return two-edge separation measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation First

# Two Edge Separation First Input

# **DAQmx\_CI\_TwoEdgeSep\_FirstTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source terminal of the digital signal that starts each measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_FirstTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_FirstLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the input line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation First Digital Filter

# **DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation First Timebase

# **DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_First\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation First Synchronization

# **DAQmx\_CI\_TwoEdgeSep\_First\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_FirstEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the first signal to start each measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation Second

# Two Edge Separation Second Input

# **DAQmx\_CI\_TwoEdgeSep\_SecondTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source terminal of the digital signal that stops each measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_SecondTermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_SecondLogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation Second Digital Filter

# **DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation Second Timebase

# **DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_Second\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two Edge Separation Second Synchronization

# **DAQmx\_CI\_TwoEdgeSep\_Second\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_TwoEdgeSep\_SecondEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the second signal to stop each measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Semi-Period

# **DAQmx\_CI\_SemiPeriod\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return semi-period measurements.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Semi-Period Input

# **DAQmx\_CI\_SemiPeriod\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SemiPeriod\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SemiPeriod\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Semi-Period Digital Filter

# **DAQmx\_CI\_SemiPeriod\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SemiPeriod\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Semi-Period Timebase

# **DAQmx\_CI\_SemiPeriod\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SemiPeriod\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Semi-Period Digital Synchronization

# **DAQmx\_CI\_SemiPeriod\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SemiPeriod\_StartingEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the input signal to begin semi-period measurement. Semi-period measurements alternate between high time and low time, starting on this edge.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse

# Input Pulse Frequency

# **DAQmx\_CI\_Pulse\_Freq\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return pulse specifications in terms of frequency.|

**Valid values**

|DAQmx\_Val\_Hz|10373|Hertz.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Frequency Input

# **DAQmx\_CI\_Pulse\_Freq\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Freq\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Freq\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Frequency Digital Filter

# **DAQmx\_CI\_Pulse\_Freq\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Freq\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Frequency Timebase

# **DAQmx\_CI\_Pulse\_Freq\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Freq\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Frequency Digital Synchronization

# **DAQmx\_CI\_Pulse\_Freq\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Freq\_Start\_Edge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the input signal to begin pulse measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Time

# **DAQmx\_CI\_Pulse\_Time\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return pulse specifications in terms of high time and low time.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Time Input

# **DAQmx\_CI\_Pulse\_Time\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Time\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Time\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Time Digital Filter

# **DAQmx\_CI\_Pulse\_Time\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Time\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Time Timebase

# **DAQmx\_CI\_Pulse\_Time\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Time\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Time Digital Synchronization

# **DAQmx\_CI\_Pulse\_Time\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Time\_StartEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the input signal to begin pulse measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Input Pulse Ticks

# Counter Input Pulse Ticks Input

# **DAQmx\_CI\_Pulse\_Ticks\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Ticks\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the input terminal configuration.|

**Valid values**

|DAQmx\_Val\_Diff|10106|Differential.|
| :- | :- | :- |
|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Ticks\_LogicLvlBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic level behavior on the count reset line.|

**Valid values**

|DAQmx\_Val\_LogicLevelPullUp|16064|High logic.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Ticks Digital Filter

# **DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the signal to measure.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Ticks Timebase

# **DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Ticks\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Pulse Ticks Digital Synchronization

# **DAQmx\_CI\_Pulse\_Ticks\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Pulse\_Ticks\_StartEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the input signal to begin pulse measurement.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input General Properties

# Counter Input Timebase

# **DAQmx\_CI\_CtrTimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the timebase to use for the counter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CtrTimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in Hertz the frequency of the counter timebase. Specifying the rate of a counter timebase allows you to take measurements in terms of time or frequency rather than in ticks of the timebase. If you use an external timebase and do not specify the rate, you can take measurements only in terms of ticks of the timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CtrTimebaseActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether a timebase cycle is from rising edge to rising edge or from falling edge to falling edge.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Filter

# **DAQmx\_CI\_CtrTimebase\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CtrTimebase\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Counter Timebase

# **DAQmx\_CI\_CtrTimebase\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_CtrTimebase\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Counter Digital Synchronization

# **DAQmx\_CI\_CtrTimebase\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Configuration

# **DAQmx\_CI\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the digital threshold value in Volts for high and low input transitions. Some devices do not support this for differential channels.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Filter

# **DAQmx\_CI\_Filter\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies the corresponding filter enable/disable state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Filter\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the corresponding filter frequency (cutoff or center) of the filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Filter\_Response**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the corresponding filter response and defines the shape of the filter response.|

**Valid values**

|DAQmx\_Val\_Comb|16152|Comb filter response.|
| :- | :- | :- |
|DAQmx\_Val\_Bessel|16153|Bessel filter response.|
|DAQmx\_Val\_Brickwall|16155|Brickwall filter response.|
|DAQmx\_Val\_Butterworth|16076|Butterworth filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Filter\_Order**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the corresponding filter order and defines the slope of the filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_FilterDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the amount of time between when the input signal transitions and when the filtered sample is read by the host device. This value is in the units specified with [DAQmx_CI_FilterDelayUnits](#chmtopic539).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CI\_FilterDelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_CI_FilterDelay](#chmtopic538).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_SampleClkPeriods|10286|Sample Clock Periods.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input More

# **DAQmx\_CI\_Count**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the current value of the count register.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CI\_OutputState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the current state of the out terminal of the counter.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CI\_TCReached**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the counter rolled over. When you query this property, NI-DAQmx resets it to FALSE.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CI\_CtrTimebaseMasterTimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor for an external counter timebase. You can divide the counter timebase in order to measure slower signals without causing the count register to roll over.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SampClkOverrunBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the counter behavior when data is read but a new value was not detected during a sample clock.|

**Valid values**

|DAQmx\_Val\_RepeatedData|16062|Repeat the last sample.|
| :- | :- | :- |
|DAQmx\_Val\_SentinelValue|16063|Return the sentinel value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_SampClkOverrunSentinelVal**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the sentinel value returned when the No New Sample Behavior is set to Sentinel Value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input Advanced

# Counter Input Data Transfer And Memory

# **DAQmx\_CI\_DataXferMech**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the data transfer mode for the channel.|

**Valid values**

|DAQmx\_Val\_DMA|10054|Direct Memory Access. Data transfers take place independently from the application.|
| :- | :- | :- |
|DAQmx\_Val\_Interrupts|10204|Data transfers take place independently from the application. Using interrupts increases CPU usage because the CPU must service interrupt requests. Typically, you should use interrupts if the device is out of DMA channels.|
|DAQmx\_Val\_ProgrammedIO|10264|Data transfers take place when you call an NI-DAQmx Read function or an NI-DAQmx Write function.|
|DAQmx\_Val\_USBbulk|12590|Data transfers take place independently from the application using a USB bulk pipe.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_DataXferReqCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies under what condition to transfer data from the onboard memory of the device to the buffer.|

**Valid values**

|DAQmx\_Val\_OnBrdMemMoreThanHalfFull|10237|Transfer data from the device when more than half of the onboard memory of the device fills.|
| :- | :- | :- |
|DAQmx\_Val\_OnBrdMemNotEmpty|10241|Transfer data from the device when there is data in the onboard memory.|
|DAQmx\_Val\_OnbrdMemCustomThreshold|12577|Transfer data from the device when the number of samples specified with [DAQmx_AI_DataXferCustomThreshold](#chmtopic215) are in the device FIFO.|
|DAQmx\_Val\_WhenAcqComplete|12546|Transfer data when the acquisition is complete.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_NumPossiblyInvalidSamps**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of samples that the device might have overwritten before it could transfer them to the buffer.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CI\_DupCountPrevent**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable duplicate count prevention for the channel. Duplicate count prevention is enabled by default. Setting [DAQmx_CI_Prescaler](#chmtopic553) disables duplicate count prevention unless you explicitly enable it.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_Prescaler**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor to apply to the signal you connect to the counter source terminal. Scaled data that you read takes this setting into account. You should use a prescaler only when you connect an external signal to the counter source terminal and when that signal has a higher frequency than the fastest onboard timebase. Setting this value disables duplicate count prevention unless you explicitly set [DAQmx_CI_DupCountPrevent](#chmtopic552) to TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CI\_MaxMeasPeriod**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum period (in seconds) in which the device will recognize signals. For frequency measurements, a signal with a higher period than the one set in this property will return 0 Hz. For duty cycle, the device will return 0 or 1 depending on the state of the line during the max defined period of time. Period measurements will return NaN. Pulse width measurement will return zero.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
