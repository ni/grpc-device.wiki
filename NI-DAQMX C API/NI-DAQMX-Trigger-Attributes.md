# Trigger Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Start**](#start)
    - [**DAQmx\_StartTrig\_Type**](#DAQmx_StartTrig_Type)
    - [**DAQmx\_StartTrig\_Term**](#DAQmx_StartTrig_Term)
    - [**Digital Edge**](#start_digital_edge)
      - [**DAQmx\_DigEdge\_StartTrig\_Src**](#DAQmx_DigEdge_StartTrig_Src)
      - [**DAQmx\_DigEdge\_StartTrig\_Edge**](#DAQmx_DigEdge_StartTrig_Edge)
      - [**Digital Filter**](#start_digital_edge_digital_filter)
        - [**DAQmx\_DigEdge\_StartTrig\_DigFltr\_Enable**](#DAQmx_DigEdge_StartTrig_DigFltr_Enable)
        - [**DAQmx\_DigEdge\_StartTrig\_DigFltr\_MinPulseWidth**](#DAQmx_DigEdge_StartTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#start_digital_edge_timebase)
          - [**DAQmx\_DigEdge\_StartTrig\_DigFltr\_TimebaseSrc**](#DAQmx_DigEdge_StartTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_DigEdge\_StartTrig\_DigFltr\_TimebaseRate**](#DAQmx_DigEdge_StartTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#start_digital_edge_digital_synchronization)
        - [**DAQmx\_DigEdge\_StartTrig\_DigSync\_Enable**](#DAQmx_DigEdge_StartTrig_DigSync_Enable)
    - [**Digital Pattern**](#start_digital_pattern)
      - [**DAQmx\_DigPattern\_StartTrig\_Src**](#DAQmx_DigPattern_StartTrig_Src)
      - [**DAQmx\_DigPattern\_StartTrig\_Pattern**](#DAQmx_DigPattern_StartTrig_Pattern)
      - [**DAQmx\_DigPattern\_StartTrig\_When**](#DAQmx_DigPattern_StartTrig_When)
    - [**Analog Edge**](#start_analog_edge)
      - [**DAQmx\_AnlgEdge\_StartTrig\_Src**](#DAQmx_AnlgEdge_StartTrig_Src)
      - [**DAQmx\_AnlgEdge\_StartTrig\_Slope**](#DAQmx_AnlgEdge_StartTrig_Slope)
      - [**DAQmx\_AnlgEdge\_StartTrig\_Lvl**](#DAQmx_AnlgEdge_StartTrig_Lvl)
      - [**DAQmx\_AnlgEdge\_StartTrig\_Hyst**](#DAQmx_AnlgEdge_StartTrig_Hyst)
      - [**DAQmx\_AnlgEdge\_StartTrig\_Coupling**](#DAQmx_AnlgEdge_StartTrig_Coupling)
      - [**Digital Filter**](#start_analog_edge_digital_filter)
        - [**DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_Enable**](#DAQmx_AnlgEdge_StartTrig_DigFltr_Enable)
        - [**DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgEdge_StartTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#start_analog_edge_timebase)
          - [**DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgEdge_StartTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgEdge_StartTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#start_analog_edge_digital_synchronization)
        - [**DAQmx\_AnlgEdge\_StartTrig\_DigSync\_Enable**](#DAQmx_AnlgEdge_StartTrig_DigSync_Enable)
    - [**Analog Multiple Edge**](#start_analog_multiple_edge)
      - [**DAQmx\_AnlgMultiEdge\_StartTrig\_Srcs**](#DAQmx_AnlgMultiEdge_StartTrig_Srcs)
      - [**DAQmx\_AnlgMultiEdge\_StartTrig\_Slopes**](#DAQmx_AnlgMultiEdge_StartTrig_Slopes)
      - [**DAQmx\_AnlgMultiEdge\_StartTrig\_Lvls**](#DAQmx_AnlgMultiEdge_StartTrig_Lvls)
      - [**DAQmx\_AnlgMultiEdge\_StartTrig\_Hysts**](#DAQmx_AnlgMultiEdge_StartTrig_Hysts)
      - [**DAQmx\_AnlgMultiEdge\_StartTrig\_Couplings**](#DAQmx_AnlgMultiEdge_StartTrig_Couplings)
    - [**Analog Window**](#start_analog_window)
      - [**DAQmx\_AnlgWin\_StartTrig\_Src**](#DAQmx_AnlgWin_StartTrig_Src)
      - [**DAQmx\_AnlgWin\_StartTrig\_When**](#DAQmx_AnlgWin_StartTrig_When)
      - [**DAQmx\_AnlgWin\_StartTrig\_Top**](#DAQmx_AnlgWin_StartTrig_Top)
      - [**DAQmx\_AnlgWin\_StartTrig\_Btm**](#DAQmx_AnlgWin_StartTrig_Btm)
      - [**DAQmx\_AnlgWin\_StartTrig\_Coupling**](#DAQmx_AnlgWin_StartTrig_Coupling)
      - [**Digital Filter**](#start_analog_window_digital_filter)
        - [**DAQmx\_AnlgWin\_StartTrig\_DigFltr\_Enable**](#DAQmx_AnlgWin_StartTrig_DigFltr_Enable)
        - [**DAQmx\_AnlgWin\_StartTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgWin_StartTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#start_analog_window_timebase)
          - [**DAQmx\_AnlgWin\_StartTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgWin_StartTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_AnlgWin\_StartTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgWin_StartTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#start_analog_window_digital_synchronization)
        - [**DAQmx\_AnlgWin\_StartTrig\_DigSync\_Enable**](#DAQmx_AnlgWin_StartTrig_DigSync_Enable)
    - [**Time**](#start_time)
      - [**DAQmx\_StartTrig\_TrigWhen**](#DAQmx_StartTrig_TrigWhen)
      - [**DAQmx\_StartTrig\_Timescale**](#DAQmx_StartTrig_Timescale)
    - [**Timestamp**](#start_timestamp)
      - [**DAQmx\_StartTrig\_TimestampEnable**](#DAQmx_StartTrig_TimestampEnable)
      - [**DAQmx\_StartTrig\_TimestampTimescale**](#DAQmx_StartTrig_TimestampTimescale)
      - [**DAQmx\_StartTrig\_TimestampVal**](#DAQmx_StartTrig_TimestampVal)
    - [**More**](#start_more)
      - [**DAQmx\_StartTrig\_Delay**](#DAQmx_StartTrig_Delay)
      - [**DAQmx\_StartTrig\_DelayUnits**](#DAQmx_StartTrig_DelayUnits)
      - [**DAQmx\_StartTrig\_Retriggerable**](#DAQmx_StartTrig_Retriggerable)
      - [**DAQmx\_StartTrig\_TrigWin**](#DAQmx_StartTrig_TrigWin)
      - [**DAQmx\_StartTrig\_RetriggerWin**](#DAQmx_StartTrig_RetriggerWin)
      - [**DAQmx\_StartTrig\_MaxNumTrigsToDetect**](#DAQmx_StartTrig_MaxNumTrigsToDetect)
  - [**Reference**](#reference)
    - [**DAQmx\_RefTrig\_Type**](#DAQmx_RefTrig_Type)
    - [**DAQmx\_RefTrig\_PretrigSamples**](#DAQmx_RefTrig_PretrigSamples)
    - [**DAQmx\_RefTrig\_Term**](#DAQmx_RefTrig_Term)
    - [**Digital Edge**](#reference_digital_edge)
      - [**DAQmx\_DigEdge\_RefTrig\_Src**](#DAQmx_DigEdge_RefTrig_Src)
      - [**DAQmx\_DigEdge\_RefTrig\_Edge**](#DAQmx_DigEdge_RefTrig_Edge)
      - [**Digital Filter**](#reference_digital_edge_digital_filter)
        - [**DAQmx\_DigEdge\_RefTrig\_DigFltr\_Enable**](#DAQmx_DigEdge_RefTrig_DigFltr_Enable)
        - [**DAQmx\_DigEdge\_RefTrig\_DigFltr\_MinPulseWidth**](#DAQmx_DigEdge_RefTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#reference_digital_edge_timebase)
          - [**DAQmx\_DigEdge\_RefTrig\_DigFltr\_TimebaseSrc**](#DAQmx_DigEdge_RefTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_DigEdge\_RefTrig\_DigFltr\_TimebaseRate**](#DAQmx_DigEdge_RefTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#reference_digital_edge_digital_synchronization)
        - [**DAQmx\_DigEdge\_RefTrig\_DigSync\_Enable**](#DAQmx_DigEdge_RefTrig_DigSync_Enable)
    - [**Digital Pattern**](#reference_digital_pattern)
      - [**DAQmx\_DigPattern\_RefTrig\_Src**](#DAQmx_DigPattern_RefTrig_Src)
      - [**DAQmx\_DigPattern\_RefTrig\_Pattern**](#DAQmx_DigPattern_RefTrig_Pattern)
      - [**DAQmx\_DigPattern\_RefTrig\_When**](#DAQmx_DigPattern_RefTrig_When)
    - [**Analog Edge**](#reference_analog_edge)
      - [**DAQmx\_AnlgEdge\_RefTrig\_Src**](#DAQmx_AnlgEdge_RefTrig_Src)
      - [**DAQmx\_AnlgEdge\_RefTrig\_Slope**](#DAQmx_AnlgEdge_RefTrig_Slope)
      - [**DAQmx\_AnlgEdge\_RefTrig\_Lvl**](#DAQmx_AnlgEdge_RefTrig_Lvl)
      - [**DAQmx\_AnlgEdge\_RefTrig\_Hyst**](#DAQmx_AnlgEdge_RefTrig_Hyst)
      - [**DAQmx\_AnlgEdge\_RefTrig\_Coupling**](#DAQmx_AnlgEdge_RefTrig_Coupling)
      - [**Digital Filter**](#reference_analog_edge_digital_filter)
        - [**DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_Enable**](#DAQmx_AnlgEdge_RefTrig_DigFltr_Enable)
        - [**DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgEdge_RefTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#reference_analog_edge_timebase)
          - [**DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgEdge_RefTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgEdge_RefTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#reference_analog_edge_digital_synchronization)
        - [**DAQmx\_AnlgEdge\_RefTrig\_DigSync\_Enable**](#DAQmx_AnlgEdge_RefTrig_DigSync_Enable)
    - [**Analog Multiple Edge**](#reference_analog_multiple_edge)
      - [**DAQmx\_AnlgMultiEdge\_RefTrig\_Srcs**](#DAQmx_AnlgMultiEdge_RefTrig_Srcs)
      - [**DAQmx\_AnlgMultiEdge\_RefTrig\_Slopes**](#DAQmx_AnlgMultiEdge_RefTrig_Slopes)
      - [**DAQmx\_AnlgMultiEdge\_RefTrig\_Lvls**](#DAQmx_AnlgMultiEdge_RefTrig_Lvls)
      - [**DAQmx\_AnlgMultiEdge\_RefTrig\_Hysts**](#DAQmx_AnlgMultiEdge_RefTrig_Hysts)
      - [**DAQmx\_AnlgMultiEdge\_RefTrig\_Couplings**](#DAQmx_AnlgMultiEdge_RefTrig_Couplings)
    - [**Analog Window**](#reference_analog_window)
      - [**DAQmx\_AnlgWin\_RefTrig\_Src**](#DAQmx_AnlgWin_RefTrig_Src)
      - [**DAQmx\_AnlgWin\_RefTrig\_When**](#DAQmx_AnlgWin_RefTrig_When)
      - [**DAQmx\_AnlgWin\_RefTrig\_Top**](#DAQmx_AnlgWin_RefTrig_Top)
      - [**DAQmx\_AnlgWin\_RefTrig\_Btm**](#DAQmx_AnlgWin_RefTrig_Btm)
      - [**DAQmx\_AnlgWin\_RefTrig\_Coupling**](#DAQmx_AnlgWin_RefTrig_Coupling)
      - [**Digital Filter**](#reference_analog_window_digital_filter)
        - [**DAQmx\_AnlgWin\_RefTrig\_DigFltr\_Enable**](#DAQmx_AnlgWin_RefTrig_DigFltr_Enable)
        - [**DAQmx\_AnlgWin\_RefTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgWin_RefTrig_DigFltr_MinPulseWidth)
        - [**Timebase**](#reference_analog_window_timebase)
          - [**DAQmx\_AnlgWin\_RefTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgWin_RefTrig_DigFltr_TimebaseSrc)
          - [**DAQmx\_AnlgWin\_RefTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgWin_RefTrig_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#reference_analog_window_digital_synchronization)
        - [**DAQmx\_AnlgWin\_RefTrig\_DigSync\_Enable**](#DAQmx_AnlgWin_RefTrig_DigSync_Enable)
    - [**Auto Trigger**](#auto_trigger)
      - [**DAQmx\_RefTrig\_AutoTrigEnable**](#DAQmx_RefTrig_AutoTrigEnable)
    - [**DAQmx\_RefTrig\_AutoTriggered**](#DAQmx_RefTrig_AutoTriggered)
    - [**Timestamp**](#reference_timestamp)
      - [**DAQmx\_RefTrig\_TimestampEnable**](#DAQmx_RefTrig_TimestampEnable)
      - [**DAQmx\_RefTrig\_TimestampTimescale**](#DAQmx_RefTrig_TimestampTimescale)
      - [**DAQmx\_RefTrig\_TimestampVal**](#DAQmx_RefTrig_TimestampVal)
    - [**More**](#reference_more)
      - [**DAQmx\_RefTrig\_Delay**](#DAQmx_RefTrig_Delay)
      - [**DAQmx\_RefTrig\_Retriggerable**](#DAQmx_RefTrig_Retriggerable)
      - [**DAQmx\_RefTrig\_TrigWin**](#DAQmx_RefTrig_TrigWin)
      - [**DAQmx\_RefTrig\_RetriggerWin**](#DAQmx_RefTrig_RetriggerWin)
      - [**DAQmx\_RefTrig\_MaxNumTrigsToDetect**](#DAQmx_RefTrig_MaxNumTrigsToDetect)
  - [**More**](#more)
    - [**Handshake**](#handshake)
      - [**DAQmx\_HshkTrig\_Type**](#DAQmx_HshkTrig_Type)
      - [**Interlocked**](#interlocked)
        - [**DAQmx\_Interlocked\_HshkTrig\_Src**](#DAQmx_Interlocked_HshkTrig_Src)
        - [**DAQmx\_Interlocked\_HshkTrig\_AssertedLvl**](#DAQmx_Interlocked_HshkTrig_AssertedLvl)
    - [**Pause**](#pause)
      - [**DAQmx\_PauseTrig\_Type**](#DAQmx_PauseTrig_Type)
      - [**DAQmx\_PauseTrig\_Term**](#DAQmx_PauseTrig_Term)
      - [**Analog Level**](#analog_level)
        - [**DAQmx\_AnlgLvl\_PauseTrig\_Src**](#DAQmx_AnlgLvl_PauseTrig_Src)
        - [**DAQmx\_AnlgLvl\_PauseTrig\_When**](#DAQmx_AnlgLvl_PauseTrig_When)
        - [**DAQmx\_AnlgLvl\_PauseTrig\_Lvl**](#DAQmx_AnlgLvl_PauseTrig_Lvl)
        - [**DAQmx\_AnlgLvl\_PauseTrig\_Hyst**](#DAQmx_AnlgLvl_PauseTrig_Hyst)
        - [**DAQmx\_AnlgLvl\_PauseTrig\_Coupling**](#DAQmx_AnlgLvl_PauseTrig_Coupling)
        - [**Digital Filter**](#pause_analog_level_digital_filter)
          - [**DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_Enable**](#DAQmx_AnlgLvl_PauseTrig_DigFltr_Enable)
          - [**DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgLvl_PauseTrig_DigFltr_MinPulseWidth)
          - [**Timebase**](#pause_analog_level_timebase)
            - [**DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgLvl_PauseTrig_DigFltr_TimebaseSrc)
            - [**DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgLvl_PauseTrig_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#pause_analog_level_digital_synchronization)
          - [**DAQmx\_AnlgLvl\_PauseTrig\_DigSync\_Enable**](#DAQmx_AnlgLvl_PauseTrig_DigSync_Enable)
      - [**Analog Window**](#analog_window)
        - [**DAQmx\_AnlgWin\_PauseTrig\_Src**](#DAQmx_AnlgWin_PauseTrig_Src)
        - [**DAQmx\_AnlgWin\_PauseTrig\_When**](#DAQmx_AnlgWin_PauseTrig_When)
        - [**DAQmx\_AnlgWin\_PauseTrig\_Top**](#DAQmx_AnlgWin_PauseTrig_Top)
        - [**DAQmx\_AnlgWin\_PauseTrig\_Btm**](#DAQmx_AnlgWin_PauseTrig_Btm)
        - [**DAQmx\_AnlgWin\_PauseTrig\_Coupling**](#DAQmx_AnlgWin_PauseTrig_Coupling)
        - [**Digital Filter**](#pause_analog_window_digital_filter)
          - [**DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_Enable**](#DAQmx_AnlgWin_PauseTrig_DigFltr_Enable)
          - [**DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_MinPulseWidth**](#DAQmx_AnlgWin_PauseTrig_DigFltr_MinPulseWidth)
          - [**Timebase**](#pause_analog_window_timebase)
            - [**DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_TimebaseSrc**](#DAQmx_AnlgWin_PauseTrig_DigFltr_TimebaseSrc)
            - [**DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_TimebaseRate**](#DAQmx_AnlgWin_PauseTrig_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#pause_analog_window_digital_synchronization)
          - [**DAQmx\_AnlgWin\_PauseTrig\_DigSync\_Enable**](#DAQmx_AnlgWin_PauseTrig_DigSync_Enable)
      - [**Digital Level**](#digital_level)
        - [**DAQmx\_DigLvl\_PauseTrig\_Src**](#DAQmx_DigLvl_PauseTrig_Src)
        - [**DAQmx\_DigLvl\_PauseTrig\_When**](#DAQmx_DigLvl_PauseTrig_When)
        - [**Digital Filter**](#pause_digital_level_digital_filter)
          - [**DAQmx\_DigLvl\_PauseTrig\_DigFltr\_Enable**](#DAQmx_DigLvl_PauseTrig_DigFltr_Enable)
          - [**DAQmx\_DigLvl\_PauseTrig\_DigFltr\_MinPulseWidth**](#DAQmx_DigLvl_PauseTrig_DigFltr_MinPulseWidth)
          - [**Timebase**](#pause_digital_level_timebase)
            - [**DAQmx\_DigLvl\_PauseTrig\_DigFltr\_TimebaseSrc**](#DAQmx_DigLvl_PauseTrig_DigFltr_TimebaseSrc)
            - [**DAQmx\_DigLvl\_PauseTrig\_DigFltr\_TimebaseRate**](#DAQmx_DigLvl_PauseTrig_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#pause_digital_level_digital_synchronization)
          - [**DAQmx\_DigLvl\_PauseTrig\_DigSync\_Enable**](#DAQmx_DigLvl_PauseTrig_DigSync_Enable)
      - [**Digital Pattern**](#pause_digital_pattern)
        - [**DAQmx\_DigPattern\_PauseTrig\_Src**](#DAQmx_DigPattern_PauseTrig_Src)
        - [**DAQmx\_DigPattern\_PauseTrig\_Pattern**](#DAQmx_DigPattern_PauseTrig_Pattern)
        - [**DAQmx\_DigPattern\_PauseTrig\_When**](#DAQmx_DigPattern_PauseTrig_When)
    - [**Arm Start**](#arm_start)
      - [**DAQmx\_ArmStartTrig\_Type**](#DAQmx_ArmStartTrig_Type)
      - [**DAQmx\_ArmStart\_Term**](#DAQmx_ArmStart_Term)
      - [**Digital Edge**](#arm_start_digital_edge)
        - [**DAQmx\_DigEdge\_ArmStartTrig\_Src**](#DAQmx_DigEdge_ArmStartTrig_Src)
        - [**DAQmx\_DigEdge\_ArmStartTrig\_Edge**](#DAQmx_DigEdge_ArmStartTrig_Edge)
        - [**Digital Filter**](#arm_start_digital_edge_digital_filter)
          - [**DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_Enable**](#DAQmx_DigEdge_ArmStartTrig_DigFltr_Enable)
          - [**DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_MinPulseWidth**](#DAQmx_DigEdge_ArmStartTrig_DigFltr_MinPulseWidth)
          - [**Timebase**](#arm_start_digital_edge_timebase)
            - [**DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_TimebaseSrc**](#DAQmx_DigEdge_ArmStartTrig_DigFltr_TimebaseSrc)
            - [**DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_TimebaseRate**](#DAQmx_DigEdge_ArmStartTrig_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#arm_start_digital_edge_digital_synchronization)
          - [**DAQmx\_DigEdge\_ArmStartTrig\_DigSync\_Enable**](#DAQmx_DigEdge_ArmStartTrig_DigSync_Enable)
      - [**Time**](#arm_start_time)
        - [**DAQmx\_ArmStartTrig\_TrigWhen**](#DAQmx_ArmStartTrig_TrigWhen)
        - [**DAQmx\_ArmStartTrig\_Timescale**](#DAQmx_ArmStartTrig_Timescale)
      - [**Timestamp**](#arm_start_timestamp)
        - [**DAQmx\_ArmStartTrig\_TimestampEnable**](#DAQmx_ArmStartTrig_TimestampEnable)
        - [**DAQmx\_ArmStartTrig\_TimestampTimescale**](#DAQmx_ArmStartTrig_TimestampTimescale)
        - [**DAQmx\_ArmStartTrig\_TimestampVal**](#DAQmx_ArmStartTrig_TimestampVal)
  - [**Advanced**](#advanced)
    - [**DAQmx\_Trigger\_SyncType**](#DAQmx_Trigger_SyncType)
# Start

# **DAQmx\_StartTrig\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of trigger to use to start a task.|

**Valid values**

|DAQmx\_Val\_AnlgEdge|10099|Trigger when an analog signal signal crosses a threshold.|
| :- | :- | :- |
|DAQmx\_Val\_AnlgMultiEdge|16108|Trigger when any of the configured analog signals cross their respective thresholds.|
|DAQmx\_Val\_DigEdge|10150|Trigger on the rising or falling edge of a digital signal.|
|DAQmx\_Val\_DigPattern|10398|Trigger when digital physical channels match a digital pattern.|
|DAQmx\_Val\_AnlgWin|10103|Trigger when an analog signal enters or leaves a range of values. The range is in the units of the measurement.|
|DAQmx\_Val\_Time|15996|Trigger when a specified time is reached.|
|DAQmx\_Val\_None|10230|Disable triggering for the task.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Start Trigger terminal for the task. This property does not return the name of the trigger source terminal.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Start Digital Edge

# **DAQmx\_DigEdge\_StartTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a terminal where there is a digital signal to use as the source of the Start Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_StartTrig\_Edge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of a digital pulse to start acquiring or generating samples.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Digital Edge Digital Filter

# **DAQmx\_DigEdge\_StartTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the trigger signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_StartTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Digital Edge Timebase

# **DAQmx\_DigEdge\_StartTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_StartTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Digital Edge Digital Synchronization

# **DAQmx\_DigEdge\_StartTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device. If you set this property to TRUE, the device does not recognize and act upon the trigger until the next pulse of the internal timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Digital Pattern

# **DAQmx\_DigPattern\_StartTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the physical channels to use for pattern matching. The order of the physical channels determines the order of the pattern. If a port is included, the order of the physical channels within the port is in ascending order.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_StartTrig\_Pattern**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the digital pattern that must be met for the Start Trigger to occur.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_StartTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the Start Trigger occurs when the physical channels specified with [DAQmx_DigPattern_StartTrig_Src](#chmtopic973) match or differ from the digital pattern specified with [DAQmx_DigPattern_StartTrig_Pattern](#chmtopic974).|

**Valid values**

|DAQmx\_Val\_PatternMatches|10254|Trigger when the physical channels match the specified pattern.|
| :- | :- | :- |
|DAQmx\_Val\_PatternDoesNotMatch|10253|Trigger when the physical channels do not match the specified pattern.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Edge

# **DAQmx\_AnlgEdge\_StartTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the Start Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_Slope**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which slope of the trigger signal to start acquiring or generating samples.|

**Valid values**

|DAQmx\_Val\_RisingSlope|10280|Trigger on the rising slope of the signal.|
| :- | :- | :- |
|DAQmx\_Val\_FallingSlope|10171|Trigger on the falling slope of the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_Lvl**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies at what threshold in the units of the measurement or generation to start acquiring or generating samples. Use [DAQmx_AnlgEdge_StartTrig_Slope](#chmtopic977) to specify on which slope to trigger on this threshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level in the units of the measurement or generation. If [DAQmx_AnlgEdge_StartTrig_Slope](#chmtopic977) is DAQmx\_Val\_RisingSlope, the trigger does not deassert until the source signal passes below [DAQmx_AnlgEdge_StartTrig_Lvl](#chmtopic978) minus the hysteresis. If [DAQmx_AnlgEdge_StartTrig_Slope](#chmtopic977) is DAQmx\_Val\_FallingSlope, the trigger does not deassert until the source signal passes above [DAQmx_AnlgEdge_StartTrig_Lvl](#chmtopic978) plus the hysteresis. Hysteresis is always enabled. Set this property to a non-zero value to use hysteresis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the trigger if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Edge Digital Filter

# **DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay above or below the trigger level for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the hysteresis window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Edge Timebase

# **DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_StartTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Edge Digital Synchronization

# **DAQmx\_AnlgEdge\_StartTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Multiple Edge

# **DAQmx\_AnlgMultiEdge\_StartTrig\_Srcs**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a list and/or range of analog sources that are going to be used for Analog triggering. Each source corresponds to an element in each of the Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_StartTrig\_Slopes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Specifies an array of slopes on which to trigger task to start generating or acquiring samples. Each element of the array corresponds to a source in Start.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

**Valid values**

|DAQmx\_Val\_RisingSlope|10280|Trigger on the rising slope of the signal.|
| :- | :- | :- |
|DAQmx\_Val\_FallingSlope|10171|Trigger on the falling slope of the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_StartTrig\_Lvls**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of thresholds in the units of the measurement or generation to start acquiring or generating samples. Each element of the array corresponds to a source in Start.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_StartTrig\_Hysts**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of hysteresis levels in the units of the measurement or generation. If the corresponding element of Start.AnlgMultiEdge.Slopes is Rising, the trigger does not deassert until the source signal passes below the corresponding element of Start.AnlgMultiEdge.Lvls minus the hysteresis. If Start.AnlgEdge.Slope is Falling, the trigger does not deassert until the source signal passes above Start.AnlgEdge.Lvl plus the hysteresis. Hysteresis is always enabled. Set this property to a non-zero value to use hysteresis. Each element of the array corresponds to a source in Start.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_StartTrig\_Couplings**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Specifies an array that describes the couplings for the corresponding source signal of the trigger if the source is a terminal rather than a virtual channel. Each element of the array corresponds to a source in Start.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Window

# **DAQmx\_AnlgWin\_StartTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the Start Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the task starts acquiring or generating samples when the signal enters or leaves the window you specify with [DAQmx_AnlgWin_StartTrig_Btm](#chmtopic994) and [DAQmx_AnlgWin_StartTrig_Top](#chmtopic993).|

**Valid values**

|DAQmx\_Val\_EnteringWin|10163|Trigger when the signal enters the window.|
| :- | :- | :- |
|DAQmx\_Val\_LeavingWin|10208|Trigger when the signal leaves the window.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_Top**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the window. Specify this value in the units of the measurement or generation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_Btm**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the window. Specify this value in the units of the measurement or generation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the trigger if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Window Digital Filter

# **DAQmx\_AnlgWin\_StartTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay within the trigger window for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Window Timebase

# **DAQmx\_AnlgWin\_StartTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_StartTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Analog Window Digital Synchronization

# **DAQmx\_AnlgWin\_StartTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Time

# **DAQmx\_StartTrig\_TrigWhen**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Specifies when to trigger the start trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_Timescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the timescale to be used for timestamps used in a time trigger.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Start Timestamp

# **DAQmx\_StartTrig\_TimestampEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the start trigger timestamp is enabled. If the timestamp is enabled but no resources are available, an error will be returned at run time.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_TimestampTimescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the start trigger timestamp timescale.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_TimestampVal**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Indicates the start trigger timestamp value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Start More

# **DAQmx\_StartTrig\_Delay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies an amount of time to wait after the Start Trigger is received before acquiring or generating the first sample. This value is in the units you specify with [DAQmx_StartTrig_DelayUnits](#chmtopic1007).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_DelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_StartTrig_Delay](#chmtopic1006).|

**Valid values**

|DAQmx\_Val\_SampClkPeriods|10286|Complete periods of the Sample Clock.|
| :- | :- | :- |
|DAQmx\_Val\_Seconds|10364|Seconds.|
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_Retriggerable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether a finite task resets and waits for another Start Trigger after the task completes. When you set this property to TRUE, the device performs a finite acquisition or generation each time the Start Trigger occurs until the task stops. The device ignores a trigger if it is in the process of acquiring or generating signals.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_TrigWin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the period of time in seconds after the task starts during which the device may trigger. Once the window has expired, the device stops detecting triggers, and the task will finish after the device finishes acquiring post-trigger samples for any triggers detected. If no triggers are detected during the entire period, then no data will be returned. Ensure the period of time specified covers the entire time span desired for trigger detection to avoid missed triggers. Specifying a Trigger Window of -1 causes the window to be infinite.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_RetriggerWin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the period of time in seconds after each trigger during which the device may trigger. Once the window has expired, the device stops detecting triggers, and the task will finish after the device finishes acquiring post-trigger samples that it already started. Ensure the period of time specified covers the entire time span desired for retrigger detection to avoid missed triggers. Specifying a Retrigger Window of -1 causes the window to be infinite.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_StartTrig\_MaxNumTrigsToDetect**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of times the task will detect a start trigger during the task. The number of times a trigger is detected and acted upon by the module may be less than the specified amount if the task stops early because of trigger/retrigger window expiration. Specifying the Maximum Number of Triggers to Detect to be 0 causes the driver to automatically set this value to the maximum possible number of triggers detectable by the device and configuration combination. Note: The number of detected triggers may be less than number of trigger events occurring, because the devices were unable to respond to the trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference

# **DAQmx\_RefTrig\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of trigger to use to mark a reference point for the measurement.|

**Valid values**

|DAQmx\_Val\_AnlgEdge|10099|Trigger when an analog signal signal crosses a threshold.|
| :- | :- | :- |
|DAQmx\_Val\_AnlgMultiEdge|16108|Trigger when any of the configured analog signals cross their respective thresholds.|
|DAQmx\_Val\_DigEdge|10150|Trigger on the rising or falling edge of a digital signal.|
|DAQmx\_Val\_DigPattern|10398|Trigger when digital physical channels match a digital pattern.|
|DAQmx\_Val\_AnlgWin|10103|Trigger when an analog signal enters or leaves a range of values. The range is in the units of the measurement.|
|DAQmx\_Val\_Time|15996|Trigger when a specified time is reached.|
|DAQmx\_Val\_None|10230|Disable triggering for the task.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_PretrigSamples**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the minimum number of pretrigger samples to acquire from each channel before recognizing the reference trigger. Post-trigger samples per channel are equal to [DAQmx_SampQuant_SampPerChan](#chmtopic901) minus the number of pretrigger samples per channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Reference Trigger terminal for the task. This property does not return the name of the trigger source terminal.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Reference Digital Edge

# **DAQmx\_DigEdge\_RefTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a terminal where there is a digital signal to use as the source of the Reference Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_RefTrig\_Edge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on what edge of a digital pulse the Reference Trigger occurs.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Digital Edge Digital Filter

# **DAQmx\_DigEdge\_RefTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the trigger signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_RefTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Digital Edge Timebase

# **DAQmx\_DigEdge\_RefTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_RefTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Digital Edge Digital Synchronization

# **DAQmx\_DigEdge\_RefTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Digital Pattern

# **DAQmx\_DigPattern\_RefTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the physical channels to use for pattern matching. The order of the physical channels determines the order of the pattern. If a port is included, the order of the physical channels within the port is in ascending order.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_RefTrig\_Pattern**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the digital pattern that must be met for the Reference Trigger to occur.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_RefTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the Reference Trigger occurs when the physical channels specified with [DAQmx_DigPattern_RefTrig_Src](#chmtopic1022) match or differ from the digital pattern specified with [DAQmx_DigPattern_RefTrig_Pattern](#chmtopic1023).|

**Valid values**

|DAQmx\_Val\_PatternMatches|10254|Trigger when the physical channels match the specified pattern.|
| :- | :- | :- |
|DAQmx\_Val\_PatternDoesNotMatch|10253|Trigger when the physical channels do not match the specified pattern.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Edge

# **DAQmx\_AnlgEdge\_RefTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the Reference Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_Slope**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which slope of the source signal the Reference Trigger occurs.|

**Valid values**

|DAQmx\_Val\_RisingSlope|10280|Trigger on the rising slope of the signal.|
| :- | :- | :- |
|DAQmx\_Val\_FallingSlope|10171|Trigger on the falling slope of the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_Lvl**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in the units of the measurement the threshold at which the Reference Trigger occurs. Use [DAQmx_AnlgEdge_RefTrig_Slope](#chmtopic1026) to specify on which slope to trigger at this threshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level in the units of the measurement. If [DAQmx_AnlgEdge_RefTrig_Slope](#chmtopic1026) is DAQmx\_Val\_RisingSlope, the trigger does not deassert until the source signal passes below [DAQmx_AnlgEdge_RefTrig_Lvl](#chmtopic1027) minus the hysteresis. If [DAQmx_AnlgEdge_RefTrig_Slope](#chmtopic1026) is DAQmx\_Val\_FallingSlope, the trigger does not deassert until the source signal passes above [DAQmx_AnlgEdge_RefTrig_Lvl](#chmtopic1027) plus the hysteresis. Hysteresis is always enabled. Set this property to a non-zero value to use hysteresis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the trigger if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Edge Digital Filter

# **DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay above or below the trigger level for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the hysteresis window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width thefilter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Edge Timebase

# **DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgEdge\_RefTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Edge Digital Synchronization

# **DAQmx\_AnlgEdge\_RefTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Multiple Edge

# **DAQmx\_AnlgMultiEdge\_RefTrig\_Srcs**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a List and/or range of analog sources that are going to be used for Analog triggering. Each source corresponds to an element in each of the Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_RefTrig\_Slopes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Specifies an array of slopes on which to trigger task to start generating or acquiring samples. Each element of the array corresponds to a source in Ref.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

**Valid values**

|DAQmx\_Val\_RisingSlope|10280|Trigger on the rising slope of the signal.|
| :- | :- | :- |
|DAQmx\_Val\_FallingSlope|10171|Trigger on the falling slope of the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_RefTrig\_Lvls**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of thresholds in the units of the measurement or generation to start acquiring or generating samples. Each element of the array corresponds to a source in Ref.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_RefTrig\_Hysts**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of hysteresis levels in the units of the measurement or generation. If the corresponding element of Ref.AnlgMultiEdge.Slopes is Rising, the trigger does not deassert until the source signal passes below the corresponding element of Ref.AnlgMultiEdge.Lvls minus the hysteresis. If Ref.AnlgEdge.Slope is Falling, the trigger does not deassert until the source signal passes above Ref.AnlgEdge.Lvl plus the hysteresis. Hysteresis is always enabled. Set this property to a non-zero value to use hysteresis. Each element of the array corresponds to a source in Ref.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgMultiEdge\_RefTrig\_Couplings**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Specifies an array that describes the couplings for the corresponding source signal of the trigger if the source is a terminal rather than a virtual channel. Each element of the array corresponds to a source in Ref.AnlgMultiEdge.Srcs and an element in each of the other Analog Multi Edge property arrays, if they are not empty.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Window

# **DAQmx\_AnlgWin\_RefTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the Reference Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the Reference Trigger occurs when the source signal enters the window or when it leaves the window. Use [DAQmx_AnlgWin_RefTrig_Btm](#chmtopic1043) and [DAQmx_AnlgWin_RefTrig_Top](#chmtopic1042) to specify the window.|

**Valid values**

|DAQmx\_Val\_EnteringWin|10163|Trigger when the signal enters the window.|
| :- | :- | :- |
|DAQmx\_Val\_LeavingWin|10208|Trigger when the signal leaves the window.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_Top**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the window. Specify this value in the units of the measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_Btm**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the window. Specify this value in the units of the measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the trigger if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Window Digital Filter

# **DAQmx\_AnlgWin\_RefTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay within the trigger window for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Window Timebase

# **DAQmx\_AnlgWin\_RefTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_RefTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Reference Analog Window Digital Synchronization

# **DAQmx\_AnlgWin\_RefTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Auto Trigger

# **DAQmx\_RefTrig\_AutoTrigEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to send a software trigger to the device when a hardware trigger is no longer active in order to prevent a timeout.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_AutoTriggered**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether a completed acquisition was triggered by the auto trigger. If an acquisition has not completed after the task starts, this property returns FALSE. This property is only applicable when [DAQmx_RefTrig_AutoTrigEnable](#chmtopic1050) is TRUE.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Reference Timestamp

# **DAQmx\_RefTrig\_TimestampEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the reference trigger timestamp is enabled. If the timestamp is enabled but no resources are available, an error will be returned at run time.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_TimestampTimescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the reference trigger timestamp timescale.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_TimestampVal**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Indicates the reference trigger timestamp value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Reference More

# **DAQmx\_RefTrig\_Delay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the time to wait after the device receives the Reference Trigger before switching from pretrigger to posttrigger samples.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_Retriggerable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether a finite task resets, acquires pretrigger samples, and waits for another Reference Trigger after the task completes. When you set this property to TRUE, the device will acquire post-trigger samples, reset, and acquire pretrigger samples each time the Reference Trigger occurs until the task stops. The device ignores a trigger if it is in the process of acquiring signals.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_TrigWin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the duration in seconds after the task starts during which the device may trigger. Once the window has passed, the device stops detecting triggers, and the task will stop after the device finishes acquiring post-trigger samples that it already started. If no triggers are detected during the entire period, then no data will be returned. Specifying a Trigger Window of -1 causes the window to be infinite.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_RetriggerWin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the duration in seconds after each trigger during which the device may trigger. Once the window has passed, the device stops detecting triggers, and the task will stop after the device finishes acquiring post-trigger samples that it already started. Specifying a Retrigger Window of -1 causes the window to be infinite.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_RefTrig\_MaxNumTrigsToDetect**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of times the task will detect a reference trigger during the task. The number of times a trigger is detected and acted upon by the module may be less than the specified amount if the task stops early because of trigger/retrigger window expiration. Specifying the Maximum Number of Triggers to Detect to be 0 causes the driver to automatically set this value to the maximum possible number of triggers detectable by the device and configuration combination. Note: The number of detected triggers may be less than number of trigger events occurring, because the devices were unable to respond to the trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# More

# Handshake

# **DAQmx\_HshkTrig\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of Handshake Trigger to use.|

**Valid values**

|DAQmx\_Val\_Interlocked|12549|Use the Handshake Trigger as a control signal for asynchronous handshaking, such as 8255 handshaking.|
| :- | :- | :- |
|DAQmx\_Val\_None|10230|Start the measurement or generation immediately when you start the task.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Interlocked

# **DAQmx\_Interlocked\_HshkTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source terminal of the Handshake Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_Interlocked\_HshkTrig\_AssertedLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the asserted level of the Handshake Trigger.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause

# **DAQmx\_PauseTrig\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of trigger to use to pause a task.|

**Valid values**

|DAQmx\_Val\_AnlgLvl|10101|Pause the measurement or generation while an analog signal is above or below a level.|
| :- | :- | :- |
|DAQmx\_Val\_AnlgWin|10103|Pause the measurement or generation while an analog signal is either inside or outside of a range of values.|
|DAQmx\_Val\_DigLvl|10152|Pause the measurement or generation while a digital signal is at either a high or low state.|
|DAQmx\_Val\_DigPattern|10398|Pause the measurement or generation while digital physical channels either match or do not match a digital pattern.|
|DAQmx\_Val\_None|10230|Do not pause the measurement or generation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_PauseTrig\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Pause Trigger terminal for the task. This property does not return the name of the trigger source terminal.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Analog Level

# **DAQmx\_AnlgLvl\_PauseTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the task pauses above or below the threshold you specify with [DAQmx_AnlgLvl_PauseTrig_Lvl](#chmtopic1071).|

**Valid values**

|DAQmx\_Val\_AboveLvl|10093|Pause the measurement or generation while the signal is above the threshold.|
| :- | :- | :- |
|DAQmx\_Val\_BelowLvl|10107|Pause the measurement or generation while the signal is below the threshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_Lvl**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the threshold at which to pause the task. Specify this value in the units of the measurement or generation. Use [DAQmx_AnlgLvl_PauseTrig_When](#chmtopic1070) to specify whether the task pauses above or below this threshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a hysteresis level in the units of the measurement or generation. If [DAQmx_AnlgLvl_PauseTrig_When](#chmtopic1070) is DAQmx\_Val\_AboveLvl, the trigger does not deassert until the source signal passes below [DAQmx_AnlgLvl_PauseTrig_Lvl](#chmtopic1071) minus the hysteresis. If [DAQmx_AnlgLvl_PauseTrig_When](#chmtopic1070) is DAQmx\_Val\_BelowLvl, the trigger does not deassert until the source signal passes above [DAQmx_AnlgLvl_PauseTrig_Lvl](#chmtopic1071) plus the hysteresis. Hysteresis is always enabled. Set this property to a non-zero value to use hysteresis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the trigger if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Level Digital Filter

# **DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay above or below the trigger level for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the hysteresis window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Level Timebase

# **DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgLvl\_PauseTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Level Digital Synchronization

# **DAQmx\_AnlgLvl\_PauseTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Analog Window

# **DAQmx\_AnlgWin\_PauseTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a virtual channel or terminal where there is an analog signal to use as the source of the trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the task pauses while the trigger signal is inside or outside the window you specify with [DAQmx_AnlgWin_PauseTrig_Btm](#chmtopic1082) and [DAQmx_AnlgWin_PauseTrig_Top](#chmtopic1081).|

**Valid values**

|DAQmx\_Val\_InsideWin|10199|Pause the measurement or generation while the trigger is inside the window.|
| :- | :- | :- |
|DAQmx\_Val\_OutsideWin|10251|Pause the measurement or generation while the signal is outside the window.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_Top**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the window. Specify this value in the units of the measurement or generation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_Btm**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the window. Specify this value in the units of the measurement or generation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the source signal of the terminal if the source is a terminal rather than a virtual channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Alternating Current.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Direct Current.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Window Digital Filter

# **DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the digital output of the analog triggering circuitry (the Analog Comparison Event). When enabled, the analog signal must stay within the trigger window for the minimum pulse width before being recognized. Use filtering for noisy trigger signals that transition in and out of the window rapidly.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Window Timebase

# **DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_AnlgWin\_PauseTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Analog Window Digital Synchronization

# **DAQmx\_AnlgWin\_PauseTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Digital Level

# **DAQmx\_DigLvl\_PauseTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a terminal where there is a digital signal to use as the source of the Pause Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigLvl\_PauseTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the task pauses while the signal is high or low.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Digital Level Digital Filter

# **DAQmx\_DigLvl\_PauseTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the trigger signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigLvl\_PauseTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Digital Level Timebase

# **DAQmx\_DigLvl\_PauseTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigLvl\_PauseTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Digital Level Digital Synchronization

# **DAQmx\_DigLvl\_PauseTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Pause Digital Pattern

# **DAQmx\_DigPattern\_PauseTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the physical channels to use for pattern matching. The order of the physical channels determines the order of the pattern. If a port is included, the lines within the port are in ascending order.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_PauseTrig\_Pattern**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the digital pattern that must be met for the Pause Trigger to occur.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigPattern\_PauseTrig\_When**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if the Pause Trigger occurs when the physical channels specified with [DAQmx_DigPattern_PauseTrig_Src](#chmtopic1096) match or differ from the digital pattern specified with [DAQmx_DigPattern_PauseTrig_Pattern](#chmtopic1097).|

**Valid values**

|DAQmx\_Val\_PatternMatches|10254|Trigger when the physical channels match the specified pattern.|
| :- | :- | :- |
|DAQmx\_Val\_PatternDoesNotMatch|10253|Trigger when the physical channels do not match the specified pattern.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start

# **DAQmx\_ArmStartTrig\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of trigger to use to arm the task for a Start Trigger. If you configure an Arm Start Trigger, the task does not respond to a Start Trigger until the device receives the Arm Start Trigger.|

**Valid values**

|DAQmx\_Val\_DigEdge|10150|Trigger on a rising or falling edge of a digital signal.|
| :- | :- | :- |
|DAQmx\_Val\_Time|15996|Trigger when a specified time is reached.|
|DAQmx\_Val\_None|10230|Disable the trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_ArmStart\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Arm Start Trigger terminal for the task. This property does not return the name of the trigger source terminal.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Arm Start Digital Edge

# **DAQmx\_DigEdge\_ArmStartTrig\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a terminal where there is a digital signal to use as the source of the Arm Start Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_ArmStartTrig\_Edge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of a digital signal to arm the task for a Start Trigger.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start Digital Edge Digital Filter

# **DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start Digital Edge Timebase

# **DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_DigEdge\_ArmStartTrig\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start Digital Edge Digital Synchronization

# **DAQmx\_DigEdge\_ArmStartTrig\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start Time

# **DAQmx\_ArmStartTrig\_TrigWhen**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Specifies when to trigger the arm start trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_ArmStartTrig\_Timescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the timescale to be used for timestamps used in an arm start time trigger.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# Arm Start Timestamp

# **DAQmx\_ArmStartTrig\_TimestampEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the arm start trigger timestamp is enabled. If the timestamp is enabled but no resources are available, an error will be returned at run time.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_ArmStartTrig\_TimestampTimescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the arm start trigger timestamp timescale.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
# **DAQmx\_ArmStartTrig\_TimestampVal**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Indicates the arm start trigger timestamp value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTrigAttribute
# Advanced

# **DAQmx\_Trigger\_SyncType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the role of the device in a synchronized system. Setting this value to DAQmx\_Val\_Master or DAQmx\_Val\_Slave enables trigger skew correction. If you enable trigger skew correction, set this property to DAQmx\_Val\_Master on only one device, and set this property to DAQmx\_Val\_Slave on the other devices.|

**Valid values**

|DAQmx\_Val\_None|10230|Disables trigger skew correction.|
| :- | :- | :- |
|DAQmx\_Val\_Master|15888|Device is the source for shared clocks and triggers.|
|DAQmx\_Val\_Slave|15889|Device uses clocks and triggers from the master device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTrigAttribute
`  `DAQmxSetTrigAttribute
`  `DAQmxResetTrigAttribute
