# Channel Attributes - Analog Input

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_AI\_Max**](#DAQmx_AI_Max)
  - [**DAQmx\_AI\_Min**](#DAQmx_AI_Min)
  - [**DAQmx\_AI\_CustomScaleName**](#DAQmx_AI_CustomScaleName)
  - [**DAQmx\_AI\_MeasType**](#DAQmx_AI_MeasType)
  - [**Voltage**](#input_voltage)
    - [**DAQmx\_AI\_Voltage\_Units**](#DAQmx_AI_Voltage_Units)
    - [**DAQmx\_AI\_Voltage\_dBRef**](#DAQmx_AI_Voltage_dBRef)
    - [**AC RMS Voltage**](#ac_rms_voltage)
      - [**DAQmx\_AI\_Voltage\_ACRMS\_Units**](#DAQmx_AI_Voltage_ACRMS_Units)
  - [**Temperature**](#temperature)
    - [**DAQmx\_AI\_Temp\_Units**](#DAQmx_AI_Temp_Units)
    - [**Thermocouple**](#thermocouple)
      - [**DAQmx\_AI\_Thrmcpl\_Type**](#DAQmx_AI_Thrmcpl_Type)
      - [**DAQmx\_AI\_Thrmcpl\_ScaleType**](#DAQmx_AI_Thrmcpl_ScaleType)
      - [**DAQmx\_AI\_Thrmcpl\_CJCSrc**](#DAQmx_AI_Thrmcpl_CJCSrc)
      - [**DAQmx\_AI\_Thrmcpl\_CJCVal**](#DAQmx_AI_Thrmcpl_CJCVal)
      - [**DAQmx\_AI\_Thrmcpl\_CJCChan**](#DAQmx_AI_Thrmcpl_CJCChan)
    - [**RTD**](#rtd)
      - [**DAQmx\_AI\_RTD\_Type**](#DAQmx_AI_RTD_Type)
      - [**DAQmx\_AI\_RTD\_R0**](#DAQmx_AI_RTD_R0)
      - [**Custom**](#custom)
        - [**DAQmx\_AI\_RTD\_A**](#DAQmx_AI_RTD_A)
        - [**DAQmx\_AI\_RTD\_B**](#DAQmx_AI_RTD_B)
        - [**DAQmx\_AI\_RTD\_C**](#DAQmx_AI_RTD_C)
    - [**Thermistor**](#thermistor)
      - [**DAQmx\_AI\_Thrmstr\_A**](#DAQmx_AI_Thrmstr_A)
      - [**DAQmx\_AI\_Thrmstr\_B**](#DAQmx_AI_Thrmstr_B)
      - [**DAQmx\_AI\_Thrmstr\_C**](#DAQmx_AI_Thrmstr_C)
      - [**DAQmx\_AI\_Thrmstr\_R1**](#DAQmx_AI_Thrmstr_R1)
    - [**Advanced**](#temperature_advanced)
      - [**DAQmx\_AI\_ForceReadFromChan**](#DAQmx_AI_ForceReadFromChan)
  - [**Current**](#input_current)
    - [**DAQmx\_AI\_Current\_Units**](#DAQmx_AI_Current_Units)
    - [**AC RMS Current**](#ac_rms_current)
      - [**DAQmx\_AI\_Current\_ACRMS\_Units**](#DAQmx_AI_Current_ACRMS_Units)
  - [**Strain**](#strain)
    - [**DAQmx\_AI\_Strain\_Units**](#DAQmx_AI_Strain_Units)
    - [**DAQmx\_AI\_StrainGage\_ForceReadFromChan**](#DAQmx_AI_StrainGage_ForceReadFromChan)
    - [**Strain Gage**](#strain_gage)
      - [**DAQmx\_AI\_StrainGage\_GageFactor**](#DAQmx_AI_StrainGage_GageFactor)
      - [**DAQmx\_AI\_StrainGage\_PoissonRatio**](#DAQmx_AI_StrainGage_PoissonRatio)
      - [**DAQmx\_AI\_StrainGage\_Cfg**](#DAQmx_AI_StrainGage_Cfg)
  - [**Rosette Strain Gage**](#rosette_strain_gage)
    - [**DAQmx\_AI\_RosetteStrainGage\_RosetteType**](#DAQmx_AI_RosetteStrainGage_RosetteType)
    - [**DAQmx\_AI\_RosetteStrainGage\_Orientation**](#DAQmx_AI_RosetteStrainGage_Orientation)
    - [**DAQmx\_AI\_RosetteStrainGage\_StrainChans**](#DAQmx_AI_RosetteStrainGage_StrainChans)
    - [**DAQmx\_AI\_RosetteStrainGage\_RosetteMeasType**](#DAQmx_AI_RosetteStrainGage_RosetteMeasType)
  - [**Resistance**](#resistance)
    - [**DAQmx\_AI\_Resistance\_Units**](#DAQmx_AI_Resistance_Units)
  - [**Frequency**](#analog_input_frequency)
    - [**DAQmx\_AI\_Freq\_Units**](#DAQmx_AI_Freq_Units)
    - [**Voltage**](#frequency_voltage)
      - [**DAQmx\_AI\_Freq\_ThreshVoltage**](#DAQmx_AI_Freq_ThreshVoltage)
      - [**DAQmx\_AI\_Freq\_Hyst**](#DAQmx_AI_Freq_Hyst)
  - [**Position**](#analog_position)
    - [**LVDT**](#lvdt)
      - [**DAQmx\_AI\_LVDT\_Units**](#DAQmx_AI_LVDT_Units)
      - [**DAQmx\_AI\_LVDT\_Sensitivity**](#DAQmx_AI_LVDT_Sensitivity)
      - [**DAQmx\_AI\_LVDT\_SensitivityUnits**](#DAQmx_AI_LVDT_SensitivityUnits)
    - [**RVDT**](#rvdt)
      - [**DAQmx\_AI\_RVDT\_Units**](#DAQmx_AI_RVDT_Units)
      - [**DAQmx\_AI\_RVDT\_Sensitivity**](#DAQmx_AI_RVDT_Sensitivity)
      - [**DAQmx\_AI\_RVDT\_SensitivityUnits**](#DAQmx_AI_RVDT_SensitivityUnits)
    - [**Eddy Current Proximity Probe**](#eddy_current_proximity_probe)
      - [**DAQmx\_AI\_EddyCurrentProxProbe\_Units**](#DAQmx_AI_EddyCurrentProxProbe_Units)
      - [**DAQmx\_AI\_EddyCurrentProxProbe\_Sensitivity**](#DAQmx_AI_EddyCurrentProxProbe_Sensitivity)
      - [**DAQmx\_AI\_EddyCurrentProxProbe\_SensitivityUnits**](#DAQmx_AI_EddyCurrentProxProbe_SensitivityUnits)
  - [**Sound Pressure**](#sound_pressure)
    - [**DAQmx\_AI\_SoundPressure\_MaxSoundPressureLvl**](#DAQmx_AI_SoundPressure_MaxSoundPressureLvl)
    - [**DAQmx\_AI\_SoundPressure\_Units**](#DAQmx_AI_SoundPressure_Units)
    - [**DAQmx\_AI\_SoundPressure\_dBRef**](#DAQmx_AI_SoundPressure_dBRef)
    - [**Microphone**](#microphone)
      - [**DAQmx\_AI\_Microphone\_Sensitivity**](#DAQmx_AI_Microphone_Sensitivity)
  - [**Acceleration**](#acceleration)
    - [**DAQmx\_AI\_Accel\_Units**](#DAQmx_AI_Accel_Units)
    - [**DAQmx\_AI\_Accel\_dBRef**](#DAQmx_AI_Accel_dBRef)
    - [**4 Wire Dc Voltage**](#4_wire_dc_voltage)
      - [**DAQmx\_AI\_Accel\_4WireDCVoltage\_Sensitivity**](#DAQmx_AI_Accel_4WireDCVoltage_Sensitivity)
      - [**DAQmx\_AI\_Accel\_4WireDCVoltage\_SensitivityUnits**](#DAQmx_AI_Accel_4WireDCVoltage_SensitivityUnits)
    - [**Accelerometer**](#accelerometer)
      - [**DAQmx\_AI\_Accel\_Sensitivity**](#DAQmx_AI_Accel_Sensitivity)
      - [**DAQmx\_AI\_Accel\_SensitivityUnits**](#DAQmx_AI_Accel_SensitivityUnits)
    - [**Charge**](#acceleration_charge)
      - [**DAQmx\_AI\_Accel\_Charge\_Sensitivity**](#DAQmx_AI_Accel_Charge_Sensitivity)
      - [**DAQmx\_AI\_Accel\_Charge\_SensitivityUnits**](#DAQmx_AI_Accel_Charge_SensitivityUnits)
  - [**Velocity**](#analog_velocity)
    - [**DAQmx\_AI\_Velocity\_Units**](#DAQmx_AI_Velocity_Units)
    - [**IEPE Sensor**](#velocity_iepe_sensor)
      - [**DAQmx\_AI\_Velocity\_IEPESensor\_dBRef**](#DAQmx_AI_Velocity_IEPESensor_dBRef)
      - [**DAQmx\_AI\_Velocity\_IEPESensor\_Sensitivity**](#DAQmx_AI_Velocity_IEPESensor_Sensitivity)
      - [**DAQmx\_AI\_Velocity\_IEPESensor\_SensitivityUnits**](#DAQmx_AI_Velocity_IEPESensor_SensitivityUnits)
  - [**Force**](#force)
    - [**DAQmx\_AI\_Force\_Units**](#DAQmx_AI_Force_Units)
    - [**IEPE Sensor**](#force_iepe_sensor)
      - [**DAQmx\_AI\_Force\_IEPESensor\_Sensitivity**](#DAQmx_AI_Force_IEPESensor_Sensitivity)
      - [**DAQmx\_AI\_Force\_IEPESensor\_SensitivityUnits**](#DAQmx_AI_Force_IEPESensor_SensitivityUnits)
  - [**Pressure**](#pressure)
    - [**DAQmx\_AI\_Pressure\_Units**](#DAQmx_AI_Pressure_Units)
  - [**Torque**](#torque)
    - [**DAQmx\_AI\_Torque\_Units**](#DAQmx_AI_Torque_Units)
  - [**Bridge**](#bridge)
    - [**DAQmx\_AI\_Bridge\_Units**](#DAQmx_AI_Bridge_Units)
    - [**Scaling Parameters**](#scaling_parameters)
      - [**DAQmx\_AI\_Bridge\_ElectricalUnits**](#DAQmx_AI_Bridge_ElectricalUnits)
      - [**DAQmx\_AI\_Bridge\_PhysicalUnits**](#DAQmx_AI_Bridge_PhysicalUnits)
      - [**DAQmx\_AI\_Bridge\_ScaleType**](#DAQmx_AI_Bridge_ScaleType)
      - [**Two-Point Linear**](#two-point_linear)
        - [**First**](#two-point_linear_first)
          - [**DAQmx\_AI\_Bridge\_TwoPointLin\_First\_ElectricalVal**](#DAQmx_AI_Bridge_TwoPointLin_First_ElectricalVal)
          - [**DAQmx\_AI\_Bridge\_TwoPointLin\_First\_PhysicalVal**](#DAQmx_AI_Bridge_TwoPointLin_First_PhysicalVal)
        - [**Second**](#two-point_linear_second)
          - [**DAQmx\_AI\_Bridge\_TwoPointLin\_Second\_ElectricalVal**](#DAQmx_AI_Bridge_TwoPointLin_Second_ElectricalVal)
          - [**DAQmx\_AI\_Bridge\_TwoPointLin\_Second\_PhysicalVal**](#DAQmx_AI_Bridge_TwoPointLin_Second_PhysicalVal)
      - [**Bridge Table**](#bridge_table)
        - [**DAQmx\_AI\_Bridge\_Table\_ElectricalVals**](#DAQmx_AI_Bridge_Table_ElectricalVals)
        - [**DAQmx\_AI\_Bridge\_Table\_PhysicalVals**](#DAQmx_AI_Bridge_Table_PhysicalVals)
      - [**Bridge Polynomial**](#bridge_polynomial)
        - [**DAQmx\_AI\_Bridge\_Poly\_ForwardCoeff**](#DAQmx_AI_Bridge_Poly_ForwardCoeff)
        - [**DAQmx\_AI\_Bridge\_Poly\_ReverseCoeff**](#DAQmx_AI_Bridge_Poly_ReverseCoeff)
  - [**Charge**](#charge)
    - [**DAQmx\_AI\_Charge\_Units**](#DAQmx_AI_Charge_Units)
  - [**TEDS**](#teds)
    - [**DAQmx\_AI\_Is\_TEDS**](#DAQmx_AI_Is_TEDS)
    - [**DAQmx\_AI\_TEDS\_Units**](#DAQmx_AI_TEDS_Units)
  - [**General Properties**](#analog_input_general_properties)
    - [**Input Configuration**](#analog_input_configuration)
      - [**DAQmx\_AI\_Coupling**](#DAQmx_AI_Coupling)
      - [**DAQmx\_AI\_Impedance**](#DAQmx_AI_Impedance)
      - [**DAQmx\_AI\_TermCfg**](#DAQmx_AI_TermCfg)
      - [**DAQmx\_AI\_InputSrc**](#DAQmx_AI_InputSrc)
    - [**Signal Conditioning**](#signal_conditioning)
      - [**DAQmx\_AI\_ResistanceCfg**](#DAQmx_AI_ResistanceCfg)
      - [**DAQmx\_AI\_LeadWireResistance**](#DAQmx_AI_LeadWireResistance)
      - [**Bridge**](#signal_conditioning_bridge)
        - [**DAQmx\_AI\_Bridge\_Cfg**](#DAQmx_AI_Bridge_Cfg)
        - [**DAQmx\_AI\_Bridge\_NomResistance**](#DAQmx_AI_Bridge_NomResistance)
        - [**DAQmx\_AI\_Bridge\_InitialVoltage**](#DAQmx_AI_Bridge_InitialVoltage)
        - [**DAQmx\_AI\_Bridge\_InitialRatio**](#DAQmx_AI_Bridge_InitialRatio)
        - [**Shunt Cal**](#shunt_cal)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_Enable**](#DAQmx_AI_Bridge_ShuntCal_Enable)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_Select**](#DAQmx_AI_Bridge_ShuntCal_Select)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalASrc**](#DAQmx_AI_Bridge_ShuntCal_ShuntCalASrc)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_GainAdjust**](#DAQmx_AI_Bridge_ShuntCal_GainAdjust)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalAResistance**](#DAQmx_AI_Bridge_ShuntCal_ShuntCalAResistance)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalAActualResistance**](#DAQmx_AI_Bridge_ShuntCal_ShuntCalAActualResistance)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalBResistance**](#DAQmx_AI_Bridge_ShuntCal_ShuntCalBResistance)
          - [**DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalBActualResistance**](#DAQmx_AI_Bridge_ShuntCal_ShuntCalBActualResistance)
        - [**Balance**](#balance)
          - [**DAQmx\_AI\_Bridge\_Balance\_CoarsePot**](#DAQmx_AI_Bridge_Balance_CoarsePot)
          - [**DAQmx\_AI\_Bridge\_Balance\_FinePot**](#DAQmx_AI_Bridge_Balance_FinePot)
      - [**Current Shunt Resistor**](#current_shunt_resistor)
        - [**DAQmx\_AI\_CurrentShunt\_Loc**](#DAQmx_AI_CurrentShunt_Loc)
        - [**DAQmx\_AI\_CurrentShunt\_Resistance**](#DAQmx_AI_CurrentShunt_Resistance)
      - [**Excitation**](#excitation)
        - [**DAQmx\_AI\_Excit\_Sense**](#DAQmx_AI_Excit_Sense)
        - [**DAQmx\_AI\_Excit\_Src**](#DAQmx_AI_Excit_Src)
        - [**DAQmx\_AI\_Excit\_Val**](#DAQmx_AI_Excit_Val)
        - [**Advanced**](#excitation_advanced)
          - [**DAQmx\_AI\_Excit\_UseForScaling**](#DAQmx_AI_Excit_UseForScaling)
          - [**DAQmx\_AI\_Excit\_UseMultiplexed**](#DAQmx_AI_Excit_UseMultiplexed)
          - [**DAQmx\_AI\_Excit\_ActualVal**](#DAQmx_AI_Excit_ActualVal)
          - [**DAQmx\_AI\_Excit\_DCorAC**](#DAQmx_AI_Excit_DCorAC)
          - [**DAQmx\_AI\_Excit\_VoltageOrCurrent**](#DAQmx_AI_Excit_VoltageOrCurrent)
          - [**DAQmx\_AI\_Excit\_IdleOutputBehavior**](#DAQmx_AI_Excit_IdleOutputBehavior)
        - [**AC Excitation**](#ac_excitation)
          - [**DAQmx\_AI\_ACExcit\_Freq**](#DAQmx_AI_ACExcit_Freq)
          - [**DAQmx\_AI\_ACExcit\_SyncEnable**](#DAQmx_AI_ACExcit_SyncEnable)
          - [**DAQmx\_AI\_ACExcit\_WireMode**](#DAQmx_AI_ACExcit_WireMode)
      - [**Sensor Power**](#sensor_power)
        - [**DAQmx\_AI\_SensorPower\_Voltage**](#DAQmx_AI_SensorPower_Voltage)
        - [**DAQmx\_AI\_SensorPower\_Cfg**](#DAQmx_AI_SensorPower_Cfg)
        - [**DAQmx\_AI\_SensorPower\_Type**](#DAQmx_AI_SensorPower_Type)
      - [**Thermocouple**](#signal_conditioning_thermocouple)
        - [**DAQmx\_AI\_OpenThrmcplDetectEnable**](#DAQmx_AI_OpenThrmcplDetectEnable)
        - [**DAQmx\_AI\_Thrmcpl\_LeadOffsetVoltage**](#DAQmx_AI_Thrmcpl_LeadOffsetVoltage)
      - [**DAQmx\_AI\_Atten**](#DAQmx_AI_Atten)
      - [**DAQmx\_AI\_ProbeAtten**](#DAQmx_AI_ProbeAtten)
    - [**Filter**](#lowpass_filter)
      - [**Analog Filter**](#analog_filter)
        - [**Analog Lowpass**](#analog_lowpass)
          - [**DAQmx\_AI\_Lowpass\_Enable**](#DAQmx_AI_Lowpass_Enable)
          - [**DAQmx\_AI\_Lowpass\_CutoffFreq**](#DAQmx_AI_Lowpass_CutoffFreq)
          - [**Advanced**](#lowpass_advanced)
            - [**Switched Capacitor**](#switched_capacitor)
              - [**DAQmx\_AI\_Lowpass\_SwitchCap\_ClkSrc**](#DAQmx_AI_Lowpass_SwitchCap_ClkSrc)
              - [**DAQmx\_AI\_Lowpass\_SwitchCap\_ExtClkFreq**](#DAQmx_AI_Lowpass_SwitchCap_ExtClkFreq)
              - [**DAQmx\_AI\_Lowpass\_SwitchCap\_ExtClkDiv**](#DAQmx_AI_Lowpass_SwitchCap_ExtClkDiv)
              - [**DAQmx\_AI\_Lowpass\_SwitchCap\_OutClkDiv**](#DAQmx_AI_Lowpass_SwitchCap_OutClkDiv)
      - [**Digital Filter**](#analog_input_digital_filter)
        - [**DAQmx\_AI\_DigFltr\_Enable**](#DAQmx_AI_DigFltr_Enable)
        - [**DAQmx\_AI\_DigFltr\_Type**](#DAQmx_AI_DigFltr_Type)
        - [**DAQmx\_AI\_DigFltr\_Response**](#DAQmx_AI_DigFltr_Response)
        - [**DAQmx\_AI\_DigFltr\_Order**](#DAQmx_AI_DigFltr_Order)
        - [**Digital Lowpass**](#digital_lowpass)
          - [**DAQmx\_AI\_DigFltr\_Lowpass\_CutoffFreq**](#DAQmx_AI_DigFltr_Lowpass_CutoffFreq)
        - [**Highpass**](#highpass)
          - [**DAQmx\_AI\_DigFltr\_Highpass\_CutoffFreq**](#DAQmx_AI_DigFltr_Highpass_CutoffFreq)
        - [**Bandpass**](#bandpass)
          - [**DAQmx\_AI\_DigFltr\_Bandpass\_CenterFreq**](#DAQmx_AI_DigFltr_Bandpass_CenterFreq)
          - [**DAQmx\_AI\_DigFltr\_Bandpass\_Width**](#DAQmx_AI_DigFltr_Bandpass_Width)
        - [**Notch**](#notch)
          - [**DAQmx\_AI\_DigFltr\_Notch\_CenterFreq**](#DAQmx_AI_DigFltr_Notch_CenterFreq)
          - [**DAQmx\_AI\_DigFltr\_Notch\_Width**](#DAQmx_AI_DigFltr_Notch_Width)
        - [**Advanced**](#digital_filter_advanced)
          - [**DAQmx\_AI\_DigFltr\_Coeff**](#DAQmx_AI_DigFltr_Coeff)
      - [**DAQmx\_AI\_Filter\_Enable**](#DAQmx_AI_Filter_Enable)
      - [**DAQmx\_AI\_Filter\_Freq**](#DAQmx_AI_Filter_Freq)
      - [**DAQmx\_AI\_Filter\_Response**](#DAQmx_AI_Filter_Response)
      - [**DAQmx\_AI\_Filter\_Order**](#DAQmx_AI_Filter_Order)
      - [**DAQmx\_AI\_FilterDelay**](#DAQmx_AI_FilterDelay)
      - [**DAQmx\_AI\_FilterDelayUnits**](#DAQmx_AI_FilterDelayUnits)
      - [**DAQmx\_AI\_RemoveFilterDelay**](#DAQmx_AI_RemoveFilterDelay)
      - [**DAQmx\_AI\_FilterDelayAdjustment**](#DAQmx_AI_FilterDelayAdjustment)
      - [**DAQmx\_AI\_AveragingWinSize**](#DAQmx_AI_AveragingWinSize)
    - [**Digitizer/ADC**](#digitizer/adc)
      - [**DAQmx\_AI\_ResolutionUnits**](#DAQmx_AI_ResolutionUnits)
      - [**DAQmx\_AI\_Resolution**](#DAQmx_AI_Resolution)
      - [**DAQmx\_AI\_RawSampSize**](#DAQmx_AI_RawSampSize)
      - [**DAQmx\_AI\_RawSampJustification**](#DAQmx_AI_RawSampJustification)
      - [**DAQmx\_AI\_ADCTimingMode**](#DAQmx_AI_ADCTimingMode)
      - [**DAQmx\_AI\_ADCCustomTimingMode**](#DAQmx_AI_ADCCustomTimingMode)
      - [**Dither**](#dither)
        - [**DAQmx\_AI\_Dither\_Enable**](#DAQmx_AI_Dither_Enable)
    - [**Channel Calibration**](#channel_calibration)
      - [**DAQmx\_AI\_ChanCal\_HasValidCalInfo**](#DAQmx_AI_ChanCal_HasValidCalInfo)
      - [**DAQmx\_AI\_ChanCal\_EnableCal**](#DAQmx_AI_ChanCal_EnableCal)
      - [**DAQmx\_AI\_ChanCal\_ApplyCalIfExp**](#DAQmx_AI_ChanCal_ApplyCalIfExp)
      - [**Calibration Scaling Parameters**](#calibration_scaling_parameters)
        - [**DAQmx\_AI\_ChanCal\_ScaleType**](#DAQmx_AI_ChanCal_ScaleType)
        - [**Table**](#table)
          - [**DAQmx\_AI\_ChanCal\_Table\_PreScaledVals**](#DAQmx_AI_ChanCal_Table_PreScaledVals)
          - [**DAQmx\_AI\_ChanCal\_Table\_ScaledVals**](#DAQmx_AI_ChanCal_Table_ScaledVals)
        - [**Polynomial**](#polynomial)
          - [**DAQmx\_AI\_ChanCal\_Poly\_ForwardCoeff**](#DAQmx_AI_ChanCal_Poly_ForwardCoeff)
          - [**DAQmx\_AI\_ChanCal\_Poly\_ReverseCoeff**](#DAQmx_AI_ChanCal_Poly_ReverseCoeff)
      - [**DAQmx\_AI\_ChanCal\_OperatorName**](#DAQmx_AI_ChanCal_OperatorName)
      - [**DAQmx\_AI\_ChanCal\_Desc**](#DAQmx_AI_ChanCal_Desc)
      - [**Verification**](#verification)
        - [**DAQmx\_AI\_ChanCal\_Verif\_RefVals**](#DAQmx_AI_ChanCal_Verif_RefVals)
        - [**DAQmx\_AI\_ChanCal\_Verif\_AcqVals**](#DAQmx_AI_ChanCal_Verif_AcqVals)
    - [**Advanced**](#general_advanced)
      - [**Range**](#advanced_range)
        - [**DAQmx\_AI\_Rng\_High**](#DAQmx_AI_Rng_High)
        - [**DAQmx\_AI\_Rng\_Low**](#DAQmx_AI_Rng_Low)
      - [**DAQmx\_AI\_DCOffset**](#DAQmx_AI_DCOffset)
      - [**DAQmx\_AI\_Gain**](#DAQmx_AI_Gain)
      - [**DAQmx\_AI\_SampAndHold\_Enable**](#DAQmx_AI_SampAndHold_Enable)
      - [**High Accuracy Settings**](#high_accuracy_settings)
        - [**DAQmx\_AI\_AutoZeroMode**](#DAQmx_AI_AutoZeroMode)
        - [**Chop**](#chop)
          - [**DAQmx\_AI\_ChopEnable**](#DAQmx_AI_ChopEnable)
      - [**Data Transfer And Memory**](#analog_input_data_transfer_and_memory)
        - [**DAQmx\_AI\_DataXferMaxRate**](#DAQmx_AI_DataXferMaxRate)
        - [**DAQmx\_AI\_DataXferMech**](#DAQmx_AI_DataXferMech)
        - [**DAQmx\_AI\_DataXferReqCond**](#DAQmx_AI_DataXferReqCond)
        - [**DAQmx\_AI\_DataXferCustomThreshold**](#DAQmx_AI_DataXferCustomThreshold)
        - [**DAQmx\_AI\_UsbXferReqSize**](#DAQmx_AI_UsbXferReqSize)
        - [**DAQmx\_AI\_UsbXferReqCount**](#DAQmx_AI_UsbXferReqCount)
        - [**DAQmx\_AI\_MemMapEnable**](#DAQmx_AI_MemMapEnable)
        - [**Compression**](#compression)
          - [**DAQmx\_AI\_RawDataCompressionType**](#DAQmx_AI_RawDataCompressionType)
          - [**Lossy Lsb Removal**](#lossy_lsb_removal)
            - [**DAQmx\_AI\_LossyLSBRemoval\_CompressedSampSize**](#DAQmx_AI_LossyLSBRemoval_CompressedSampSize)
      - [**Device Scaling Coefficients**](#input_device_scaling_coefficients)
        - [**DAQmx\_AI\_DevScalingCoeff**](#DAQmx_AI_DevScalingCoeff)
      - [**DAQmx\_AI\_EnhancedAliasRejectionEnable**](#DAQmx_AI_EnhancedAliasRejectionEnable)
      - [**DAQmx\_AI\_OpenChanDetectEnable**](#DAQmx_AI_OpenChanDetectEnable)
      - [**Input Limits Fault Detection**](#input_limits_fault_detection)
        - [**DAQmx\_AI\_InputLimitsFaultDetect\_UpperLimit**](#DAQmx_AI_InputLimitsFaultDetect_UpperLimit)
        - [**DAQmx\_AI\_InputLimitsFaultDetect\_LowerLimit**](#DAQmx_AI_InputLimitsFaultDetect_LowerLimit)
        - [**DAQmx\_AI\_InputLimitsFaultDetectEnable**](#DAQmx_AI_InputLimitsFaultDetectEnable)
      - [**Power Supply Fault Detection**](#power_supply_fault_detection)
        - [**DAQmx\_AI\_PowerSupplyFaultDetectEnable**](#DAQmx_AI_PowerSupplyFaultDetectEnable)
      - [**Overcurrent Detection**](#overcurrent_detection)
        - [**DAQmx\_AI\_OvercurrentDetectEnable**](#DAQmx_AI_OvercurrentDetectEnable)

# **DAQmx\_AI\_Max**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum value you expect to measure. This value is in the units you specify with a units property. When you query this property, it returns the coerced maximum value that the device can measure with the current settings.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Min**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the minimum value you expect to measure. This value is in the units you specify with a units property. When you query this property, it returns the coerced minimum value that the device can measure with the current settings.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_CustomScaleName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a custom scale for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_MeasType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the measurement to take with the analog input channel and in some cases, such as for temperature measurements, the sensor to use.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage measurement.|
| :- | :- | :- |
|DAQmx\_Val\_VoltageRMS|10350|Voltage RMS measurement.|
|DAQmx\_Val\_Current|10134|Current measurement.|
|DAQmx\_Val\_CurrentRMS|10351|Current RMS measurement.|
|DAQmx\_Val\_Voltage\_CustomWithExcitation|10323|Voltage measurement with an excitation source. You can use this measurement type for custom sensors that require excitation, but you must use a custom scale to scale the measured voltage.|
|DAQmx\_Val\_Bridge|15908|Measure voltage ratios from a Wheatstone bridge.|
|DAQmx\_Val\_Freq\_Voltage|10181|Frequency measurement using a frequency to voltage converter.|
|DAQmx\_Val\_Resistance|10278|Resistance measurement.|
|DAQmx\_Val\_Temp\_TC|10303|Temperature measurement using a thermocouple.|
|DAQmx\_Val\_Temp\_Thrmstr|10302|Temperature measurement using a thermistor.|
|DAQmx\_Val\_Temp\_RTD|10301|Temperature measurement using an RTD.|
|DAQmx\_Val\_Temp\_BuiltInSensor|10311|Temperature measurement using a built-in sensor on a terminal block or device. On SCXI modules, for example, this could be the CJC sensor.|
|DAQmx\_Val\_Strain\_Gage|10300|Strain measurement.|
|DAQmx\_Val\_Rosette\_Strain\_Gage|15980|Strain measurement using a rosette strain gage.|
|DAQmx\_Val\_Position\_LVDT|10352|Position measurement using an LVDT.|
|DAQmx\_Val\_Position\_RVDT|10353|Position measurement using an RVDT.|
|DAQmx\_Val\_Position\_EddyCurrentProximityProbe|14835|Position measurement using an eddy current proximity probe.|
|DAQmx\_Val\_Accelerometer|10356|Acceleration measurement using an accelerometer.|
|DAQmx\_Val\_Acceleration\_Charge|16104|Acceleration measurement using a charge-based sensor.|
|DAQmx\_Val\_Acceleration\_4WireDCVoltage|16106|Acceleration measurement using a 4 wire DC voltage based sensor.|
|DAQmx\_Val\_Velocity\_IEPESensor|15966|Velocity measurement using an IEPE Sensor.|
|DAQmx\_Val\_Force\_Bridge|15899|Force measurement using a bridge-based sensor.|
|DAQmx\_Val\_Force\_IEPESensor|15895|Force measurement using an IEPE Sensor.|
|DAQmx\_Val\_Pressure\_Bridge|15902|Pressure measurement using a bridge-based sensor.|
|DAQmx\_Val\_SoundPressure\_Microphone|10354|Sound pressure measurement using a microphone.|
|DAQmx\_Val\_Torque\_Bridge|15905|Torque measurement using a bridge-based sensor.|
|DAQmx\_Val\_TEDS\_Sensor|12531|Measurement type defined by TEDS.|
|DAQmx\_Val\_Charge|16105|Charge measurement.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Input Voltage

# **DAQmx\_AI\_Voltage\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return voltage measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Volts|10348|Volts.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Voltage\_dBRef**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the decibel reference level in the units of the channel. When you read samples as a waveform, the decibel reference level is included in the waveform attributes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# AC RMS Voltage

# **DAQmx\_AI\_Voltage\_ACRMS\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return voltage RMS measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Volts|10348|Volts.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Temperature

# **DAQmx\_AI\_Temp\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return temperature measurements from the channel.|

**Valid values**

|DAQmx\_Val\_DegC|10143|Degrees Celsius.|
| :- | :- | :- |
|DAQmx\_Val\_DegF|10144|Degrees Fahrenheit.|
|DAQmx\_Val\_Kelvins|10325|Kelvins.|
|DAQmx\_Val\_DegR|10145|Degrees Rankine.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Thermocouple

# **DAQmx\_AI\_Thrmcpl\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of thermocouple connected to the channel. Thermocouple types differ in composition and measurement range.|

**Valid values**

|DAQmx\_Val\_J\_Type\_TC|10072|J-type thermocouple.|
| :- | :- | :- |
|DAQmx\_Val\_K\_Type\_TC|10073|K-type thermocouple.|
|DAQmx\_Val\_N\_Type\_TC|10077|N-type thermocouple.|
|DAQmx\_Val\_R\_Type\_TC|10082|R-type thermocouple.|
|DAQmx\_Val\_S\_Type\_TC|10085|S-type thermocouple.|
|DAQmx\_Val\_T\_Type\_TC|10086|T-type thermocouple.|
|DAQmx\_Val\_B\_Type\_TC|10047|B-type thermocouple.|
|DAQmx\_Val\_E\_Type\_TC|10055|E-type thermocouple.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmcpl\_ScaleType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the method or equation form that the thermocouple scale uses.|

**Valid values**

|DAQmx\_Val\_Polynomial|10449|Scale values by using an Nth order polynomial equation.|
| :- | :- | :- |
|DAQmx\_Val\_Table|10450|Map an array of prescaled values to an array of corresponding scaled values, with all other values scaled proportionally.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmcpl\_CJCSrc**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the source of cold-junction compensation.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_BuiltIn|10200|Use a cold-junction compensation channel built into the terminal block.|
| :- | :- | :- |
|DAQmx\_Val\_ConstVal|10116|You must specify the cold-junction temperature.|
|DAQmx\_Val\_Chan|10113|Use a channel for cold-junction compensation.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_Thrmcpl\_CJCVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the temperature of the cold junction if [DAQmx_AI_Thrmcpl_CJCSrc](#chmtopic46) is DAQmx\_Val\_ConstVal. Specify this value in the units of the measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmcpl\_CJCChan**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the channel that acquires the temperature of the cold junction if [DAQmx_AI_Thrmcpl_CJCSrc](#chmtopic46) is DAQmx\_Val\_Chan. If the channel is a temperature channel, NI-DAQmx acquires the temperature in the correct units. Other channel types, such as a resistance channel with a custom sensor, must use a custom scale to scale values to degrees Celsius.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# RTD

# **DAQmx\_AI\_RTD\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of RTD connected to the channel.|

**Valid values**

|DAQmx\_Val\_Pt3750|12481|Pt3750.|
| :- | :- | :- |
|DAQmx\_Val\_Pt3851|10071|Pt3851.|
|DAQmx\_Val\_Pt3911|12482|Pt3911.|
|DAQmx\_Val\_Pt3916|10069|Pt3916.|
|DAQmx\_Val\_Pt3920|10053|Pt3920.|
|DAQmx\_Val\_Pt3928|12483|Pt3928.|
|DAQmx\_Val\_Custom|10137|You must use [DAQmx_AI_RTD_A](#chmtopic51), [DAQmx_AI_RTD_B](#chmtopic52), and [DAQmx_AI_RTD_C](#chmtopic53) to supply the coefficients for the Callendar-Van Dusen equation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RTD\_R0**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the sensor resistance at 0 deg C. The Callendar-Van Dusen equation requires this value. Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Custom

# **DAQmx\_AI\_RTD\_A**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'A' constant of the Callendar-Van Dusen equation. NI-DAQmx requires this value when you use a custom RTD.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RTD\_B**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'B' constant of the Callendar-Van Dusen equation. NI-DAQmx requires this value when you use a custom RTD.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RTD\_C**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'C' constant of the Callendar-Van Dusen equation. NI-DAQmx requires this value when you use a custom RTD.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Thermistor

# **DAQmx\_AI\_Thrmstr\_A**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'A' constant of the Steinhart-Hart thermistor equation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmstr\_B**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'B' constant of the Steinhart-Hart thermistor equation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmstr\_C**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the 'C' constant of the Steinhart-Hart thermistor equation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmstr\_R1**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the value of the reference resistor for the thermistor if you use voltage excitation. NI-DAQmx ignores this value for current excitation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Temperature Advanced

# **DAQmx\_AI\_ForceReadFromChan**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to read from the channel if it is a cold-junction compensation channel. By default, an NI-DAQmx Read function does not return data from cold-junction compensation channels. Setting this property to TRUE forces read operations to return the cold-junction compensation channel data with the other channels in the task.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Input Current

# **DAQmx\_AI\_Current\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return current measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Amps|10342|Amperes.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# AC RMS Current

# **DAQmx\_AI\_Current\_ACRMS\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return current RMS measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Amps|10342|Amperes.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Strain

# **DAQmx\_AI\_Strain\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return strain measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Strain|10299|Strain.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_StrainGage\_ForceReadFromChan**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the data is returned by an NI-DAQmx Read function when set on a raw strain channel that is part of a rosette configuration.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Strain Gage

# **DAQmx\_AI\_StrainGage\_GageFactor**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the strain gage. Gage factor relates the change in electrical resistance to the change in strain. Refer to the sensor documentation for this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_StrainGage\_PoissonRatio**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the ratio of lateral strain to axial strain in the material you are measuring.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_StrainGage\_Cfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the bridge configuration of the strain gages.|

**Valid values**

|DAQmx\_Val\_FullBridgeI|10183|Four active gages with two pairs subjected to equal and opposite strains.|
| :- | :- | :- |
|DAQmx\_Val\_FullBridgeII|10184|Four active gages with two aligned with maximum principal strain and two Poisson gages in adjacent arms.|
|DAQmx\_Val\_FullBridgeIII|10185|Four active gages with two aligned with maximum principal strain and two Poisson gages in opposite arms.|
|DAQmx\_Val\_HalfBridgeI|10188|Two active gages with one aligned with maximum principal strain and one Poisson gage.|
|DAQmx\_Val\_HalfBridgeII|10189|Two active gages with equal and opposite strains.|
|DAQmx\_Val\_QuarterBridgeI|10271|Single active gage.|
|DAQmx\_Val\_QuarterBridgeII|10272|Single active gage and one dummy gage.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Rosette Strain Gage

# **DAQmx\_AI\_RosetteStrainGage\_RosetteType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the type of rosette gage.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_RectangularRosette|15968|A rectangular rosette consists of three strain gages, each separated by a 45 degree angle.|
| :- | :- | :- |
|DAQmx\_Val\_DeltaRosette|15969|A delta rosette consists of three strain gages, each separated by a 60 degree angle.|
|DAQmx\_Val\_TeeRosette|15970|A tee rosette consists of two gages oriented at 90 degrees with respect to each other.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_RosetteStrainGage\_Orientation**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies gage orientation in degrees with respect to the X axis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RosetteStrainGage\_StrainChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the raw strain channels that comprise the strain rosette.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_RosetteStrainGage\_RosetteMeasType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of rosette measurement.|

**Valid values**

|DAQmx\_Val\_PrincipalStrain1|15971|The maximum tensile strain coplanar to the surface of the material under stress.|
| :- | :- | :- |
|DAQmx\_Val\_PrincipalStrain2|15972|The minimum tensile strain coplanar to the surface of the material under stress.|
|DAQmx\_Val\_PrincipalStrainAngle|15973|The angle at which the principal strains of the rosette occur.|
|DAQmx\_Val\_CartesianStrainX|15974|The tensile strain coplanar to the surface of the material under stress in the X coordinate direction.|
|DAQmx\_Val\_CartesianStrainY|15975|The tensile strain coplanar to the surface of the material under stress in the Y coordinate direction.|
|DAQmx\_Val\_CartesianShearStrainXY|15976|The tensile strain coplanar to the surface of the material under stress in the XY coordinate direction.|
|DAQmx\_Val\_MaxShearStrain|15977|The maximum strain coplanar to the cross section of the material under stress.|
|DAQmx\_Val\_MaxShearStrainAngle|15978|The angle at which the maximum shear strain of the rosette occurs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Resistance

# **DAQmx\_AI\_Resistance\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return resistance measurements.|

**Valid values**

|DAQmx\_Val\_Ohms|10384|Ohms.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Input Frequency

# **DAQmx\_AI\_Freq\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return frequency measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Hz|10373|Hertz.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Frequency Voltage

# **DAQmx\_AI\_Freq\_ThreshVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level at which to recognize waveform repetitions. You should select a voltage level that occurs only once within the entire period of a waveform. You also can select a voltage that occurs only once while the voltage rises or falls.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Freq\_Hyst**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts a window below [DAQmx_AI_Freq_ThreshVoltage](#chmtopic72). The input voltage must pass below [DAQmx_AI_Freq_ThreshVoltage](#chmtopic72) minus this value before NI-DAQmx recognizes a waveform repetition at [DAQmx_AI_Freq_ThreshVoltage](#chmtopic72). Hysteresis can improve the measurement accuracy when the signal contains noise or jitter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Position

# LVDT

# **DAQmx\_AI\_LVDT\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return linear position measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Meters|10219|Meters.|
| :- | :- | :- |
|DAQmx\_Val\_Inches|10379|Inches.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_LVDT\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the LVDT. This value is in the units you specify with [DAQmx_AI_LVDT_SensitivityUnits](#chmtopic76). Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_LVDT\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AI_LVDT_Sensitivity](#chmtopic75).|

**Valid values**

|DAQmx\_Val\_mVoltsPerVoltPerMillimeter|12506|mVolts/Volt/mMeter.|
| :- | :- | :- |
|DAQmx\_Val\_mVoltsPerVoltPerMilliInch|12505|mVolts/Volt/0.001 Inch.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# RVDT

# **DAQmx\_AI\_RVDT\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return angular position measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Degrees|10146|Degrees.|
| :- | :- | :- |
|DAQmx\_Val\_Radians|10273|Radians.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RVDT\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the RVDT. This value is in the units you specify with [DAQmx_AI_RVDT_SensitivityUnits](#chmtopic79). Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RVDT\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AI_RVDT_Sensitivity](#chmtopic78).|

**Valid values**

|DAQmx\_Val\_mVoltsPerVoltPerDegree|12507|mVolts/Volt/Degree.|
| :- | :- | :- |
|DAQmx\_Val\_mVoltsPerVoltPerRadian|12508|mVolts/Volt/Radian.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Eddy Current Proximity Probe

# **DAQmx\_AI\_EddyCurrentProxProbe\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return proximity measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Meters|10219|Meters.|
| :- | :- | :- |
|DAQmx\_Val\_Inches|10379|Inches.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_EddyCurrentProxProbe\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the eddy current proximity probe . This value is in the units you specify with [DAQmx_AI_EddyCurrentProxProbe_SensitivityUnits](#chmtopic82). Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_EddyCurrentProxProbe\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AI_EddyCurrentProxProbe_Sensitivity](#chmtopic81).|

**Valid values**

|DAQmx\_Val\_mVoltsPerMil|14836|mVolts/mil.|
| :- | :- | :- |
|DAQmx\_Val\_VoltsPerMil|14837|Volts/mil.|
|DAQmx\_Val\_mVoltsPerMillimeter|14838|mVolts/mMeter.|
|DAQmx\_Val\_VoltsPerMillimeter|14839|Volts/mMeter.|
|DAQmx\_Val\_mVoltsPerMicron|14840|mVolts/micron.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Sound Pressure

# **DAQmx\_AI\_SoundPressure\_MaxSoundPressureLvl**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum instantaneous sound pressure level you expect to measure. This value is in decibels, referenced to 20 micropascals. NI-DAQmx uses the maximum sound pressure level to calculate values in pascals for [DAQmx_AI_Max](#chmtopic36) and [DAQmx_AI_Min](#chmtopic37) for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_SoundPressure\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return sound pressure measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Pascals|10081|Pascals.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_SoundPressure\_dBRef**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the decibel reference level in the units of the channel. When you read samples as a waveform, the decibel reference level is included in the waveform attributes. NI-DAQmx also uses the decibel reference level when converting [DAQmx_AI_SoundPressure_MaxSoundPressureLvl](#chmtopic83) to a voltage level.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Microphone

# **DAQmx\_AI\_Microphone\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the microphone. This value is in mV/Pa. Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Acceleration

# **DAQmx\_AI\_Accel\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return acceleration measurements from the channel.|

**Valid values**

|DAQmx\_Val\_AccelUnit\_g|10186|1 g is approximately equal to 9.81 m/s/s.|
| :- | :- | :- |
|DAQmx\_Val\_MetersPerSecondSquared|12470|Meters per second per second.|
|DAQmx\_Val\_InchesPerSecondSquared|12471|Inches per second per second.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Accel\_dBRef**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the decibel reference level in the units of the channel. When you read samples as a waveform, the decibel reference level is included in the waveform attributes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# 4 Wire Dc Voltage

# **DAQmx\_AI\_Accel\_4WireDCVoltage\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the 4 wire DC voltage acceleration sensor connected to the channel. This value is the units you specify with AI.Accel.4WireDCVoltage.SensitivityUnits. Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Accel\_4WireDCVoltage\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of AI.Accel.4WireDCVoltage.Sensitivity.|

**Valid values**

|DAQmx\_Val\_mVoltsPerG|12509|mVolts/g.|
| :- | :- | :- |
|DAQmx\_Val\_VoltsPerG|12510|Volts/g.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Accelerometer

# **DAQmx\_AI\_Accel\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the accelerometer. This value is in the units you specify with [DAQmx_AI_Accel_SensitivityUnits](#chmtopic92). Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Accel\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AI_Accel_Sensitivity](#chmtopic91).|

**Valid values**

|DAQmx\_Val\_mVoltsPerG|12509|mVolts/g.|
| :- | :- | :- |
|DAQmx\_Val\_VoltsPerG|12510|Volts/g.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Acceleration Charge

# **DAQmx\_AI\_Accel\_Charge\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the charge acceleration sensor connected to the channel. This value is the units you specify with AI.Accel.Charge.SensitivityUnits. Refer to the sensor documentation to determine this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Accel\_Charge\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of AI.Accel.Charge.Sensitivity.|

**Valid values**

|DAQmx\_Val\_PicoCoulombsPerG|16099|PicoCoulombs per g.|
| :- | :- | :- |
|DAQmx\_Val\_PicoCoulombsPerMetersPerSecondSquared|16100|PicoCoulombs per m/s^2.|
|DAQmx\_Val\_PicoCoulombsPerInchesPerSecondSquared|16101|PicoCoulombs per in/s^2.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Velocity

# **DAQmx\_AI\_Velocity\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in which unit to return velocity measurements from the channel.|

**Valid values**

|DAQmx\_Val\_MetersPerSecond|15959|Meters per second.|
| :- | :- | :- |
|DAQmx\_Val\_InchesPerSecond|15960|Inches per second.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Velocity IEPE Sensor

# **DAQmx\_AI\_Velocity\_IEPESensor\_dBRef**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the decibel reference level in the units of the channel. When you read samples as a waveform, the decibel reference level is included in the waveform attributes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Velocity\_IEPESensor\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the IEPE velocity sensor connected to the channel. Specify this value in the unit indicated by [DAQmx_AI_Velocity_IEPESensor_SensitivityUnits](#chmtopic98).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Velocity\_IEPESensor\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units for [DAQmx_AI_Velocity_IEPESensor_Sensitivity](#chmtopic97).|

**Valid values**

|DAQmx\_Val\_MillivoltsPerMillimeterPerSecond|15963|Millivolts per millimeter per second.|
| :- | :- | :- |
|DAQmx\_Val\_MilliVoltsPerInchPerSecond|15964|Millivolts per inch per second.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Force

# **DAQmx\_AI\_Force\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in which unit to return force or load measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Newtons|15875|Newtons.|
| :- | :- | :- |
|DAQmx\_Val\_Pounds|15876|Pounds.|
|DAQmx\_Val\_KilogramForce|15877|Kilograms-force.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Force IEPE Sensor

# **DAQmx\_AI\_Force\_IEPESensor\_Sensitivity**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sensitivity of the IEPE force sensor connected to the channel. Specify this value in the unit indicated by [DAQmx_AI_Force_IEPESensor_SensitivityUnits](#chmtopic101).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Force\_IEPESensor\_SensitivityUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units for [DAQmx_AI_Force_IEPESensor_Sensitivity](#chmtopic100).|

**Valid values**

|DAQmx\_Val\_mVoltsPerNewton|15891|Millivolts per newton.|
| :- | :- | :- |
|DAQmx\_Val\_mVoltsPerPound|15892|Millivolts per pound.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Pressure

# **DAQmx\_AI\_Pressure\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in which unit to return pressure measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Pascals|10081|Pascals.|
| :- | :- | :- |
|DAQmx\_Val\_PoundsPerSquareInch|15879|Pounds per square inch.|
|DAQmx\_Val\_Bar|15880|Bar.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Torque

# **DAQmx\_AI\_Torque\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in which unit to return torque measurements from the channel.|

**Valid values**

|DAQmx\_Val\_NewtonMeters|15881|Newton meters.|
| :- | :- | :- |
|DAQmx\_Val\_InchOunces|15882|Ounce-inches.|
|DAQmx\_Val\_InchPounds|15883|Pound-inches.|
|DAQmx\_Val\_FootPounds|15884|Pound-feet.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Bridge

# **DAQmx\_AI\_Bridge\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in which unit to return voltage ratios from the channel.|

**Valid values**

|DAQmx\_Val\_VoltsPerVolt|15896|Volts per volt.|
| :- | :- | :- |
|DAQmx\_Val\_mVoltsPerVolt|15897|Millivolts per volt.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Scaling Parameters

# **DAQmx\_AI\_Bridge\_ElectricalUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies from which electrical unit to scale data. Select the same unit that the sensor data sheet or calibration certificate uses for electrical values.|

**Valid values**

|DAQmx\_Val\_VoltsPerVolt|15896|Volts per volt.|
| :- | :- | :- |
|DAQmx\_Val\_mVoltsPerVolt|15897|Millivolts per volt.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_PhysicalUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies to which physical unit to scale electrical data. Select the same unit that the sensor data sheet or calibration certificate uses for physical values.|

**Valid values**

|DAQmx\_Val\_Newtons|15875|Newtons.|
| :- | :- | :- |
|DAQmx\_Val\_Pounds|15876|Pounds.|
|DAQmx\_Val\_KilogramForce|15877|kilograms-force.|
|DAQmx\_Val\_Pascals|10081|Pascals.|
|DAQmx\_Val\_PoundsPerSquareInch|15879|Pounds per square inch.|
|DAQmx\_Val\_Bar|15880|Bar.|
|DAQmx\_Val\_NewtonMeters|15881|Newton metres.|
|DAQmx\_Val\_InchOunces|15882|Ounce-inches.|
|DAQmx\_Val\_InchPounds|15883|Pound-inches.|
|DAQmx\_Val\_FootPounds|15884|Pound-feet.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ScaleType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the scaling type to use when scaling electrical values from the sensor to physical units.|

**Valid values**

|DAQmx\_Val\_None|10230|Do not scale electrical values to physical units.|
| :- | :- | :- |
|DAQmx\_Val\_TwoPointLinear|15898|You provide two pairs of electrical values and their corresponding physical values. NI-DAQmx uses those values to calculate the slope and y-intercept of a linear equation and uses that equation to scale electrical values to physical values.|
|DAQmx\_Val\_Table|10450|Map an array of electrical values to an array of corresponding physical values, with all other values scaled proportionally. If you specify this scaling type, [DAQmx_AI_Max](#chmtopic36) and [DAQmx_AI_Min](#chmtopic37) must be within the smallest and largest physical values. For any data outside those endpoints, NI-DAQmx coerces that data to the endpoints.|
|DAQmx\_Val\_Polynomial|10449|Scale values by using an Nth order polynomial equation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two-Point Linear

# Two-Point Linear First

# **DAQmx\_AI\_Bridge\_TwoPointLin\_First\_ElectricalVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the first electrical value, corresponding to [DAQmx_AI_Bridge_TwoPointLin_First_PhysicalVal](#chmtopic109). Specify this value in the unit indicated by [DAQmx_AI_Bridge_ElectricalUnits](#chmtopic105).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_TwoPointLin\_First\_PhysicalVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the first physical value, corresponding to [DAQmx_AI_Bridge_TwoPointLin_First_ElectricalVal](#chmtopic108). Specify this value in the unit indicated by [DAQmx_AI_Bridge_PhysicalUnits](#chmtopic106).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Two-Point Linear Second

# **DAQmx\_AI\_Bridge\_TwoPointLin\_Second\_ElectricalVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the second electrical value, corresponding to [DAQmx_AI_Bridge_TwoPointLin_Second_PhysicalVal](#chmtopic111). Specify this value in the unit indicated by [DAQmx_AI_Bridge_ElectricalUnits](#chmtopic105).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_TwoPointLin\_Second\_PhysicalVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the second physical value, corresponding to [DAQmx_AI_Bridge_TwoPointLin_Second_ElectricalVal](#chmtopic110). Specify this value in the unit indicated by [DAQmx_AI_Bridge_PhysicalUnits](#chmtopic106).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Bridge Table

# **DAQmx\_AI\_Bridge\_Table\_ElectricalVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the array of electrical values that map to the values in [DAQmx_AI_Bridge_Table_PhysicalVals](#chmtopic113). Specify this value in the unit indicated by [DAQmx_AI_Bridge_ElectricalUnits](#chmtopic105).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_Table\_PhysicalVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the array of physical values that map to the values in [DAQmx_AI_Bridge_Table_ElectricalVals](#chmtopic112). Specify this value in the unit indicated by [DAQmx_AI_Bridge_PhysicalUnits](#chmtopic106).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Bridge Polynomial

# **DAQmx\_AI\_Bridge\_Poly\_ForwardCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of coefficients for the polynomial that converts electrical values to physical values. Each element of the array corresponds to a term of the equation. For example, if index three of the array is 9, the fourth term of the equation is 9x^3.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_Poly\_ReverseCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of coefficients for the polynomial that converts physical values to electrical values. Each element of the array corresponds to a term of the equation. For example, if index three of the array is 9, the fourth term of the equation is 9x^3.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Charge

# **DAQmx\_AI\_Charge\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units to use to return charge measurements from the channel.|

**Valid values**

|DAQmx\_Val\_Coulombs|16102|Coulombs.|
| :- | :- | :- |
|DAQmx\_Val\_PicoCoulombs|16103|PicoCoulombs.|
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# TEDS

# **DAQmx\_AI\_Is\_TEDS**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the virtual channel was initialized using a TEDS bitstream from the corresponding physical channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_TEDS\_Units**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the units defined by TEDS information associated with the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Analog Input General Properties

# Analog Input Configuration

# **DAQmx\_AI\_Coupling**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the coupling for the channel.|

**Valid values**

|DAQmx\_Val\_AC|10045|Remove the DC offset from the signal.|
| :- | :- | :- |
|DAQmx\_Val\_DC|10050|Allow NI-DAQmx to measure all of the signal.|
|DAQmx\_Val\_GND|10066|Remove the signal from the measurement and measure only ground.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Impedance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the input impedance of the channel.|

**Valid values**

||50|50 Ohms.|
| :- | :- | :- |
||75|75 Ohms.|
||1000000|1 M Ohm.|
||10000000000|10 G Ohm.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the terminal configuration for the channel.|

**Valid values**

|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|
| :- | :- | :- |
|DAQmx\_Val\_NRSE|10078|Non-Referenced Single-Ended.|
|DAQmx\_Val\_Diff|10106|Differential.|
|DAQmx\_Val\_PseudoDiff|12529|Pseudodifferential.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_InputSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source of the channel. You can use the signal from the I/O connector or one of several calibration signals. Certain devices have a single calibration signal bus. For these devices, you must specify the same calibration signal for all channels you connect to a calibration signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Signal Conditioning

# **DAQmx\_AI\_ResistanceCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the resistance configuration for the channel. NI-DAQmx uses this value for any resistance-based measurements, including temperature measurement using a thermistor or RTD.|

**Valid values**

|DAQmx\_Val\_2Wire|2|2-wire mode.|
| :- | :- | :- |
|DAQmx\_Val\_3Wire|3|3-wire mode.|
|DAQmx\_Val\_4Wire|4|4-wire mode.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_LeadWireResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the resistance of the wires that lead to the sensor.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Signal Conditioning Bridge

# **DAQmx\_AI\_Bridge\_Cfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of Wheatstone bridge connected to the channel.|

**Valid values**

|DAQmx\_Val\_FullBridge|10182|Sensor is a full bridge. If you set [DAQmx_AI_Excit_UseForScaling](#chmtopic144) to TRUE, NI-DAQmx divides the measurement by the excitation value. Many sensors scale data to native units using scaling of volts per excitation.|
| :- | :- | :- |
|DAQmx\_Val\_HalfBridge|10187|Sensor is a half bridge. If you set [DAQmx_AI_Excit_UseForScaling](#chmtopic144) to TRUE, NI-DAQmx divides the measurement by the excitation value. Many sensors scale data to native units using scaling of volts per excitation.|
|DAQmx\_Val\_QuarterBridge|10270|Sensor is a quarter bridge. If you set [DAQmx_AI_Excit_UseForScaling](#chmtopic144) to TRUE, NI-DAQmx divides the measurement by the excitation value. Many sensors scale data to native units using scaling of volts per excitation.|
|DAQmx\_Val\_NoBridge|10228|Sensor is not a Wheatstone bridge.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_NomResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the resistance of the bridge while not under load.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_InitialVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts the output voltage of the bridge while not under load. NI-DAQmx subtracts this value from any measurements before applying scaling equations. If you set [DAQmx_AI_Bridge_InitialRatio](#chmtopic128), NI-DAQmx coerces this property to [DAQmx_AI_Bridge_InitialRatio](#chmtopic128) times [DAQmx_AI_Excit_ActualVal](#chmtopic146). This property is set by DAQmx Perform Bridge Offset Nulling Calibration. If you set this property, NI-DAQmx coerces [DAQmx_AI_Bridge_InitialRatio](#chmtopic128) to the value of this property divided by [DAQmx_AI_Excit_ActualVal](#chmtopic146). If you set both this property and [DAQmx_AI_Bridge_InitialRatio](#chmtopic128), and their values conflict, NI-DAQmx returns an error. To avoid this error, reset one property to its default value before setting the other.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_InitialRatio**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts per volt the ratio of output voltage from the bridge to excitation voltage supplied to the bridge while not under load. NI-DAQmx subtracts this value from any measurements before applying scaling equations. If you set [DAQmx_AI_Bridge_InitialVoltage](#chmtopic127), NI-DAQmx coerces this property to [DAQmx_AI_Bridge_InitialVoltage](#chmtopic127) divided by [DAQmx_AI_Excit_ActualVal](#chmtopic146). If you set this property, NI-DAQmx coerces [DAQmx_AI_Bridge_InitialVoltage](#chmtopic127) to the value of this property times [DAQmx_AI_Excit_ActualVal](#chmtopic146). If you set both this property and [DAQmx_AI_Bridge_InitialVoltage](#chmtopic127), and their values conflict, NI-DAQmx returns an error. To avoid this error, reset one property to its default value before setting the other.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Shunt Cal

# **DAQmx\_AI\_Bridge\_ShuntCal\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable a shunt calibration switch. Use [DAQmx_AI_Bridge_ShuntCal_Select](#chmtopic130) to select the switch(es) to enable.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_Select**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies which shunt calibration switch(es) to enable. Use [DAQmx_AI_Bridge_ShuntCal_Enable](#chmtopic129) to enable the switch(es) you specify with this property.|

**Valid values**

|DAQmx\_Val\_A|12513|Switch A.|
| :- | :- | :- |
|DAQmx\_Val\_B|12514|Switch B.|
|DAQmx\_Val\_AandB|12515|Switches A and B.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalASrc**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to use internal or external shunt when Shunt Cal A is selected.|

**Valid values**

|DAQmx\_Val\_BuiltIn|10200|Use the internal shunt.|
| :- | :- | :- |
|DAQmx\_Val\_UserProvided|10167|Use an external shunt.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_GainAdjust**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the result of a shunt calibration. This property is set by DAQmx Perform Shunt Calibration. NI-DAQmx multiplies data read from the channel by the value of this property. This value should be close to 1.0.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalAResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the desired value of the internal shunt calibration A resistor.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalAActualResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the actual value of the internal shunt calibration A resistor.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalBResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the desired value of the internal shunt calibration B resistor.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_ShuntCal\_ShuntCalBActualResistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the actual value of the internal shunt calibration B resistor.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Balance

# **DAQmx\_AI\_Bridge\_Balance\_CoarsePot**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies by how much to compensate for offset in the signal. This value can be between 0 and 127.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Bridge\_Balance\_FinePot**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies by how much to compensate for offset in the signal. This value can be between 0 and 4095.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Current Shunt Resistor

# **DAQmx\_AI\_CurrentShunt\_Loc**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the shunt resistor location for current measurements.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Use the built-in shunt resistor of the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|Use a shunt resistor external to the device. You must specify the value of the shunt resistor by using [DAQmx_AI_CurrentShunt_Resistance](#chmtopic140).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_CurrentShunt\_Resistance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the external shunt resistance for current measurements.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Excitation

# **DAQmx\_AI\_Excit\_Sense**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to use local or remote sense to sense excitation.|

**Valid values**

|DAQmx\_Val\_Local|16095|Local.|
| :- | :- | :- |
|DAQmx\_Val\_Remote|16096|Remote.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of excitation.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Use the built-in excitation source of the device. If you select this value, you must specify the amount of excitation.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|Use an excitation source other than the built-in excitation source of the device. If you select this value, you must specify the amount of excitation.|
|DAQmx\_Val\_None|10230|Supply no excitation to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_Val**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of excitation that the sensor requires. If [DAQmx_AI_Excit_VoltageOrCurrent](#chmtopic148) is DAQmx\_Val\_Voltage, this value is in volts. If [DAQmx_AI_Excit_VoltageOrCurrent](#chmtopic148) is DAQmx\_Val\_Current, this value is in amperes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Excitation Advanced

# **DAQmx\_AI\_Excit\_UseForScaling**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies if NI-DAQmx divides the measurement by the excitation. You should typically set this property to TRUE for ratiometric transducers. If you set this property to TRUE, set [DAQmx_AI_Max](#chmtopic36) and [DAQmx_AI_Min](#chmtopic37) to reflect the scaling.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_UseMultiplexed**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies if the SCXI-1122 multiplexes the excitation to the upper half of the channels as it advances through the scan list.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_ActualVal**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the actual amount of excitation supplied by an internal excitation source. If you read an internal excitation source more precisely with an external device, set this property to the value you read. NI-DAQmx ignores this value for external excitation. When performing shunt calibration, some devices set this property automatically.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_DCorAC**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if the excitation supply is DC or AC.|

**Valid values**

|DAQmx\_Val\_DC|10050|DC excitation.|
| :- | :- | :- |
|DAQmx\_Val\_AC|10045|AC excitation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_VoltageOrCurrent**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if the channel uses current or voltage excitation.|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage excitation.|
| :- | :- | :- |
|DAQmx\_Val\_Current|10134|Current excitation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Excit\_IdleOutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether this channel will disable excitation after the task is uncommitted. Setting this to Zero Volts or Amps disables excitation after task uncommit. Setting this attribute to Maintain Existing Value leaves the excitation on after task uncommit.|

**Valid values**

|DAQmx\_Val\_ZeroVoltsOrAmps|12526|Drive excitation output to zero.|
| :- | :- | :- |
|DAQmx\_Val\_MaintainExistingValue|12528|Continue generating the current value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# AC Excitation

# **DAQmx\_AI\_ACExcit\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the AC excitation frequency in Hertz.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ACExcit\_SyncEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize the AC excitation source of the channel to that of another channel. Synchronize the excitation sources of multiple channels to use multichannel sensors. Set this property to FALSE for the master channel and to TRUE for the slave channels.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ACExcit\_WireMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the number of leads on the LVDT or RVDT. Some sensors require you to tie leads together to create a four- or five- wire sensor. Refer to the sensor documentation for more information.|

**Valid values**

|DAQmx\_Val\_4Wire|4|4-wire.|
| :- | :- | :- |
|DAQmx\_Val\_5Wire|5|5-wire.|
|DAQmx\_Val\_6Wire|6|6-wire.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Sensor Power

# **DAQmx\_AI\_SensorPower\_Voltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level for the sensor's power supply.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_SensorPower\_Cfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to turn on the sensor's power supply or to leave the configuration unchanged.|

**Valid values**

|DAQmx\_Val\_NoChange|10160|Sensor power supply configuration is not changed.|
| :- | :- | :- |
|DAQmx\_Val\_Enabled|16145|Sensor power supply is turned on.|
|DAQmx\_Val\_Disabled|16146|Sensor power supply is turned off.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_SensorPower\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of power supplied to the sensor.|

**Valid values**

|DAQmx\_Val\_DC|10050|Sensor power supply generates a single DC voltage level.|
| :- | :- | :- |
|DAQmx\_Val\_AC|10045|Sensor power supply generates an AC voltage.|
|DAQmx\_Val\_BipolarDC|16147|Sensor power supply generates a pair of DC voltage levels.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Signal Conditioning Thermocouple

# **DAQmx\_AI\_OpenThrmcplDetectEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the open thermocouple detection bias voltage to the channel. Changing the value of this property on a channel may require settling time before the data returned is valid. To compensate for this settling time, discard unsettled data or add a delay between committing and starting the task. Refer to your device specifications for the required settling time. When open thermocouple detection is enabled, use [DAQmx_Read_OpenThrmcplChansExist](#chmtopic818) to determine if any channels were open.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Thrmcpl\_LeadOffsetVoltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lead offset nulling voltage to subtract from measurements on a device. This property is ignored if open thermocouple detection is disabled.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Atten**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of attenuation to use.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ProbeAtten**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of attenuation provided by the probe connected to the channel. Specify this attenuation as a ratio.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Lowpass Filter

# Analog Filter

# Analog Lowpass

# **DAQmx\_AI\_Lowpass\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the lowpass filter of the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Lowpass\_CutoffFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency in Hertz that corresponds to the -3dB cutoff of the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Lowpass Advanced

# Switched Capacitor

# **DAQmx\_AI\_Lowpass\_SwitchCap\_ClkSrc**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of the filter clock. If you need a higher resolution for the filter, you can supply an external clock to increase the resolution. Refer to the SCXI-1141/1142/1143 User Manual for more information.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Internal to the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|External to the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Lowpass\_SwitchCap\_ExtClkFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the external clock when you set [DAQmx_AI_Lowpass_SwitchCap_ClkSrc](#chmtopic162) to DAQmx\_Val\_External. NI-DAQmx uses this frequency to set the pre- and post- filters on the SCXI-1141, SCXI-1142, and SCXI-1143. On those devices, NI-DAQmx determines the filter cutoff by using the equation f/(100\*n), where f is the external frequency, and n is the external clock divisor. Refer to the SCXI-1141/1142/1143 User Manual for more information.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Lowpass\_SwitchCap\_ExtClkDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor for the external clock when you set [DAQmx_AI_Lowpass_SwitchCap_ClkSrc](#chmtopic162) to DAQmx\_Val\_External. On the SCXI-1141, SCXI-1142, and SCXI-1143, NI-DAQmx determines the filter cutoff by using the equation f/(100\*n), where f is the external frequency, and n is the external clock divisor. Refer to the SCXI-1141/1142/1143 User Manual for more information.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Lowpass\_SwitchCap\_OutClkDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor for the output clock. NI-DAQmx uses the cutoff frequency to determine the output clock frequency. Refer to the SCXI-1141/1142/1143 User Manual for more information.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Input Digital Filter

# **DAQmx\_AI\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the digital filter is enabled or disabled.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DigFltr\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the digital filter type.|

**Valid values**

|DAQmx\_Val\_Lowpass|16071|Lowpass filter.|
| :- | :- | :- |
|DAQmx\_Val\_Highpass|16072|Highpass filter.|
|DAQmx\_Val\_Bandpass|16073|Bandpass filter.|
|DAQmx\_Val\_Notch|16074|Notch filter.|
|DAQmx\_Val\_Custom|10137|Custom filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DigFltr\_Response**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the digital filter response.|

**Valid values**

|DAQmx\_Val\_ConstantGroupDelay|16075|Constant group delay filter response.|
| :- | :- | :- |
|DAQmx\_Val\_Butterworth|16076|Butterworth filter response.|
|DAQmx\_Val\_Elliptical|16077|Elliptical filter response.|
|DAQmx\_Val\_HardwareDefined|10191|Use the hardware-defined filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DigFltr\_Order**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the order of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Lowpass

# **DAQmx\_AI\_DigFltr\_Lowpass\_CutoffFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lowpass cutoff frequency of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Highpass

# **DAQmx\_AI\_DigFltr\_Highpass\_CutoffFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the highpass cutoff frequency of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Bandpass

# **DAQmx\_AI\_DigFltr\_Bandpass\_CenterFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the center frequency of the passband for the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DigFltr\_Bandpass\_Width**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the width of the passband centered around the center frequency for the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Notch

# **DAQmx\_AI\_DigFltr\_Notch\_CenterFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the center frequency of the stopband for the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DigFltr\_Notch\_Width**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the width of the stopband centered around the center frequency for the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Filter Advanced

# **DAQmx\_AI\_DigFltr\_Coeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the digital filter coefficients.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Filter\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies the corresponding filter enable/disable state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Filter\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the corresponding filter frequency (cutoff or center) of the filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Filter\_Response**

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
# **DAQmx\_AI\_Filter\_Order**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the corresponding filter order and defines the slope of the filter response.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_FilterDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the amount of time between when the ADC samples data and when the sample is read by the host device. This value is in the units you specify with [DAQmx_AI_FilterDelayUnits](#chmtopic182). You can adjust this amount of time using [DAQmx_AI_FilterDelayAdjustment](#chmtopic184).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_FilterDelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AI_FilterDelay](#chmtopic181) and [DAQmx_AI_FilterDelayAdjustment](#chmtopic184).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_SampleClkPeriods|10286|Sample Clock Periods.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_RemoveFilterDelay**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies if filter delay removal is enabled on the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_FilterDelayAdjustment**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of filter delay that gets removed if [DAQmx_AI_RemoveFilterDelay](#chmtopic183) is enabled. This delay adjustment is in addition to the value indicated by [DAQmx_AI_FilterDelay](#chmtopic181). This delay adjustment is in the units you specify with [DAQmx_AI_FilterDelayUnits](#chmtopic182).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_AveragingWinSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of samples to average while acquiring data. Increasing the number of samples to average reduces noise in your measurement.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digitizer/ADC

# **DAQmx\_AI\_ResolutionUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the units of [DAQmx_AI_Resolution](#chmtopic187).|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Bits|10109|Bits.|
| :- | :- | :- |

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_Resolution**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the resolution of the analog-to-digital converter of the channel. This value is in the units you specify with [DAQmx_AI_ResolutionUnits](#chmtopic186).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_RawSampSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bits the size of a raw sample from the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_RawSampJustification**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the justification of a raw sample from the device.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_RightJustified|10279|Samples occupy the lower bits of the integer.|
| :- | :- | :- |
|DAQmx\_Val\_LeftJustified|10209|Samples occupy the higher bits of the integer.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_ADCTimingMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the ADC timing mode, controlling the tradeoff between speed and effective resolution. Some ADC timing modes provide increased powerline noise rejection. On devices that have an AI Convert clock, this setting affects both the maximum and default values for [DAQmx_AIConv_Rate](#chmtopic930). You must use the same ADC timing mode for all channels on a device, but you can use different ADC timing modes for different devices in the same task.|

**Valid values**

|DAQmx\_Val\_Automatic|16097|Uses the most appropriate supported timing mode based on the Sample Clock Rate.|
| :- | :- | :- |
|DAQmx\_Val\_HighResolution|10195|Increases resolution and noise rejection while decreasing conversion rate.|
|DAQmx\_Val\_HighSpeed|14712|Increases conversion rate while decreasing resolution.|
|DAQmx\_Val\_Best50HzRejection|14713|Improves 50 Hz noise rejection while decreasing noise rejection at other frequencies.|
|DAQmx\_Val\_Best60HzRejection|14714|Improves 60 Hz noise rejection while decreasing noise rejection at other frequencies.|
|DAQmx\_Val\_Custom|10137|Use [DAQmx_AI_ADCCustomTimingMode](#chmtopic191) to specify a custom value controlling the tradeoff between speed and resolution.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ADCCustomTimingMode**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the timing mode of the ADC when [DAQmx_AI_ADCTimingMode](#chmtopic190) is DAQmx\_Val\_Custom.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Dither

# **DAQmx\_AI\_Dither\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable dithering. Dithering adds Gaussian noise to the input signal. You can use dithering to achieve higher resolution measurements by over sampling the input signal and averaging the results.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Channel Calibration

# **DAQmx\_AI\_ChanCal\_HasValidCalInfo**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the channel has calibration information.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_ChanCal\_EnableCal**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the channel calibration associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_ApplyCalIfExp**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the channel calibration to the channel after the expiration date has passed.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Calibration Scaling Parameters

# **DAQmx\_AI\_ChanCal\_ScaleType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the method or equation form that the calibration scale uses.|

**Valid values**

|DAQmx\_Val\_Polynomial|10449|Scale values by using an Nth order polynomial equation.|
| :- | :- | :- |
|DAQmx\_Val\_Table|10450|Map an array of prescaled values to an array of corresponding scaled values, with all other values scaled proportionally.|
|DAQmx\_Val\_None|10230||

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Table

# **DAQmx\_AI\_ChanCal\_Table\_PreScaledVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the reference values collected when calibrating the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_Table\_ScaledVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the acquired values collected when calibrating the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Polynomial

# **DAQmx\_AI\_ChanCal\_Poly\_ForwardCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the forward polynomial values used for calibrating the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_Poly\_ReverseCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the reverse polynomial values used for calibrating the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_OperatorName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of the operator who performed the channel calibration.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_Desc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the description entered for the calibration of the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Verification

# **DAQmx\_AI\_ChanCal\_Verif\_RefVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the reference values collected when verifying the calibration. NI-DAQmx stores these values as a record of calibration accuracy and does not use them in the scaling process.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_ChanCal\_Verif\_AcqVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies the acquired values collected when verifying the calibration. NI-DAQmx stores these values as a record of calibration accuracy and does not use them in the scaling process.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# General Advanced

# Advanced Range

# **DAQmx\_AI\_Rng\_High**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the input range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Rng\_Low**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the input range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DCOffset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the DC value to add to the input range of the device. Use [DAQmx_AI_Rng_High](#chmtopic205) and [DAQmx_AI_Rng_Low](#chmtopic206) to specify the input range. This offset is in the native units of the device .|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_Gain**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies a gain factor to apply to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_SampAndHold\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the sample and hold circuitry of the device. When you disable sample and hold circuitry, a small voltage offset might be introduced into the signal. You can eliminate this offset by using [DAQmx_AI_AutoZeroMode](#chmtopic210) to perform an auto zero on the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# High Accuracy Settings

# **DAQmx\_AI\_AutoZeroMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies how often to measure ground. NI-DAQmx subtracts the measured ground voltage from every sample.|

**Valid values**

|DAQmx\_Val\_None|10230|Do not perform an autozero.|
| :- | :- | :- |
|DAQmx\_Val\_Once|10244|Perform an auto zero at the beginning of the acquisition. This auto zero task might not run if you have used DAQmx Control Task previously in your task.|
|DAQmx\_Val\_EverySample|10164|Perform an auto zero at every sample of the acquisition.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Chop

# **DAQmx\_AI\_ChopEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether the device will chop its inputs. Chopping removes offset voltages and other low frequency errors.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Input Data Transfer And Memory

# **DAQmx\_AI\_DataXferMaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the rate in B/s to transfer data from the device. If this value is not set, then the device will transfer data at a rate based on the bus detected. Modify this value to affect performance under different combinations of operating system, configuration, and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_DataXferMech**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the data transfer mode for the device.|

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
# **DAQmx\_AI\_DataXferReqCond**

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
# **DAQmx\_AI\_DataXferCustomThreshold**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of samples that must be in the FIFO to transfer data from the device if [DAQmx_AI_DataXferReqCond](#chmtopic214) is DAQmx\_Val\_OnbrdMemCustomThreshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Compression

# **DAQmx\_AI\_RawDataCompressionType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of compression to apply to raw samples returned from the device.|

**Valid values**

|DAQmx\_Val\_None|10230|Do not compress samples.|
| :- | :- | :- |
|DAQmx\_Val\_LosslessPacking|12555|Remove unused bits from samples. No resolution is lost.|
|DAQmx\_Val\_LossyLSBRemoval|12556|Remove unused bits from samples. Then, if necessary, remove bits from samples until the samples are the size specified with [DAQmx_AI_LossyLSBRemoval_CompressedSampSize](#chmtopic220). This compression type limits resolution to the specified sample size.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Lossy Lsb Removal

# **DAQmx\_AI\_LossyLSBRemoval\_CompressedSampSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of bits to return in a raw sample when [DAQmx_AI_RawDataCompressionType](#chmtopic219) is set to DAQmx\_Val\_LossyLSBRemoval.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Input Device Scaling Coefficients

# **DAQmx\_AI\_DevScalingCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the coefficients of a polynomial equation that NI-DAQmx uses to scale values from the native format of the device to volts. Each element of the array corresponds to a term of the equation. For example, if index two of the array is 4, the third term of the equation is 4x^2. Scaling coefficients do not account for any custom scales or sensors contained by the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AI\_EnhancedAliasRejectionEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable enhanced alias rejection. Leave this property set to the default value for most applications.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_OpenChanDetectEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable open channel detection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Input Limits Fault Detection

# **DAQmx\_AI\_InputLimitsFaultDetect\_UpperLimit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the level of the upper limit for input limits detection. An input sample outside the upper and lower bounds causes a fault. Note: Fault detection applies to both positive and negative inputs. For instance, if you specify a lower limit of 2 mA and an upper limit of 12 mA, NI-DAQmx detects a fault at 15 mA and -15 mA, but not at -6 mA because it is in the range of -12 mA to -2 mA.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_InputLimitsFaultDetect\_LowerLimit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the level of the lower limit for input limits detection. An input sample outside the upper and lower bounds causes a fault. Note: Fault detection applies to both positive and negative inputs. For instance, if you specify a lower limit of 2 mA and an upper limit of 12 mA, NI-DAQmx detects a fault at 15 mA and -15 mA, but not at -6 mA because it is in the range of -12 mA to -2 mA.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AI\_InputLimitsFaultDetectEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable input limits fault detection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Power Supply Fault Detection

# **DAQmx\_AI\_PowerSupplyFaultDetectEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable power supply fault detection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Overcurrent Detection

# **DAQmx\_AI\_OvercurrentDetectEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable overcurrent detection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
