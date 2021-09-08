# Channel Attributes
  - [**Analog Input**](#analog_input)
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
      - [**Digitizer/adc**](#digitizer/adc)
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
  - [**Analog Output**](#analog_output)
    - [**DAQmx\_AO\_Max**](#DAQmx_AO_Max)
    - [**DAQmx\_AO\_Min**](#DAQmx_AO_Min)
    - [**DAQmx\_AO\_CustomScaleName**](#DAQmx_AO_CustomScaleName)
    - [**DAQmx\_AO\_OutputType**](#DAQmx_AO_OutputType)
    - [**Voltage**](#output_voltage)
      - [**DAQmx\_AO\_Voltage\_Units**](#DAQmx_AO_Voltage_Units)
      - [**DAQmx\_AO\_Voltage\_CurrentLimit**](#DAQmx_AO_Voltage_CurrentLimit)
    - [**Current**](#output_current)
      - [**DAQmx\_AO\_Current\_Units**](#DAQmx_AO_Current_Units)
    - [**Function Generation**](#function_generation)
      - [**DAQmx\_AO\_FuncGen\_Type**](#DAQmx_AO_FuncGen_Type)
      - [**DAQmx\_AO\_FuncGen\_Freq**](#DAQmx_AO_FuncGen_Freq)
      - [**DAQmx\_AO\_FuncGen\_Amplitude**](#DAQmx_AO_FuncGen_Amplitude)
      - [**DAQmx\_AO\_FuncGen\_Offset**](#DAQmx_AO_FuncGen_Offset)
      - [**Square**](#square)
        - [**DAQmx\_AO\_FuncGen\_Square\_DutyCycle**](#DAQmx_AO_FuncGen_Square_DutyCycle)
      - [**Modulation**](#modulation)
        - [**DAQmx\_AO\_FuncGen\_ModulationType**](#DAQmx_AO_FuncGen_ModulationType)
        - [**DAQmx\_AO\_FuncGen\_FMDeviation**](#DAQmx_AO_FuncGen_FMDeviation)
    - [**General Properties**](#analog_output_general_properties)
      - [**Output Configuration**](#output_configuration)
        - [**DAQmx\_AO\_OutputImpedance**](#DAQmx_AO_OutputImpedance)
        - [**DAQmx\_AO\_LoadImpedance**](#DAQmx_AO_LoadImpedance)
        - [**DAQmx\_AO\_IdleOutputBehavior**](#DAQmx_AO_IdleOutputBehavior)
        - [**DAQmx\_AO\_TermCfg**](#DAQmx_AO_TermCfg)
        - [**DAQmx\_AO\_Common\_Mode\_Offset**](#DAQmx_AO_Common_Mode_Offset)
      - [**Dac**](#dac)
        - [**DAQmx\_AO\_ResolutionUnits**](#DAQmx_AO_ResolutionUnits)
        - [**DAQmx\_AO\_Resolution**](#DAQmx_AO_Resolution)
        - [**Range**](#range)
          - [**DAQmx\_AO\_DAC\_Rng\_High**](#DAQmx_AO_DAC_Rng_High)
          - [**DAQmx\_AO\_DAC\_Rng\_Low**](#DAQmx_AO_DAC_Rng_Low)
        - [**Reference Voltage**](#reference_voltage)
          - [**DAQmx\_AO\_DAC\_Ref\_ConnToGnd**](#DAQmx_AO_DAC_Ref_ConnToGnd)
          - [**DAQmx\_AO\_DAC\_Ref\_AllowConnToGnd**](#DAQmx_AO_DAC_Ref_AllowConnToGnd)
          - [**DAQmx\_AO\_DAC\_Ref\_Src**](#DAQmx_AO_DAC_Ref_Src)
          - [**DAQmx\_AO\_DAC\_Ref\_ExtSrc**](#DAQmx_AO_DAC_Ref_ExtSrc)
          - [**DAQmx\_AO\_DAC\_Ref\_Val**](#DAQmx_AO_DAC_Ref_Val)
        - [**Offset Voltage**](#offset_voltage)
          - [**DAQmx\_AO\_DAC\_Offset\_Src**](#DAQmx_AO_DAC_Offset_Src)
          - [**DAQmx\_AO\_DAC\_Offset\_ExtSrc**](#DAQmx_AO_DAC_Offset_ExtSrc)
          - [**DAQmx\_AO\_DAC\_Offset\_Val**](#DAQmx_AO_DAC_Offset_Val)
        - [**DAQmx\_AO\_ReglitchEnable**](#DAQmx_AO_ReglitchEnable)
      - [**Filter**](#output_filter)
        - [**DAQmx\_AO\_FilterDelay**](#DAQmx_AO_FilterDelay)
        - [**DAQmx\_AO\_FilterDelayUnits**](#DAQmx_AO_FilterDelayUnits)
        - [**DAQmx\_AO\_FilterDelayAdjustment**](#DAQmx_AO_FilterDelayAdjustment)
      - [**Advanced**](#output_advanced)
        - [**Gain**](#gain)
          - [**DAQmx\_AO\_Gain**](#DAQmx_AO_Gain)
        - [**Data Transfer And Memory**](#analog_output_data_transfer_and_memory)
          - [**DAQmx\_AO\_UseOnlyOnBrdMem**](#DAQmx_AO_UseOnlyOnBrdMem)
          - [**DAQmx\_AO\_DataXferMech**](#DAQmx_AO_DataXferMech)
          - [**DAQmx\_AO\_DataXferReqCond**](#DAQmx_AO_DataXferReqCond)
          - [**DAQmx\_AO\_UsbXferReqSize**](#DAQmx_AO_UsbXferReqSize)
          - [**DAQmx\_AO\_UsbXferReqCount**](#DAQmx_AO_UsbXferReqCount)
          - [**DAQmx\_AO\_MemMapEnable**](#DAQmx_AO_MemMapEnable)
        - [**Device Scaling Coefficients**](#output_device_scaling_coefficients)
          - [**DAQmx\_AO\_DevScalingCoeff**](#DAQmx_AO_DevScalingCoeff)
        - [**DAQmx\_AO\_EnhancedImageRejectionEnable**](#DAQmx_AO_EnhancedImageRejectionEnable)
  - [**Digital Input**](#digital_input)
    - [**DAQmx\_DI\_InvertLines**](#DAQmx_DI_InvertLines)
    - [**DAQmx\_DI\_NumLines**](#DAQmx_DI_NumLines)
    - [**Digital Filter**](#digital_input_digital_filter)
      - [**DAQmx\_DI\_DigFltr\_Enable**](#DAQmx_DI_DigFltr_Enable)
      - [**DAQmx\_DI\_DigFltr\_MinPulseWidth**](#DAQmx_DI_DigFltr_MinPulseWidth)
      - [**DAQmx\_DI\_DigFltr\_EnableBusMode**](#DAQmx_DI_DigFltr_EnableBusMode)
      - [**Timebase**](#digital_input_timebase)
        - [**DAQmx\_DI\_DigFltr\_TimebaseSrc**](#DAQmx_DI_DigFltr_TimebaseSrc)
        - [**DAQmx\_DI\_DigFltr\_TimebaseRate**](#DAQmx_DI_DigFltr_TimebaseRate)
    - [**Digital Synchronization**](#digital_input_digital_synchronization)
      - [**DAQmx\_DI\_DigSync\_Enable**](#DAQmx_DI_DigSync_Enable)
    - [**DAQmx\_DI\_Tristate**](#DAQmx_DI_Tristate)
    - [**DAQmx\_DI\_LogicFamily**](#DAQmx_DI_LogicFamily)
    - [**General Properties**](#digital_input_general_properties)
      - [**Advanced**](#digital_input_advanced)
        - [**Data Transfer And Memory**](#digital_input_data_transfer_and_memory)
          - [**DAQmx\_DI\_DataXferMech**](#DAQmx_DI_DataXferMech)
          - [**DAQmx\_DI\_DataXferReqCond**](#DAQmx_DI_DataXferReqCond)
          - [**DAQmx\_DI\_UsbXferReqSize**](#DAQmx_DI_UsbXferReqSize)
          - [**DAQmx\_DI\_UsbXferReqCount**](#DAQmx_DI_UsbXferReqCount)
          - [**DAQmx\_DI\_MemMapEnable**](#DAQmx_DI_MemMapEnable)
        - [**DAQmx\_DI\_AcquireOn**](#DAQmx_DI_AcquireOn)
  - [**Digital Output**](#digital_output)
    - [**DAQmx\_DO\_OutputDriveType**](#DAQmx_DO_OutputDriveType)
    - [**DAQmx\_DO\_InvertLines**](#DAQmx_DO_InvertLines)
    - [**DAQmx\_DO\_NumLines**](#DAQmx_DO_NumLines)
    - [**DAQmx\_DO\_Tristate**](#DAQmx_DO_Tristate)
    - [**Line States**](#line_states)
      - [**DAQmx\_DO\_LineStates\_StartState**](#DAQmx_DO_LineStates_StartState)
      - [**DAQmx\_DO\_LineStates\_PausedState**](#DAQmx_DO_LineStates_PausedState)
      - [**DAQmx\_DO\_LineStates\_DoneState**](#DAQmx_DO_LineStates_DoneState)
    - [**DAQmx\_DO\_LogicFamily**](#DAQmx_DO_LogicFamily)
    - [**Overcurrent**](#overcurrent)
      - [**DAQmx\_DO\_Overcurrent\_Limit**](#DAQmx_DO_Overcurrent_Limit)
      - [**DAQmx\_DO\_Overcurrent\_AutoReenable**](#DAQmx_DO_Overcurrent_AutoReenable)
      - [**DAQmx\_DO\_Overcurrent\_ReenablePeriod**](#DAQmx_DO_Overcurrent_ReenablePeriod)
    - [**General Properties**](#digital_output_general_properties)
      - [**Advanced**](#digital_output_advanced)
        - [**Data Transfer And Memory**](#digital_output_data_transfer_and_memory)
          - [**DAQmx\_DO\_UseOnlyOnBrdMem**](#DAQmx_DO_UseOnlyOnBrdMem)
          - [**DAQmx\_DO\_DataXferMech**](#DAQmx_DO_DataXferMech)
          - [**DAQmx\_DO\_DataXferReqCond**](#DAQmx_DO_DataXferReqCond)
          - [**DAQmx\_DO\_UsbXferReqSize**](#DAQmx_DO_UsbXferReqSize)
          - [**DAQmx\_DO\_UsbXferReqCount**](#DAQmx_DO_UsbXferReqCount)
          - [**DAQmx\_DO\_MemMapEnable**](#DAQmx_DO_MemMapEnable)
        - [**DAQmx\_DO\_GenerateOn**](#DAQmx_DO_GenerateOn)
  - [**Counter Input**](#counter_input)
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
  - [**Counter Output**](#counter_output)
    - [**DAQmx\_CO\_OutputType**](#DAQmx_CO_OutputType)
    - [**Pulse**](#counter_output_pulse)
      - [**DAQmx\_CO\_Pulse\_IdleState**](#DAQmx_CO_Pulse_IdleState)
      - [**DAQmx\_CO\_Pulse\_Term**](#DAQmx_CO_Pulse_Term)
      - [**Time**](#counter_output_pulse_time)
        - [**DAQmx\_CO\_Pulse\_Time\_Units**](#DAQmx_CO_Pulse_Time_Units)
        - [**DAQmx\_CO\_Pulse\_HighTime**](#DAQmx_CO_Pulse_HighTime)
        - [**DAQmx\_CO\_Pulse\_LowTime**](#DAQmx_CO_Pulse_LowTime)
        - [**DAQmx\_CO\_Pulse\_Time\_InitialDelay**](#DAQmx_CO_Pulse_Time_InitialDelay)
      - [**Frequency**](#output_pulse_frequency)
        - [**DAQmx\_CO\_Pulse\_DutyCyc**](#DAQmx_CO_Pulse_DutyCyc)
        - [**DAQmx\_CO\_Pulse\_Freq\_Units**](#DAQmx_CO_Pulse_Freq_Units)
        - [**DAQmx\_CO\_Pulse\_Freq**](#DAQmx_CO_Pulse_Freq)
        - [**DAQmx\_CO\_Pulse\_Freq\_InitialDelay**](#DAQmx_CO_Pulse_Freq_InitialDelay)
      - [**Ticks**](#output_pulse_ticks)
        - [**DAQmx\_CO\_Pulse\_HighTicks**](#DAQmx_CO_Pulse_HighTicks)
        - [**DAQmx\_CO\_Pulse\_LowTicks**](#DAQmx_CO_Pulse_LowTicks)
        - [**DAQmx\_CO\_Pulse\_Ticks\_InitialDelay**](#DAQmx_CO_Pulse_Ticks_InitialDelay)
    - [**General Properties**](#counter_output_general_properties)
      - [**Counter Output Timebase**](#counter_output_timebase)
        - [**DAQmx\_CO\_CtrTimebaseSrc**](#DAQmx_CO_CtrTimebaseSrc)
        - [**DAQmx\_CO\_CtrTimebaseRate**](#DAQmx_CO_CtrTimebaseRate)
        - [**DAQmx\_CO\_CtrTimebaseActiveEdge**](#DAQmx_CO_CtrTimebaseActiveEdge)
        - [**Digital Filter**](#counter_output_digital_filter)
          - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_Enable**](#DAQmx_CO_CtrTimebase_DigFltr_Enable)
          - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_MinPulseWidth**](#DAQmx_CO_CtrTimebase_DigFltr_MinPulseWidth)
          - [**Timebase**](#counter_output_counter_timebase)
            - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseSrc**](#DAQmx_CO_CtrTimebase_DigFltr_TimebaseSrc)
            - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseRate**](#DAQmx_CO_CtrTimebase_DigFltr_TimebaseRate)
        - [**Digital Synchronization**](#counter_output_counter_digital_synchronization)
          - [**DAQmx\_CO\_CtrTimebase\_DigSync\_Enable**](#DAQmx_CO_CtrTimebase_DigSync_Enable)
      - [**More**](#counter_output_more)
        - [**DAQmx\_CO\_Count**](#DAQmx_CO_Count)
        - [**DAQmx\_CO\_OutputState**](#DAQmx_CO_OutputState)
        - [**DAQmx\_CO\_AutoIncrCnt**](#DAQmx_CO_AutoIncrCnt)
        - [**DAQmx\_CO\_CtrTimebaseMasterTimebaseDiv**](#DAQmx_CO_CtrTimebaseMasterTimebaseDiv)
        - [**DAQmx\_CO\_PulseDone**](#DAQmx_CO_PulseDone)
        - [**DAQmx\_CO\_EnableInitialDelayOnRetrigger**](#DAQmx_CO_EnableInitialDelayOnRetrigger)
        - [**Advanced**](#counter_output_advanced)
          - [**DAQmx\_CO\_ConstrainedGenMode**](#DAQmx_CO_ConstrainedGenMode)
          - [**Data Transfer And Memory**](#counter_output_data_transfer_and_memory)
            - [**DAQmx\_CO\_UseOnlyOnBrdMem**](#DAQmx_CO_UseOnlyOnBrdMem)
            - [**DAQmx\_CO\_DataXferMech**](#DAQmx_CO_DataXferMech)
            - [**DAQmx\_CO\_DataXferReqCond**](#DAQmx_CO_DataXferReqCond)
            - [**DAQmx\_CO\_UsbXferReqSize**](#DAQmx_CO_UsbXferReqSize)
            - [**DAQmx\_CO\_UsbXferReqCount**](#DAQmx_CO_UsbXferReqCount)
            - [**DAQmx\_CO\_MemMapEnable**](#DAQmx_CO_MemMapEnable)
          - [**DAQmx\_CO\_Prescaler**](#DAQmx_CO_Prescaler)
          - [**DAQmx\_CO\_RdyForNewVal**](#DAQmx_CO_RdyForNewVal)
  - [**General Properties**](#general_properties)
    - [**DAQmx\_ChanType**](#DAQmx_ChanType)
    - [**DAQmx\_PhysicalChanName**](#DAQmx_PhysicalChanName)
    - [**DAQmx\_ChanDescr**](#DAQmx_ChanDescr)
    - [**DAQmx\_ChanIsGlobal**](#DAQmx_ChanIsGlobal)
    - [**DAQmx\_Chan\_SyncUnlockBehavior**](#DAQmx_Chan_SyncUnlockBehavior)
# Analog Input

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
# Digitizer/adc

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
# Analog Output

# **DAQmx\_AO\_Max**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum value you expect to generate. The value is in the units you specify with a units property. If you try to write a value larger than the maximum value, NI-DAQmx generates an error. NI-DAQmx might coerce this value to a smaller value if other task settings restrict the device from generating the desired maximum.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Min**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the minimum value you expect to generate. The value is in the units you specify with a units property. If you try to write a value smaller than the minimum value, NI-DAQmx generates an error. NI-DAQmx might coerce this value to a larger value if other task settings restrict the device from generating the desired minimum.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_CustomScaleName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a custom scale for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_OutputType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates whether the channel generates voltage, current, or a waveform.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage generation.|
| :- | :- | :- |
|DAQmx\_Val\_Current|10134|Current generation.|
|DAQmx\_Val\_FuncGen|14750|Function generation.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Output Voltage

# **DAQmx\_AO\_Voltage\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in what units to generate voltage on the channel. Write data to the channel in the units you select.|

**Valid values**

|DAQmx\_Val\_Volts|10348|Volts.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Voltage\_CurrentLimit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the current limit, in amperes, for the voltage channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Current

# **DAQmx\_AO\_Current\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in what units to generate current on the channel. Write data to the channel in the units you select.|

**Valid values**

|DAQmx\_Val\_Amps|10342|Amperes.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Function Generation

# **DAQmx\_AO\_FuncGen\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the kind of the waveform to generate.|

**Valid values**

|DAQmx\_Val\_Sine|14751|Sine wave.|
| :- | :- | :- |
|DAQmx\_Val\_Triangle|14752|Triangle wave.|
|DAQmx\_Val\_Square|14753|Square wave.|
|DAQmx\_Val\_Sawtooth|14754|Sawtooth wave.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the waveform to generate in hertz.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Amplitude**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the zero-to-peak amplitude of the waveform to generate in volts. Zero and negative values are valid.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage offset of the waveform to generate.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Square

# **DAQmx\_AO\_FuncGen\_Square\_DutyCycle**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the square wave duty cycle of the waveform to generate.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Modulation

# **DAQmx\_AO\_FuncGen\_ModulationType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if the device generates a modulated version of the waveform using the original waveform as a carrier and input from an external terminal as the signal.|

**Valid values**

|DAQmx\_Val\_AM|14756|Amplitude modulation.|
| :- | :- | :- |
|DAQmx\_Val\_FM|14757|Frequency modulation.|
|DAQmx\_Val\_None|10230|No modulation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_FMDeviation**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the FM deviation in hertz per volt when [DAQmx_AO_FuncGen_ModulationType](#chmtopic241) is DAQmx\_Val\_FM.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Output General Properties

# Output Configuration

# **DAQmx\_AO\_OutputImpedance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the impedance of the analog output stage of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_LoadImpedance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the load impedance connected to the analog output channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_IdleOutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the channel when no generation is in progress.|

**Valid values**

|DAQmx\_Val\_ZeroVolts|12526|Generate 0 V.|
| :- | :- | :- |
|DAQmx\_Val\_HighImpedance|12527|Set the channel to high-impedance, effectively disconnecting the analog output circuitry from the I/O connector.|
|DAQmx\_Val\_MaintainExistingValue|12528|Continue generating the current value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the terminal configuration of the channel.|

**Valid values**

|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|
| :- | :- | :- |
|DAQmx\_Val\_Diff|10106|Differential.|
|DAQmx\_Val\_PseudoDiff|12529|Pseudodifferential.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Common\_Mode\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the common-mode offset of the AO channel. Use the property only when Terminal Configuration is set to Differential.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Dac

# **DAQmx\_AO\_ResolutionUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AO_Resolution](#chmtopic249).|

**Valid values**

|DAQmx\_Val\_Bits|10109|Bits.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Resolution**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the resolution of the digital-to-analog converter of the channel. This value is in the units you specify with [DAQmx_AO_ResolutionUnits](#chmtopic248).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Range

# **DAQmx\_AO\_DAC\_Rng\_High**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the output range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Rng\_Low**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the output range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Reference Voltage

# **DAQmx\_AO\_DAC\_Ref\_ConnToGnd**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to ground the internal DAC reference. Grounding the internal DAC reference has the effect of grounding all analog output channels and stopping waveform generation across all analog output channels regardless of whether the channels belong to the current task. You can ground the internal DAC reference only when [DAQmx_AO_DAC_Ref_Src](#chmtopic254) is DAQmx\_Val\_Internal and [DAQmx_AO_DAC_Ref_AllowConnToGnd](#chmtopic253) is TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_AllowConnToGnd**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to allow grounding the internal DAC reference at run time. You must set this property to TRUE and set [DAQmx_AO_DAC_Ref_Src](#chmtopic254) to DAQmx\_Val\_Internal before you can set [DAQmx_AO_DAC_Ref_ConnToGnd](#chmtopic252) to TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of the DAC reference voltage. The value of this voltage source determines the full-scale value of the DAC.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Internal to the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|External to the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_ExtSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source of the DAC reference voltage if [DAQmx_AO_DAC_Ref_Src](#chmtopic254) is DAQmx\_Val\_External. The valid sources for this signal vary by device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_Val**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts the value of the DAC reference voltage. This voltage determines the full-scale range of the DAC. Smaller reference voltages result in smaller ranges, but increased resolution.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Offset Voltage

# **DAQmx\_AO\_DAC\_Offset\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of the DAC offset voltage. The value of this voltage source determines the full-scale value of the DAC.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Internal to the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|External to the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Offset\_ExtSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source of the DAC offset voltage if [DAQmx_AO_DAC_Offset_Src](#chmtopic257) is DAQmx\_Val\_External. The valid sources for this signal vary by device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Offset\_Val**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts the value of the DAC offset voltage. To achieve best accuracy, the DAC offset value should be hand calibrated.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_ReglitchEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable reglitching. The output of a DAC normally glitches whenever the DAC is updated with a new value. The amount of glitching differs from code to code and is generally largest at major code transitions. Reglitching generates uniform glitch energy at each code transition and provides for more uniform glitches. Uniform glitch energy makes it easier to filter out the noise introduced from glitching during spectrum analysis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Filter

# **DAQmx\_AO\_FilterDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time between when the sample is written by the host device and when the sample is output by the DAC. This value is in the units you specify with [DAQmx_AO_FilterDelayUnits](#chmtopic262).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FilterDelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AO_FilterDelay](#chmtopic261) and [DAQmx_AO_FilterDelayAdjustment](#chmtopic263).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_SampleClkPeriods|10286|Sample Clock Periods.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FilterDelayAdjustment**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies an additional amount of time to wait between when the sample is written by the host device and when the sample is output by the DAC. This delay adjustment is in addition to the value indicated by [DAQmx_AO_FilterDelay](#chmtopic261). This delay adjustment is in the units you specify with [DAQmx_AO_FilterDelayUnits](#chmtopic262).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Advanced

# Gain

# **DAQmx\_AO\_Gain**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in decibels the gain factor to apply to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Output Data Transfer And Memory

# **DAQmx\_AO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory directly after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DataXferMech**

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
# **DAQmx\_AO\_DataXferReqCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies under what condition to transfer data from the buffer to the onboard memory of the device.|

**Valid values**

|DAQmx\_Val\_OnBrdMemEmpty|10235|Transfer data to the device only when there is no data in the onboard memory of the device.|
| :- | :- | :- |
|DAQmx\_Val\_OnBrdMemHalfFullOrLess|10239|Transfer data to the device any time the onboard memory is less than half full.|
|DAQmx\_Val\_OnBrdMemNotFull|10242|Transfer data to the device any time the onboard memory of the device is not full.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Device Scaling Coefficients

# **DAQmx\_AO\_DevScalingCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the coefficients of a linear equation that NI-DAQmx uses to scale values from a voltage to the native format of the device. Each element of the array corresponds to a term of the equation. The first element of the array corresponds to the y-intercept, and the second element corresponds to the slope. Scaling coefficients do not account for any custom scales that may be applied to the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AO\_EnhancedImageRejectionEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the DAC interpolation filter. Disable the interpolation filter to improve DAC signal-to-noise ratio at the expense of degraded image rejection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Input

# **DAQmx\_DI\_InvertLines**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to invert the lines in the channel. If you set this property to TRUE, the lines are at high logic when off and at low logic when on.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_NumLines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of digital lines in the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Digital Input Digital Filter

# **DAQmx\_DI\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the digital filter for the line(s) or port(s). You can enable the filter on a line-by-line basis. You do not have to enable the filter for all lines in a channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes as a valid high or low state transition.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_DigFltr\_EnableBusMode**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable bus mode for digital filtering. If you set this property to TRUE, NI-DAQmx treats all lines that use common filtering settings as a bus. If any line in the bus has jitter, all lines in the bus hold state until the entire bus stabilizes, or until 2 times the minimum pulse width elapses. If you set this property to FALSE, NI-DAQmx filters all lines individually. Jitter in one line does not affect other lines.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Input Timebase

# **DAQmx\_DI\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Input Digital Synchronization

# **DAQmx\_DI\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_Tristate**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to tristate the lines in the channel. If you set this property to TRUE, NI-DAQmx tristates the lines in the channel. If you set this property to FALSE, NI-DAQmx does not modify the configuration of the lines even if the lines were previously tristated. Set this property to FALSE to read lines in other tasks or to read output-only lines.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_LogicFamily**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic family to use for acquisition. A logic family corresponds to voltage thresholds that are compatible with a group of voltage standards. Refer to the device documentation for information on the logic high and logic low voltages for these logic families.|

**Valid values**

|DAQmx\_Val\_2point5V|14620|Compatible with 2.5 V CMOS signals.|
| :- | :- | :- |
|DAQmx\_Val\_3point3V|14621|Compatible with LVTTL signals.|
|DAQmx\_Val\_5V|14619|Compatible with TTL and 5 V CMOS signals.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Input General Properties

# Digital Input Advanced

# Digital Input Data Transfer And Memory

# **DAQmx\_DI\_DataXferMech**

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
# **DAQmx\_DI\_DataXferReqCond**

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
# **DAQmx\_DI\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DI\_AcquireOn**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the sample clock to acquire samples.|

**Valid values**

|DAQmx\_Val\_SampClkActiveEdge|14617|Active edges.|
| :- | :- | :- |
|DAQmx\_Val\_SampClkInactiveEdge|14618|Inactive edges.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Output

# **DAQmx\_DO\_OutputDriveType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the drive type for digital output channels.|

**Valid values**

|DAQmx\_Val\_ActiveDrive|12573|Drive the output pin to approximately 0 V for logic low and +3.3 V or +5 V, depending on the device, for logic high.|
| :- | :- | :- |
|DAQmx\_Val\_OpenCollector|12574|Drive the output pin to 0 V for logic low. For logic high, the output driver assumes a high-impedance state and does not drive a voltage.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_InvertLines**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to invert the lines in the channel. If you set this property to TRUE, the lines are at high logic when off and at low logic when on.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_NumLines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of digital lines in the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_DO\_Tristate**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to stop driving the channel and set it to a high-impedance state. You must commit the task for this setting to take effect.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Line States

# **DAQmx\_DO\_LineStates\_StartState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task starts.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LineStates\_PausedState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task pauses.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LineStates\_DoneState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task completes execution.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LogicFamily**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic family to use for generation. A logic family corresponds to voltage thresholds that are compatible with a group of voltage standards. Refer to the device documentation for information on the logic high and logic low voltages for these logic families.|

**Valid values**

|DAQmx\_Val\_2point5V|14620|Compatible with 2.5 V CMOS signals.|
| :- | :- | :- |
|DAQmx\_Val\_3point3V|14621|Compatible with LVTTL signals.|
|DAQmx\_Val\_5V|14619|Compatible with TTL and 5 V CMOS signals.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Overcurrent

# **DAQmx\_DO\_Overcurrent\_Limit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the current threshold in Amperes for the channel. A value of 0 means the channel observes no limit. Devices can monitor only a finite number of current thresholds simultaneously. If you attempt to monitor additional thresholds, NI-DAQmx returns an error.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_Overcurrent\_AutoReenable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to automatically reenable channels after they no longer exceed the current limit specified by [DAQmx_DO_Overcurrent_Limit](#chmtopic297).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_Overcurrent\_ReenablePeriod**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the delay in seconds between the time a channel no longer exceeds the current limit and the reactivation of that channel, if [DAQmx_DO_Overcurrent_AutoReenable](#chmtopic298) is TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Output General Properties

# Digital Output Advanced

# Digital Output Data Transfer And Memory

# **DAQmx\_DO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_DataXferMech**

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
# **DAQmx\_DO\_DataXferReqCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies under what condition to transfer data from the buffer to the onboard memory of the device.|

**Valid values**

|DAQmx\_Val\_OnBrdMemEmpty|10235|Transfer data to the device only when there is no data in the onboard memory of the device.|
| :- | :- | :- |
|DAQmx\_Val\_OnBrdMemHalfFullOrLess|10239|Transfer data to the device any time the onboard memory is less than half full.|
|DAQmx\_Val\_OnBrdMemNotFull|10242|Transfer data to the device any time the onboard memory of the device is not full.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_GenerateOn**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the sample clock to generate samples.|

**Valid values**

|DAQmx\_Val\_SampClkActiveEdge|14617|Active edges.|
| :- | :- | :- |
|DAQmx\_Val\_SampClkInactiveEdge|14618|Inactive edges.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Input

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
# Counter Output

# **DAQmx\_CO\_OutputType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates how to define pulses generated on the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Pulse\_Time|10269|Generate pulses defined by the time the pulse is at a low state and the time the pulse is at a high state.|
| :- | :- | :- |
|DAQmx\_Val\_Pulse\_Freq|10119|Generate digital pulses defined by frequency and duty cycle.|
|DAQmx\_Val\_Pulse\_Ticks|10268|Generate digital pulses defined by the number of timebase ticks that the pulse is at a low state and the number of timebase ticks that the pulse is at a high state.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Counter Output Pulse

# **DAQmx\_CO\_Pulse\_IdleState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the resting state of the output terminal.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies on which terminal to generate pulses.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Pulse Time

# **DAQmx\_CO\_Pulse\_Time\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units in which to define high and low pulse time.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_HighTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time that the pulse is at a high voltage. This value is in the units you specify with [DAQmx_CO_Pulse_Time_Units](#chmtopic558) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_LowTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time that the pulse is at a low voltage. This value is in the units you specify with [DAQmx_CO_Pulse_Time_Units](#chmtopic558) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Time\_InitialDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Pulse Frequency

# **DAQmx\_CO\_Pulse\_DutyCyc**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the duty cycle of the pulses. The duty cycle of a signal is the width of the pulse divided by period. NI-DAQmx uses this ratio and the pulse frequency to determine the width of the pulses and the delay between pulses.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units in which to define pulse frequency.|

**Valid values**

|DAQmx\_Val\_Hz|10373|Hertz.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the pulses to generate. This value is in the units you specify with [DAQmx_CO_Pulse_Freq_Units](#chmtopic563) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq\_InitialDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Pulse Ticks

# **DAQmx\_CO\_Pulse\_HighTicks**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks the pulse is high.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_LowTicks**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks the pulse is low.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Ticks\_InitialDelay**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output General Properties

# Counter Output Timebase

# **DAQmx\_CO\_CtrTimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the timebase to use for the counter. Typically, NI-DAQmx uses one of the internal counter timebases when generating pulses. Use this property to specify an external timebase and produce custom pulse widths that are not possible using the internal timebases.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in Hertz the frequency of the counter timebase. Specifying the rate of a counter timebase allows you to define output pulses in seconds rather than in ticks of the timebase. If you use an external timebase and do not specify the rate, you can define output pulses only in ticks of the timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseActiveEdge**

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
# Counter Output Digital Filter

# **DAQmx\_CO\_CtrTimebase\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebase\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Counter Timebase

# **DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Counter Digital Synchronization

# **DAQmx\_CO\_CtrTimebase\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output More

# **DAQmx\_CO\_Count**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the current value of the count register.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_OutputState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the current state of the output terminal of the counter.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_AutoIncrCnt**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies a number of timebase ticks by which to increase the time spent in the idle state for each successive pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseMasterTimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor for an external counter timebase. You can divide the counter timebase in order to generate slower signals without causing the count register to roll over.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_PulseDone**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the task completed pulse generation. Use this value for retriggerable pulse generation when you need to determine if the device generated the current pulse. For retriggerable tasks, when you query this property, NI-DAQmx resets it to FALSE.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_EnableInitialDelayOnRetrigger**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the initial delay to retriggered pulse trains.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Advanced

# **DAQmx\_CO\_ConstrainedGenMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies constraints to apply when the counter generates pulses. Constraining the counter reduces the device resources required for counter operation. Constraining the counter can also allow additional analog or counter tasks on the device to run concurrently. For continuous counter tasks, NI-DAQmx consumes no device resources when the counter is constrained. For finite counter tasks, resource use increases with the frequency regardless of the constraint mode. However, fixed frequency constraints significantly reduce resource usage, and fixed duty cycle constraint marginally reduces it.|

**Valid values**

|DAQmx\_Val\_Unconstrained|14708|Counter has no restrictions on pulse generation.|
| :- | :- | :- |
|DAQmx\_Val\_FixedHighFreq|14709|Pulse frequency must be above 7.63 Hz and cannot change while the task runs. In this mode, the duty cycle has 8 bits of resolution.|
|DAQmx\_Val\_FixedLowFreq|14710|Pulse frequency must be below 366.21 Hz and cannot change while the task runs. In this mode, the duty cycle has 16 bits of resolution.|
|DAQmx\_Val\_Fixed50PercentDutyCycle|14711|Pulse duty cycle must be 50 percent. The frequency can change while the task runs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Data Transfer And Memory

# **DAQmx\_CO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory directly after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_DataXferMech**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the data transfer mode for the device. For buffered operations, use DMA or USB Bulk. For non-buffered operations, use Polled.|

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
# **DAQmx\_CO\_DataXferReqCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies under what condition to transfer data from the buffer to the onboard memory of the device.|

**Valid values**

|DAQmx\_Val\_OnBrdMemEmpty|10235|Transfer data to the device only when there is no data in the onboard memory of the device.|
| :- | :- | :- |
|DAQmx\_Val\_OnBrdMemHalfFullOrLess|10239|Transfer data to the device any time the onboard memory is less than half full.|
|DAQmx\_Val\_OnBrdMemNotFull|10242|Transfer data to the device any time the onboard memory of the device is not full.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Prescaler**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor to apply to the signal you connect to the counter source terminal. Pulse generations defined by frequency or time take this setting into account, but pulse generations defined by ticks do not. You should use a prescaler only when you connect an external signal to the counter source terminal and when that signal has a higher frequency than the fastest onboard timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_RdyForNewVal**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the counter is ready for new continuous pulse train values.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# General Properties

# **DAQmx\_ChanType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the type of the virtual channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_AI|10100|Analog input channel.|
| :- | :- | :- |
|DAQmx\_Val\_AO|10102|Analog output channel.|
|DAQmx\_Val\_DI|10151|Digital input channel.|
|DAQmx\_Val\_DO|10153|Digital output channel.|
|DAQmx\_Val\_CI|10131|Counter input channel.|
|DAQmx\_Val\_CO|10132|Counter output channel.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_PhysicalChanName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of the physical channel upon which this virtual channel is based.|

You can get/set this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
# **DAQmx\_ChanDescr**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a user-defined description for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_ChanIsGlobal**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the channel is a global channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_Chan\_SyncUnlockBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the action to take if the target loses its synchronization to the grand master.|

**Valid values**

|DAQmx\_Val\_StopTaskAndError|15862|Stop task and return an error.|
| :- | :- | :- |
|DAQmx\_Val\_IgnoreLostSyncLock|16129|Ignore the loss of synchronization and do nothing.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
