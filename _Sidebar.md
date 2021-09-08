# Table of Contents

## [Home](https://github.com/ni/grpc-device/wiki)

<a href="https://github.com/ni/grpc-device#downloading-a-release">Creating and Setting Up a gRPC Server</a>

<a href="Server-Security-Support">Server Security Support</a>

<a href="Creating-a-gRPC-Client">Creating a gRPC Client</a>

<a href="gRPC-Client-Examples">gRPC Client Examples</a>

<a href="Session-Utilities-API-Reference">Session Utilities API Reference</a>

<a href="Driver-Documentation">Driver Documentation</a>

<details>
        <summary><a href="C-API-Documentation">C API Docs</a></summary>
        <blockquote>
                <!--  --------------NI-DAQMX details block------------------- -->
                <details>
                        <summary><a href="NI-DAQMX-C-Function-Reference">NI-DAQmx</a></summary>
                        <blockquote>
<details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control">Task Configuration And Control</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxAddGlobalChansToTask">DAQmxAddGlobalChansToTask</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxClearTask">DAQmxClearTask</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxConfigureLogging">DAQmxConfigureLogging</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxCreateTask">DAQmxCreateTask</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxIsTaskDone">DAQmxIsTaskDone</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxStartTask">DAQmxStartTask</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxStartNewFile">DAQmxStartNewFile</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxStopTask">DAQmxStopTask</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxWaitUntilTaskDone">DAQmxWaitUntilTaskDone</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#events">Events</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterDoneEvent">DAQmxRegisterDoneEvent</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterEveryNSamplesEvent">DAQmxRegisterEveryNSamplesEvent</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterSignalEvent">DAQmxRegisterSignalEvent</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#advanced">Advanced</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxGetNthTaskChannel">DAQmxGetNthTaskChannel</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxGetNthTaskDevice">DAQmxGetNthTaskDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxTaskControl">DAQmxTaskControl</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation">Channel Configuration And Creation</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_analog_input_channels">Create Analog Input Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIAccelChan">DAQmxCreateAIAccelChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIAccel4WireDCVoltageChan">DAQmxCreateAIAccel4WireDCVoltageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIAccelChargeChan">DAQmxCreateAIAccelChargeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIBridgeChan">DAQmxCreateAIBridgeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIChargeChan">DAQmxCreateAIChargeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAICurrentChan">DAQmxCreateAICurrentChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAICurrentRMSChan">DAQmxCreateAICurrentRMSChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIForceBridgePolynomialChan">DAQmxCreateAIForceBridgePolynomialChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIForceBridgeTableChan">DAQmxCreateAIForceBridgeTableChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIForceBridgeTwoPointLinChan">DAQmxCreateAIForceBridgeTwoPointLinChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIForceIEPEChan">DAQmxCreateAIForceIEPEChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIFreqVoltageChan">DAQmxCreateAIFreqVoltageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIMicrophoneChan">DAQmxCreateAIMicrophoneChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPressureBridgePolynomialChan">DAQmxCreateAIPressureBridgePolynomialChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPressureBridgeTableChan">DAQmxCreateAIPressureBridgeTableChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPressureBridgeTwoPointLinChan">DAQmxCreateAIPressureBridgeTwoPointLinChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIResistanceChan">DAQmxCreateAIResistanceChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIRosetteStrainGageChan">DAQmxCreateAIRosetteStrainGageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIRTDChan">DAQmxCreateAIRTDChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIStrainGageChan">DAQmxCreateAIStrainGageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAITempBuiltInSensorChan">DAQmxCreateAITempBuiltInSensorChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIThrmcplChan">DAQmxCreateAIThrmcplChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIThrmstrChanIex">DAQmxCreateAIThrmstrChanIex</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIThrmstrChanVex">DAQmxCreateAIThrmstrChanVex</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAITorqueBridgePolynomialChan">DAQmxCreateAITorqueBridgePolynomialChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAITorqueBridgeTableChan">DAQmxCreateAITorqueBridgeTableChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAITorqueBridgeTwoPointLinChan">DAQmxCreateAITorqueBridgeTwoPointLinChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIVelocityIEPEChan">DAQmxCreateAIVelocityIEPEChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIVoltageChan">DAQmxCreateAIVoltageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIVoltageRMSChan">DAQmxCreateAIVoltageRMSChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIVoltageChanWithExcit">DAQmxCreateAIVoltageChanWithExcit</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPosEddyCurrProxProbeChan">DAQmxCreateAIPosEddyCurrProxProbeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPosLVDTChan">DAQmxCreateAIPosLVDTChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAIPosRVDTChan">DAQmxCreateAIPosRVDTChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_teds_analog_input_channels">Create TEDS Analog Input Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIAccelChan">DAQmxCreateTEDSAIAccelChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAICurrentChan">DAQmxCreateTEDSAICurrentChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIBridgeChan">DAQmxCreateTEDSAIBridgeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIForceBridgeChan">DAQmxCreateTEDSAIForceBridgeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIForceIEPEChan">DAQmxCreateTEDSAIForceIEPEChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIMicrophoneChan">DAQmxCreateTEDSAIMicrophoneChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIPressureBridgeChan">DAQmxCreateTEDSAIPressureBridgeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIResistanceChan">DAQmxCreateTEDSAIResistanceChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIRTDChan">DAQmxCreateTEDSAIRTDChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIStrainGageChan">DAQmxCreateTEDSAIStrainGageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIThrmcplChan">DAQmxCreateTEDSAIThrmcplChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIThrmstrChanIex">DAQmxCreateTEDSAIThrmstrChanIex</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIThrmstrChanVex">DAQmxCreateTEDSAIThrmstrChanVex</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAITorqueBridgeChan">DAQmxCreateTEDSAITorqueBridgeChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIVoltageChan">DAQmxCreateTEDSAIVoltageChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIVoltageChanWithExcit">DAQmxCreateTEDSAIVoltageChanWithExcit</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIPosLVDTChan">DAQmxCreateTEDSAIPosLVDTChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateTEDSAIPosRVDTChan">DAQmxCreateTEDSAIPosRVDTChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_analog_output_channel">Create Analog Output Channel</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAOCurrentChan">DAQmxCreateAOCurrentChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAOFuncGenChan">DAQmxCreateAOFuncGenChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateAOVoltageChan">DAQmxCreateAOVoltageChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_digital_input_channels">Create Digital Input Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateDIChan">DAQmxCreateDIChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_digital_output_channels">Create Digital Output Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateDOChan">DAQmxCreateDOChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_counter_input_channels">Create Counter Input Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIAngVelocityChan">DAQmxCreateCIAngVelocityChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCICountEdgesChan">DAQmxCreateCICountEdgesChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIDutyCycleChan">DAQmxCreateCIDutyCycleChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIFreqChan">DAQmxCreateCIFreqChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCILinVelocityChan">DAQmxCreateCILinVelocityChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIPeriodChan">DAQmxCreateCIPeriodChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIPulseChanFreq">DAQmxCreateCIPulseChanFreq</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIPulseChanTicks">DAQmxCreateCIPulseChanTicks</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIPulseChanTime">DAQmxCreateCIPulseChanTime</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIPulseWidthChan">DAQmxCreateCIPulseWidthChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCISemiPeriodChan">DAQmxCreateCISemiPeriodChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCITwoEdgeSepChan">DAQmxCreateCITwoEdgeSepChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCILinEncoderChan">DAQmxCreateCILinEncoderChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIAngEncoderChan">DAQmxCreateCIAngEncoderChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCIGPSTimestampChan">DAQmxCreateCIGPSTimestampChan</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#create_counter_output_channels">Create Counter Output Channels</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCOPulseChanFreq">DAQmxCreateCOPulseChanFreq</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCOPulseChanTicks">DAQmxCreateCOPulseChanTicks</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Configuration-And-Creation#DAQmxCreateCOPulseChanTime">DAQmxCreateCOPulseChanTime</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing">Timing</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgBurstHandshakingTimingExportClock">DAQmxCfgBurstHandshakingTimingExportClock</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgBurstHandshakingTimingImportClock">DAQmxCfgBurstHandshakingTimingImportClock</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgChangeDetectionTiming">DAQmxCfgChangeDetectionTiming</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgHandshakingTiming">DAQmxCfgHandshakingTiming</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgImplicitTiming">DAQmxCfgImplicitTiming</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgPipelinedSampClkTiming">DAQmxCfgPipelinedSampClkTiming</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing#DAQmxCfgSampClkTiming">DAQmxCfgSampClkTiming</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering">Triggering</a></summary>
                                <ul>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#start_trigger">Start Trigger</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgEdgeStartTrig">DAQmxCfgAnlgEdgeStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgMultiEdgeStartTrig">DAQmxCfgAnlgMultiEdgeStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgWindowStartTrig">DAQmxCfgAnlgWindowStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgDigEdgeStartTrig">DAQmxCfgDigEdgeStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgDigPatternStartTrig">DAQmxCfgDigPatternStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgTimeStartTrig">DAQmxCfgTimeStartTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxDisableStartTrig">DAQmxDisableStartTrig</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#reference_trigger">Reference Trigger</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgEdgeRefTrig">DAQmxCfgAnlgEdgeRefTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgMultiEdgeRefTrig">DAQmxCfgAnlgMultiEdgeRefTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgAnlgWindowRefTrig">DAQmxCfgAnlgWindowRefTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgDigEdgeRefTrig">DAQmxCfgDigEdgeRefTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgDigPatternRefTrig">DAQmxCfgDigPatternRefTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxDisableRefTrig">DAQmxDisableRefTrig</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#advanced_trigger">Advanced Trigger</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxCfgDigEdgeAdvTrig">DAQmxCfgDigEdgeAdvTrig</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxDisableAdvTrig">DAQmxDisableAdvTrig</a></li>
                                        </ul></details></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxSendSoftwareTrigger">DAQmxSendSoftwareTrigger</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#DAQmxWaitForValidTimestamp">DAQmxWaitForValidTimestamp</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions">Read Functions</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadAnalogF64">DAQmxReadAnalogF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadAnalogScalarF64">DAQmxReadAnalogScalarF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadBinaryI16">DAQmxReadBinaryI16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadBinaryI32">DAQmxReadBinaryI32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadBinaryU16">DAQmxReadBinaryU16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadBinaryU32">DAQmxReadBinaryU32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterF64">DAQmxReadCounterF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterF64Ex">DAQmxReadCounterF64Ex</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterScalarF64">DAQmxReadCounterScalarF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterScalarU32">DAQmxReadCounterScalarU32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterU32">DAQmxReadCounterU32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCounterU32Ex">DAQmxReadCounterU32Ex</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrFreq">DAQmxReadCtrFreq</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrFreqScalar">DAQmxReadCtrFreqScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrTicks">DAQmxReadCtrTicks</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrTicksScalar">DAQmxReadCtrTicksScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrTime">DAQmxReadCtrTime</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadCtrTimeScalar">DAQmxReadCtrTimeScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadDigitalLines">DAQmxReadDigitalLines</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadDigitalScalarU32">DAQmxReadDigitalScalarU32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadDigitalU8">DAQmxReadDigitalU8</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadDigitalU16">DAQmxReadDigitalU16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadDigitalU32">DAQmxReadDigitalU32</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#advanced">Advanced</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxGetNthTaskReadChannel">DAQmxGetNthTaskReadChannel</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Functions#DAQmxReadRaw">DAQmxReadRaw</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions">Write Functions</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteAnalogF64">DAQmxWriteAnalogF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteAnalogScalarF64">DAQmxWriteAnalogScalarF64</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteBinaryI16">DAQmxWriteBinaryI16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteBinaryU16">DAQmxWriteBinaryU16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrFreq">DAQmxWriteCtrFreq</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrFreqScalar">DAQmxWriteCtrFreqScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrTicks">DAQmxWriteCtrTicks</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrTicksScalar">DAQmxWriteCtrTicksScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrTime">DAQmxWriteCtrTime</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteCtrTimeScalar">DAQmxWriteCtrTimeScalar</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteDigitalLines">DAQmxWriteDigitalLines</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteDigitalScalarU32">DAQmxWriteDigitalScalarU32</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteDigitalU8">DAQmxWriteDigitalU8</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteDigitalU16">DAQmxWriteDigitalU16</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteDigitalU32">DAQmxWriteDigitalU32</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#advanced">Advanced</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Functions#DAQmxWriteRaw">DAQmxWriteRaw</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Hardware-Signals">Export Hardware Signals</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Hardware-Signals#DAQmxExportSignal">DAQmxExportSignal</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration">Scale Configuration</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration#DAQmxCalculateReversePolyCoeff">DAQmxCalculateReversePolyCoeff</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration#DAQmxCreateLinScale">DAQmxCreateLinScale</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration#DAQmxCreateMapScale">DAQmxCreateMapScale</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration#DAQmxCreatePolynomialScale">DAQmxCreatePolynomialScale</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Configuration#DAQmxCreateTableScale">DAQmxCreateTableScale</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Internal-Buffer-Configuration">Internal Buffer Configuration</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Internal-Buffer-Configuration#DAQmxCfgInputBuffer">DAQmxCfgInputBuffer</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Internal-Buffer-Configuration#DAQmxCfgOutputBuffer">DAQmxCfgOutputBuffer</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions">Advanced Functions</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#real-time">Real-Time</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxWaitForNextSampleClock">DAQmxWaitForNextSampleClock</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#signal_routing">Signal Routing</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxConnectTerms">DAQmxConnectTerms</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxDisconnectTerms">DAQmxDisconnectTerms</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxTristateOutputTerm">DAQmxTristateOutputTerm</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#device_control">Device Control</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxResetDevice">DAQmxResetDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSelfTestDevice">DAQmxSelfTestDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxCfgWatchdogAOExpirStates">DAQmxCfgWatchdogAOExpirStates</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxCfgWatchdogCOExpirStates">DAQmxCfgWatchdogCOExpirStates</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxCfgWatchdogDOExpirStates">DAQmxCfgWatchdogDOExpirStates</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxControlWatchdogTask">DAQmxControlWatchdogTask</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxCreateWatchdogTimerTask">DAQmxCreateWatchdogTimerTask</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxCreateWatchdogTimerTaskEx">DAQmxCreateWatchdogTimerTaskEx</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#calibration">Calibration</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxGetAIChanCalCalDate">DAQmxGetAIChanCalCalDate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxGetAIChanCalExpDate">DAQmxGetAIChanCalExpDate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSelfCal">DAQmxSelfCal</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSetAIChanCalCalDate">DAQmxSetAIChanCalCalDate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSetAIChanCalExpDate">DAQmxSetAIChanCalExpDate</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#storage">Storage</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxDeleteSavedGlobalChan">DAQmxDeleteSavedGlobalChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxDeleteSavedScale">DAQmxDeleteSavedScale</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxDeleteSavedTask">DAQmxDeleteSavedTask</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSaveGlobalChan">DAQmxSaveGlobalChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSaveScale">DAQmxSaveScale</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxSaveTask">DAQmxSaveTask</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#teds">TEDS</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxClearTEDS">DAQmxClearTEDS</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxConfigureTEDS">DAQmxConfigureTEDS</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxWriteToTEDSFromArray">DAQmxWriteToTEDSFromArray</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxWriteToTEDSFromFile">DAQmxWriteToTEDSFromFile</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#network_daq_functions">Network DAQ Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxAddNetworkDevice">DAQmxAddNetworkDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxDeleteNetworkDevice">DAQmxDeleteNetworkDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxReserveNetworkDevice">DAQmxReserveNetworkDevice</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxUnreserveNetworkDevice">DAQmxUnreserveNetworkDevice</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#cDAQ_sync_functions">CDAQ Sync Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxAddCDAQSyncConnection">DAQmxAddCDAQSyncConnection</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxAreConfiguredCDAQSyncPortsDisconnected">DAQmxAreConfiguredCDAQSyncPortsDisconnected</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxAutoConfigureCDAQSyncConnections">DAQmxAutoConfigureCDAQSyncConnections</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxGetAutoConfiguredCDAQSyncConnections">DAQmxGetAutoConfiguredCDAQSyncConnections</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxGetDisconnectedCDAQSyncConnections">DAQmxGetDisconnectedCDAQSyncConnections</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Advanced-Functions#DAQmxRemoveCDAQSyncConnection">DAQmxRemoveCDAQSyncConnection</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration">System Configuration</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxGetAnalogPowerUpStates">DAQmxGetAnalogPowerUpStates</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxGetDigitalLogicFamilyPowerUpState">DAQmxGetDigitalLogicFamilyPowerUpState</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxGetDigitalPowerUpStates">DAQmxGetDigitalPowerUpStates</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxGetDigitalPullUpPullDownStates">DAQmxGetDigitalPullUpPullDownStates</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxSetAnalogPowerUpStates">DAQmxSetAnalogPowerUpStates</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxSetDigitalLogicFamilyPowerUpState">DAQmxSetDigitalLogicFamilyPowerUpState</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxSetDigitalPowerUpStates">DAQmxSetDigitalPowerUpStates</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Configuration#DAQmxSetDigitalPullUpPullDownStates">DAQmxSetDigitalPullUpPullDownStates</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Error-Handling">Error Handling</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Error-Handling#DAQmxGetErrorString">DAQmxGetErrorString</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Error-Handling#DAQmxGetExtendedErrorInfo">DAQmxGetExtendedErrorInfo</a></li>
                                </ul>
                        </details>
                                                <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes">Buffer Attributes</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#input">Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#DAQmx_Buf_Input_BufSize">DAQmx_Buf_Input_BufSize</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#DAQmx_Buf_Input_OnbrdBufSize">DAQmx_Buf_Input_OnbrdBufSize</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#output">Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#DAQmx_Buf_Output_BufSize">DAQmx_Buf_Output_BufSize</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Buffer-Attributes#DAQmx_Buf_Output_OnbrdBufSize">DAQmx_Buf_Output_OnbrdBufSize</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes">Calibration Info Attributes</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#self_calibration">Self Calibration</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_SelfCal_Supported">DAQmx_SelfCal_Supported</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_SelfCal_LastTemp">DAQmx_SelfCal_LastTemp</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#external_calibration">External Calibration</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_ExtCal_RecommendedInterval">DAQmx_ExtCal_RecommendedInterval</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_ExtCal_LastTemp">DAQmx_ExtCal_LastTemp</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#user-defined_information">User-Defined Information</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_Cal_UserDefinedInfo">DAQmx_Cal_UserDefinedInfo</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_Cal_UserDefinedInfo_MaxSize">DAQmx_Cal_UserDefinedInfo_MaxSize</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#more">More</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_Cal_DevTemp">DAQmx_Cal_DevTemp</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_Cal_AccConnectionCount">DAQmx_Cal_AccConnectionCount</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Calibration-Info-Attributes#DAQmx_Cal_RecommendedAccConnectionCountLimit">DAQmx_Cal_RecommendedAccConnectionCountLimit</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes">Channel Attributes</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input">Analog Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Max">DAQmx_AI_Max</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Min">DAQmx_AI_Min</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_CustomScaleName">DAQmx_AI_CustomScaleName</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_MeasType">DAQmx_AI_MeasType</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_voltage">Voltage</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Voltage_Units">DAQmx_AI_Voltage_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Voltage_dBRef">DAQmx_AI_Voltage_dBRef</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#ac_rms_voltage">AC RMS Voltage</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Voltage_ACRMS_Units">DAQmx_AI_Voltage_ACRMS_Units</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#temperature">Temperature</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Temp_Units">DAQmx_AI_Temp_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#thermocouple">Thermocouple</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_Type">DAQmx_AI_Thrmcpl_Type</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_ScaleType">DAQmx_AI_Thrmcpl_ScaleType</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_CJCSrc">DAQmx_AI_Thrmcpl_CJCSrc</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_CJCVal">DAQmx_AI_Thrmcpl_CJCVal</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_CJCChan">DAQmx_AI_Thrmcpl_CJCChan</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#rtd">RTD</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RTD_Type">DAQmx_AI_RTD_Type</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RTD_R0">DAQmx_AI_RTD_R0</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#custom">Custom</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RTD_A">DAQmx_AI_RTD_A</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RTD_B">DAQmx_AI_RTD_B</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RTD_C">DAQmx_AI_RTD_C</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#thermistor">Thermistor</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmstr_A">DAQmx_AI_Thrmstr_A</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmstr_B">DAQmx_AI_Thrmstr_B</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmstr_C">DAQmx_AI_Thrmstr_C</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmstr_R1">DAQmx_AI_Thrmstr_R1</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#temperature_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ForceReadFromChan">DAQmx_AI_ForceReadFromChan</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_current">Current</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Current_Units">DAQmx_AI_Current_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#ac_rms_current">AC RMS Current</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Current_ACRMS_Units">DAQmx_AI_Current_ACRMS_Units</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#strain">Strain</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Strain_Units">DAQmx_AI_Strain_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_StrainGage_ForceReadFromChan">DAQmx_AI_StrainGage_ForceReadFromChan</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#strain_gage">Strain Gage</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_StrainGage_GageFactor">DAQmx_AI_StrainGage_GageFactor</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_StrainGage_PoissonRatio">DAQmx_AI_StrainGage_PoissonRatio</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_StrainGage_Cfg">DAQmx_AI_StrainGage_Cfg</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#rosette_strain_gage">Rosette Strain Gage</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RosetteStrainGage_RosetteType">DAQmx_AI_RosetteStrainGage_RosetteType</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RosetteStrainGage_Orientation">DAQmx_AI_RosetteStrainGage_Orientation</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RosetteStrainGage_StrainChans">DAQmx_AI_RosetteStrainGage_StrainChans</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RosetteStrainGage_RosetteMeasType">DAQmx_AI_RosetteStrainGage_RosetteMeasType</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#resistance">Resistance</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Resistance_Units">DAQmx_AI_Resistance_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input_frequency">Frequency</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Freq_Units">DAQmx_AI_Freq_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#frequency_voltage">Voltage</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Freq_ThreshVoltage">DAQmx_AI_Freq_ThreshVoltage</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Freq_Hyst">DAQmx_AI_Freq_Hyst</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_position">Position</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#lvdt">LVDT</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_LVDT_Units">DAQmx_AI_LVDT_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_LVDT_Sensitivity">DAQmx_AI_LVDT_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_LVDT_SensitivityUnits">DAQmx_AI_LVDT_SensitivityUnits</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#rvdt">RVDT</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RVDT_Units">DAQmx_AI_RVDT_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RVDT_Sensitivity">DAQmx_AI_RVDT_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RVDT_SensitivityUnits">DAQmx_AI_RVDT_SensitivityUnits</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#eddy_current_proximity_probe">Eddy Current Proximity Probe</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_EddyCurrentProxProbe_Units">DAQmx_AI_EddyCurrentProxProbe_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_EddyCurrentProxProbe_Sensitivity">DAQmx_AI_EddyCurrentProxProbe_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_EddyCurrentProxProbe_SensitivityUnits">DAQmx_AI_EddyCurrentProxProbe_SensitivityUnits</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#sound_pressure">Sound Pressure</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SoundPressure_MaxSoundPressureLvl">DAQmx_AI_SoundPressure_MaxSoundPressureLvl</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SoundPressure_Units">DAQmx_AI_SoundPressure_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SoundPressure_dBRef">DAQmx_AI_SoundPressure_dBRef</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#microphone">Microphone</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Microphone_Sensitivity">DAQmx_AI_Microphone_Sensitivity</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#acceleration">Acceleration</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_Units">DAQmx_AI_Accel_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_dBRef">DAQmx_AI_Accel_dBRef</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#4_wire_dc_voltage">4 Wire Dc Voltage</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_4WireDCVoltage_Sensitivity">DAQmx_AI_Accel_4WireDCVoltage_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_4WireDCVoltage_SensitivityUnits">DAQmx_AI_Accel_4WireDCVoltage_SensitivityUnits</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#accelerometer">Accelerometer</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_Sensitivity">DAQmx_AI_Accel_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_SensitivityUnits">DAQmx_AI_Accel_SensitivityUnits</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#acceleration_charge">Charge</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_Charge_Sensitivity">DAQmx_AI_Accel_Charge_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Accel_Charge_SensitivityUnits">DAQmx_AI_Accel_Charge_SensitivityUnits</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_velocity">Velocity</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Velocity_Units">DAQmx_AI_Velocity_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#velocity_iepe_sensor">IEPE Sensor</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Velocity_IEPESensor_dBRef">DAQmx_AI_Velocity_IEPESensor_dBRef</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Velocity_IEPESensor_Sensitivity">DAQmx_AI_Velocity_IEPESensor_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Velocity_IEPESensor_SensitivityUnits">DAQmx_AI_Velocity_IEPESensor_SensitivityUnits</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#force">Force</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Force_Units">DAQmx_AI_Force_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#force_iepe_sensor">IEPE Sensor</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Force_IEPESensor_Sensitivity">DAQmx_AI_Force_IEPESensor_Sensitivity</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Force_IEPESensor_SensitivityUnits">DAQmx_AI_Force_IEPESensor_SensitivityUnits</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#pressure">Pressure</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Pressure_Units">DAQmx_AI_Pressure_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#torque">Torque</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Torque_Units">DAQmx_AI_Torque_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#bridge">Bridge</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Units">DAQmx_AI_Bridge_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#scaling_parameters">Scaling Parameters</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ElectricalUnits">DAQmx_AI_Bridge_ElectricalUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_PhysicalUnits">DAQmx_AI_Bridge_PhysicalUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ScaleType">DAQmx_AI_Bridge_ScaleType</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two-point_linear">Two-Point Linear</a></summary>
                                                                <blockquote>
                                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two-point_linear_first">First</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_TwoPointLin_First_ElectricalVal">DAQmx_AI_Bridge_TwoPointLin_First_ElectricalVal</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_TwoPointLin_First_PhysicalVal">DAQmx_AI_Bridge_TwoPointLin_First_PhysicalVal</a></li>
                                                                        </ul></details>
                                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two-point_linear_second">Second</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_TwoPointLin_Second_ElectricalVal">DAQmx_AI_Bridge_TwoPointLin_Second_ElectricalVal</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_TwoPointLin_Second_PhysicalVal">DAQmx_AI_Bridge_TwoPointLin_Second_PhysicalVal</a></li>
                                                                        </ul></details>
                                                                </blockquote></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#bridge_table">Bridge Table</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Table_ElectricalVals">DAQmx_AI_Bridge_Table_ElectricalVals</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Table_PhysicalVals">DAQmx_AI_Bridge_Table_PhysicalVals</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#bridge_polynomial">Bridge Polynomial</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Poly_ForwardCoeff">DAQmx_AI_Bridge_Poly_ForwardCoeff</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Poly_ReverseCoeff">DAQmx_AI_Bridge_Poly_ReverseCoeff</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#charge">Charge</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Charge_Units">DAQmx_AI_Charge_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#teds">TEDS</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Is_TEDS">DAQmx_AI_Is_TEDS</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_TEDS_Units">DAQmx_AI_TEDS_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input_configuration">Input Configuration</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Coupling">DAQmx_AI_Coupling</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Impedance">DAQmx_AI_Impedance</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_TermCfg">DAQmx_AI_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_InputSrc">DAQmx_AI_InputSrc</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#signal_conditioning">Signal Conditioning</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ResistanceCfg">DAQmx_AI_ResistanceCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_LeadWireResistance">DAQmx_AI_LeadWireResistance</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#signal_conditioning_bridge">Bridge</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Cfg">DAQmx_AI_Bridge_Cfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_NomResistance">DAQmx_AI_Bridge_NomResistance</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_InitialVoltage">DAQmx_AI_Bridge_InitialVoltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_InitialRatio">DAQmx_AI_Bridge_InitialRatio</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#shunt_cal">Shunt Cal</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_Enable">DAQmx_AI_Bridge_ShuntCal_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_Select">DAQmx_AI_Bridge_ShuntCal_Select</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_ShuntCalASrc">DAQmx_AI_Bridge_ShuntCal_ShuntCalASrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_GainAdjust">DAQmx_AI_Bridge_ShuntCal_GainAdjust</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_ShuntCalAResistance">DAQmx_AI_Bridge_ShuntCal_ShuntCalAResistance</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_ShuntCalAActualResistance">DAQmx_AI_Bridge_ShuntCal_ShuntCalAActualResistance</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_ShuntCalBResistance">DAQmx_AI_Bridge_ShuntCal_ShuntCalBResistance</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_ShuntCal_ShuntCalBActualResistance">DAQmx_AI_Bridge_ShuntCal_ShuntCalBActualResistance</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#balance">Balance</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Balance_CoarsePot">DAQmx_AI_Bridge_Balance_CoarsePot</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Bridge_Balance_FinePot">DAQmx_AI_Bridge_Balance_FinePot</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#current_shunt_resistor">Current Shunt Resistor</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_CurrentShunt_Loc">DAQmx_AI_CurrentShunt_Loc</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_CurrentShunt_Resistance">DAQmx_AI_CurrentShunt_Resistance</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#excitation">Excitation</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_Sense">DAQmx_AI_Excit_Sense</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_Src">DAQmx_AI_Excit_Src</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_Val">DAQmx_AI_Excit_Val</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#excitation_advanced">Advanced</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_UseForScaling">DAQmx_AI_Excit_UseForScaling</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_UseMultiplexed">DAQmx_AI_Excit_UseMultiplexed</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_ActualVal">DAQmx_AI_Excit_ActualVal</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_DCorAC">DAQmx_AI_Excit_DCorAC</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_VoltageOrCurrent">DAQmx_AI_Excit_VoltageOrCurrent</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Excit_IdleOutputBehavior">DAQmx_AI_Excit_IdleOutputBehavior</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#ac_excitation">AC Excitation</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ACExcit_Freq">DAQmx_AI_ACExcit_Freq</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ACExcit_SyncEnable">DAQmx_AI_ACExcit_SyncEnable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ACExcit_WireMode">DAQmx_AI_ACExcit_WireMode</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#sensor_power">Sensor Power</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SensorPower_Voltage">DAQmx_AI_SensorPower_Voltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SensorPower_Cfg">DAQmx_AI_SensorPower_Cfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SensorPower_Type">DAQmx_AI_SensorPower_Type</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#signal_conditioning_thermocouple">Thermocouple</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_OpenThrmcplDetectEnable">DAQmx_AI_OpenThrmcplDetectEnable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Thrmcpl_LeadOffsetVoltage">DAQmx_AI_Thrmcpl_LeadOffsetVoltage</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Atten">DAQmx_AI_Atten</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ProbeAtten">DAQmx_AI_ProbeAtten</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#lowpass_filter">Filter</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_filter">Analog Filter</a></summary>
                                                                <blockquote>
                                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_lowpass">Analog Lowpass</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_Enable">DAQmx_AI_Lowpass_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_CutoffFreq">DAQmx_AI_Lowpass_CutoffFreq</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#lowpass_advanced">Advanced</a></summary>
                                                                                <blockquote>
                                                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#switched_capacitor">Switched Capacitor</a></summary>
                                                                                        <ul>
                                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_SwitchCap_ClkSrc">DAQmx_AI_Lowpass_SwitchCap_ClkSrc</a></li>
                                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_SwitchCap_ExtClkFreq">DAQmx_AI_Lowpass_SwitchCap_ExtClkFreq</a></li>
                                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_SwitchCap_ExtClkDiv">DAQmx_AI_Lowpass_SwitchCap_ExtClkDiv</a></li>
                                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Lowpass_SwitchCap_OutClkDiv">DAQmx_AI_Lowpass_SwitchCap_OutClkDiv</a></li>
                                                                                        </ul></details>
                                                                                </blockquote></details></li>
                                                                        </ul></details>
                                                                </blockquote></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Enable">DAQmx_AI_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Type">DAQmx_AI_DigFltr_Type</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Response">DAQmx_AI_DigFltr_Response</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Order">DAQmx_AI_DigFltr_Order</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_lowpass">Digital Lowpass</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Lowpass_CutoffFreq">DAQmx_AI_DigFltr_Lowpass_CutoffFreq</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#highpass">Highpass</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Highpass_CutoffFreq">DAQmx_AI_DigFltr_Highpass_CutoffFreq</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#bandpass">Bandpass</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Bandpass_CenterFreq">DAQmx_AI_DigFltr_Bandpass_CenterFreq</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Bandpass_Width">DAQmx_AI_DigFltr_Bandpass_Width</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#notch">Notch</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Notch_CenterFreq">DAQmx_AI_DigFltr_Notch_CenterFreq</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Notch_Width">DAQmx_AI_DigFltr_Notch_Width</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_filter_advanced">Advanced</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DigFltr_Coeff">DAQmx_AI_DigFltr_Coeff</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Filter_Enable">DAQmx_AI_Filter_Enable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Filter_Freq">DAQmx_AI_Filter_Freq</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Filter_Response">DAQmx_AI_Filter_Response</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Filter_Order">DAQmx_AI_Filter_Order</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_FilterDelay">DAQmx_AI_FilterDelay</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_FilterDelayUnits">DAQmx_AI_FilterDelayUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RemoveFilterDelay">DAQmx_AI_RemoveFilterDelay</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_FilterDelayAdjustment">DAQmx_AI_FilterDelayAdjustment</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_AveragingWinSize">DAQmx_AI_AveragingWinSize</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digitizer/adc">Digitizer/adc</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ResolutionUnits">DAQmx_AI_ResolutionUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Resolution">DAQmx_AI_Resolution</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RawSampSize">DAQmx_AI_RawSampSize</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RawSampJustification">DAQmx_AI_RawSampJustification</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ADCTimingMode">DAQmx_AI_ADCTimingMode</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ADCCustomTimingMode">DAQmx_AI_ADCCustomTimingMode</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#dither">Dither</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Dither_Enable">DAQmx_AI_Dither_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#channel_calibration">Channel Calibration</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_HasValidCalInfo">DAQmx_AI_ChanCal_HasValidCalInfo</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_EnableCal">DAQmx_AI_ChanCal_EnableCal</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_ApplyCalIfExp">DAQmx_AI_ChanCal_ApplyCalIfExp</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#calibration_scaling_parameters">Calibration Scaling Parameters</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_ScaleType">DAQmx_AI_ChanCal_ScaleType</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#table">Table</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Table_PreScaledVals">DAQmx_AI_ChanCal_Table_PreScaledVals</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Table_ScaledVals">DAQmx_AI_ChanCal_Table_ScaledVals</a></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#polynomial">Polynomial</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Poly_ForwardCoeff">DAQmx_AI_ChanCal_Poly_ForwardCoeff</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Poly_ReverseCoeff">DAQmx_AI_ChanCal_Poly_ReverseCoeff</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_OperatorName">DAQmx_AI_ChanCal_OperatorName</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Desc">DAQmx_AI_ChanCal_Desc</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#verification">Verification</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Verif_RefVals">DAQmx_AI_ChanCal_Verif_RefVals</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChanCal_Verif_AcqVals">DAQmx_AI_ChanCal_Verif_AcqVals</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#general_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#advanced_range">Range</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Rng_High">DAQmx_AI_Rng_High</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Rng_Low">DAQmx_AI_Rng_Low</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DCOffset">DAQmx_AI_DCOffset</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_Gain">DAQmx_AI_Gain</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_SampAndHold_Enable">DAQmx_AI_SampAndHold_Enable</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#high_accuracy_settings">High Accuracy Settings</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_AutoZeroMode">DAQmx_AI_AutoZeroMode</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#chop">Chop</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_ChopEnable">DAQmx_AI_ChopEnable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_input_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DataXferMaxRate">DAQmx_AI_DataXferMaxRate</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DataXferMech">DAQmx_AI_DataXferMech</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DataXferReqCond">DAQmx_AI_DataXferReqCond</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DataXferCustomThreshold">DAQmx_AI_DataXferCustomThreshold</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_UsbXferReqSize">DAQmx_AI_UsbXferReqSize</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_UsbXferReqCount">DAQmx_AI_UsbXferReqCount</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_MemMapEnable">DAQmx_AI_MemMapEnable</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#compression">Compression</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_RawDataCompressionType">DAQmx_AI_RawDataCompressionType</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#lossy_lsb_removal">Lossy Lsb Removal</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_LossyLSBRemoval_CompressedSampSize">DAQmx_AI_LossyLSBRemoval_CompressedSampSize</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_device_scaling_coefficients">Device Scaling Coefficients</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_DevScalingCoeff">DAQmx_AI_DevScalingCoeff</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_EnhancedAliasRejectionEnable">DAQmx_AI_EnhancedAliasRejectionEnable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_OpenChanDetectEnable">DAQmx_AI_OpenChanDetectEnable</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_limits_fault_detection">Input Limits Fault Detection</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_InputLimitsFaultDetect_UpperLimit">DAQmx_AI_InputLimitsFaultDetect_UpperLimit</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_InputLimitsFaultDetect_LowerLimit">DAQmx_AI_InputLimitsFaultDetect_LowerLimit</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_InputLimitsFaultDetectEnable">DAQmx_AI_InputLimitsFaultDetectEnable</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#power_supply_fault_detection">Power Supply Fault Detection</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_PowerSupplyFaultDetectEnable">DAQmx_AI_PowerSupplyFaultDetectEnable</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#overcurrent_detection">Overcurrent Detection</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AI_OvercurrentDetectEnable">DAQmx_AI_OvercurrentDetectEnable</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_output">Analog Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Max">DAQmx_AO_Max</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Min">DAQmx_AO_Min</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_CustomScaleName">DAQmx_AO_CustomScaleName</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_OutputType">DAQmx_AO_OutputType</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_voltage">Voltage</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Voltage_Units">DAQmx_AO_Voltage_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Voltage_CurrentLimit">DAQmx_AO_Voltage_CurrentLimit</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_current">Current</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Current_Units">DAQmx_AO_Current_Units</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#function_generation">Function Generation</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_Type">DAQmx_AO_FuncGen_Type</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_Freq">DAQmx_AO_FuncGen_Freq</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_Amplitude">DAQmx_AO_FuncGen_Amplitude</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_Offset">DAQmx_AO_FuncGen_Offset</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#square">Square</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_Square_DutyCycle">DAQmx_AO_FuncGen_Square_DutyCycle</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#modulation">Modulation</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_ModulationType">DAQmx_AO_FuncGen_ModulationType</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FuncGen_FMDeviation">DAQmx_AO_FuncGen_FMDeviation</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_output_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_configuration">Output Configuration</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_OutputImpedance">DAQmx_AO_OutputImpedance</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_LoadImpedance">DAQmx_AO_LoadImpedance</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_IdleOutputBehavior">DAQmx_AO_IdleOutputBehavior</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_TermCfg">DAQmx_AO_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Common_Mode_Offset">DAQmx_AO_Common_Mode_Offset</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#dac">Dac</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_ResolutionUnits">DAQmx_AO_ResolutionUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Resolution">DAQmx_AO_Resolution</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#range">Range</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Rng_High">DAQmx_AO_DAC_Rng_High</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Rng_Low">DAQmx_AO_DAC_Rng_Low</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#reference_voltage">Reference Voltage</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Ref_ConnToGnd">DAQmx_AO_DAC_Ref_ConnToGnd</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Ref_AllowConnToGnd">DAQmx_AO_DAC_Ref_AllowConnToGnd</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Ref_Src">DAQmx_AO_DAC_Ref_Src</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Ref_ExtSrc">DAQmx_AO_DAC_Ref_ExtSrc</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Ref_Val">DAQmx_AO_DAC_Ref_Val</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#offset_voltage">Offset Voltage</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Offset_Src">DAQmx_AO_DAC_Offset_Src</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Offset_ExtSrc">DAQmx_AO_DAC_Offset_ExtSrc</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DAC_Offset_Val">DAQmx_AO_DAC_Offset_Val</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_ReglitchEnable">DAQmx_AO_ReglitchEnable</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_filter">Filter</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FilterDelay">DAQmx_AO_FilterDelay</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FilterDelayUnits">DAQmx_AO_FilterDelayUnits</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_FilterDelayAdjustment">DAQmx_AO_FilterDelayAdjustment</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#gain">Gain</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_Gain">DAQmx_AO_Gain</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#analog_output_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_UseOnlyOnBrdMem">DAQmx_AO_UseOnlyOnBrdMem</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DataXferMech">DAQmx_AO_DataXferMech</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DataXferReqCond">DAQmx_AO_DataXferReqCond</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_UsbXferReqSize">DAQmx_AO_UsbXferReqSize</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_UsbXferReqCount">DAQmx_AO_UsbXferReqCount</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_MemMapEnable">DAQmx_AO_MemMapEnable</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_device_scaling_coefficients">Device Scaling Coefficients</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_DevScalingCoeff">DAQmx_AO_DevScalingCoeff</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_AO_EnhancedImageRejectionEnable">DAQmx_AO_EnhancedImageRejectionEnable</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input">Digital Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_InvertLines">DAQmx_DI_InvertLines</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_NumLines">DAQmx_DI_NumLines</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_digital_filter">Digital Filter</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigFltr_Enable">DAQmx_DI_DigFltr_Enable</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigFltr_MinPulseWidth">DAQmx_DI_DigFltr_MinPulseWidth</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigFltr_EnableBusMode">DAQmx_DI_DigFltr_EnableBusMode</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_timebase">Timebase</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigFltr_TimebaseSrc">DAQmx_DI_DigFltr_TimebaseSrc</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigFltr_TimebaseRate">DAQmx_DI_DigFltr_TimebaseRate</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_digital_synchronization">Digital Synchronization</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DigSync_Enable">DAQmx_DI_DigSync_Enable</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_Tristate">DAQmx_DI_Tristate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_LogicFamily">DAQmx_DI_LogicFamily</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_input_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DataXferMech">DAQmx_DI_DataXferMech</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_DataXferReqCond">DAQmx_DI_DataXferReqCond</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_UsbXferReqSize">DAQmx_DI_UsbXferReqSize</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_UsbXferReqCount">DAQmx_DI_UsbXferReqCount</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_MemMapEnable">DAQmx_DI_MemMapEnable</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DI_AcquireOn">DAQmx_DI_AcquireOn</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_output">Digital Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_OutputDriveType">DAQmx_DO_OutputDriveType</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_InvertLines">DAQmx_DO_InvertLines</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_NumLines">DAQmx_DO_NumLines</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_Tristate">DAQmx_DO_Tristate</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#line_states">Line States</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_LineStates_StartState">DAQmx_DO_LineStates_StartState</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_LineStates_PausedState">DAQmx_DO_LineStates_PausedState</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_LineStates_DoneState">DAQmx_DO_LineStates_DoneState</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_LogicFamily">DAQmx_DO_LogicFamily</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#overcurrent">Overcurrent</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_Overcurrent_Limit">DAQmx_DO_Overcurrent_Limit</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_Overcurrent_AutoReenable">DAQmx_DO_Overcurrent_AutoReenable</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_Overcurrent_ReenablePeriod">DAQmx_DO_Overcurrent_ReenablePeriod</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_output_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_output_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_output_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_UseOnlyOnBrdMem">DAQmx_DO_UseOnlyOnBrdMem</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_DataXferMech">DAQmx_DO_DataXferMech</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_DataXferReqCond">DAQmx_DO_DataXferReqCond</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_UsbXferReqSize">DAQmx_DO_UsbXferReqSize</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_UsbXferReqCount">DAQmx_DO_UsbXferReqCount</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_MemMapEnable">DAQmx_DO_MemMapEnable</a></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_DO_GenerateOn">DAQmx_DO_GenerateOn</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input">Counter Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Max">DAQmx_CI_Max</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Min">DAQmx_CI_Min</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CustomScaleName">DAQmx_CI_CustomScaleName</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_MeasType">DAQmx_CI_MeasType</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_frequency">Frequency</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_Units">DAQmx_CI_Freq_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_frequency_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_Term">DAQmx_CI_Freq_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_TermCfg">DAQmx_CI_Freq_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_LogicLvlBehavior">DAQmx_CI_Freq_LogicLvlBehavior</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_ThreshVoltage">DAQmx_CI_Freq_ThreshVoltage</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_Hyst">DAQmx_CI_Freq_Hyst</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_frequency_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_DigFltr_Enable">DAQmx_CI_Freq_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_DigFltr_MinPulseWidth">DAQmx_CI_Freq_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_frequency_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_DigFltr_TimebaseSrc">DAQmx_CI_Freq_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_DigFltr_TimebaseRate">DAQmx_CI_Freq_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_frequency_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_DigSync_Enable">DAQmx_CI_Freq_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_StartingEdge">DAQmx_CI_Freq_StartingEdge</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#frequency_measurements_specifications">Measurement Specifications</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_MeasMeth">DAQmx_CI_Freq_MeasMeth</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_EnableAveraging">DAQmx_CI_Freq_EnableAveraging</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#high_frequency">High Frequency</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_MeasTime">DAQmx_CI_Freq_MeasTime</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#frequency_large_range">Large Range</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Freq_Div">DAQmx_CI_Freq_Div</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#period">Period</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_Units">DAQmx_CI_Period_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_period_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_Term">DAQmx_CI_Period_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_TermCfg">DAQmx_CI_Period_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_LogicLvlBehavior">DAQmx_CI_Period_LogicLvlBehavior</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_ThreshVoltage">DAQmx_CI_Period_ThreshVoltage</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_Hyst">DAQmx_CI_Period_Hyst</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_period_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_DigFltr_Enable">DAQmx_CI_Period_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_DigFltr_MinPulseWidth">DAQmx_CI_Period_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_period_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_DigFltr_TimebaseSrc">DAQmx_CI_Period_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_DigFltr_TimebaseRate">DAQmx_CI_Period_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_period_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_DigSync_Enable">DAQmx_CI_Period_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_StartingEdge">DAQmx_CI_Period_StartingEdge</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#period_measurements_specifications">Measurement Specifications</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_MeasMeth">DAQmx_CI_Period_MeasMeth</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_EnableAveraging">DAQmx_CI_Period_EnableAveraging</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#period_high_frequency">High Frequency</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_MeasTime">DAQmx_CI_Period_MeasTime</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#period_large_range">Large Range</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Period_Div">DAQmx_CI_Period_Div</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#count_edges">Count Edges</a></summary>
                                                <ul>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_count_edges_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Term">DAQmx_CI_CountEdges_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_TermCfg">DAQmx_CI_CountEdges_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_LogicLvlBehavior">DAQmx_CI_CountEdges_LogicLvlBehavior</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_ThreshVoltage">DAQmx_CI_CountEdges_ThreshVoltage</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Hyst">DAQmx_CI_CountEdges_Hyst</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_edges_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DigFltr_Enable">DAQmx_CI_CountEdges_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DigFltr_MinPulseWidth">DAQmx_CI_CountEdges_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_edges_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DigFltr_TimebaseSrc">DAQmx_CI_CountEdges_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DigFltr_TimebaseRate">DAQmx_CI_CountEdges_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_edges_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DigSync_Enable">DAQmx_CI_CountEdges_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#count_direction">Count Direction</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Dir">DAQmx_CI_CountEdges_Dir</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_count_direction_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_DirTerm">DAQmx_CI_CountEdges_DirTerm</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_TermCfg">DAQmx_CI_CountEdges_CountDir_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_LogicLvlBehavior">DAQmx_CI_CountEdges_CountDir_LogicLvlBehavior</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_ThreshVoltage">DAQmx_CI_CountEdges_CountDir_ThreshVoltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_Hyst">DAQmx_CI_CountEdges_CountDir_Hyst</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_direction_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_DigFltr_Enable">DAQmx_CI_CountEdges_CountDir_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_DigFltr_MinPulseWidth">DAQmx_CI_CountEdges_CountDir_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_direction_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseSrc">DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseRate">DAQmx_CI_CountEdges_CountDir_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_direction_digital_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountDir_DigSync_Enable">DAQmx_CI_CountEdges_CountDir_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_InitialCnt">DAQmx_CI_CountEdges_InitialCnt</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_ActiveEdge">DAQmx_CI_CountEdges_ActiveEdge</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#count_reset">Count Reset</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_Enable">DAQmx_CI_CountEdges_CountReset_Enable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_ResetCount">DAQmx_CI_CountEdges_CountReset_ResetCount</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_count_reset_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_Term">DAQmx_CI_CountEdges_CountReset_Term</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_TermCfg">DAQmx_CI_CountEdges_CountReset_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_LogicLvlBehavior">DAQmx_CI_CountEdges_CountReset_LogicLvlBehavior</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_ThreshVoltage">DAQmx_CI_CountEdges_CountReset_ThreshVoltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_Hyst">DAQmx_CI_CountEdges_CountReset_Hyst</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_reset_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_DigFltr_Enable">DAQmx_CI_CountEdges_CountReset_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_DigFltr_MinPulseWidth">DAQmx_CI_CountEdges_CountReset_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_reset_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseSrc">DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseRate">DAQmx_CI_CountEdges_CountReset_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_count_reset_digital_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_DigSync_Enable">DAQmx_CI_CountEdges_CountReset_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_CountReset_ActiveEdge">DAQmx_CI_CountEdges_CountReset_ActiveEdge</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#gate">Gate</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_Enable">DAQmx_CI_CountEdges_Gate_Enable</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_gate_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_Term">DAQmx_CI_CountEdges_Gate_Term</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_TermCfg">DAQmx_CI_CountEdges_Gate_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_LogicLvlBehavior">DAQmx_CI_CountEdges_Gate_LogicLvlBehavior</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_ThreshVoltage">DAQmx_CI_CountEdges_Gate_ThreshVoltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_Hyst">DAQmx_CI_CountEdges_Gate_Hyst</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_gate_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_DigFltrEnable">DAQmx_CI_CountEdges_Gate_DigFltrEnable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_DigFltrMinPulseWidth">DAQmx_CI_CountEdges_Gate_DigFltrMinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_gate_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_DigFltrTimebaseSrc">DAQmx_CI_CountEdges_Gate_DigFltrTimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_Gate_DigFltrTimebaseRate">DAQmx_CI_CountEdges_Gate_DigFltrTimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CountEdges_GateWhen">DAQmx_CI_CountEdges_GateWhen</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#duty_cycle">Duty Cycle</a></summary>
                                                <ul>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_duty_cycle_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_Term">DAQmx_CI_DutyCycle_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_TermCfg">DAQmx_CI_DutyCycle_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_LogicLvlBehavior">DAQmx_CI_DutyCycle_LogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_duty_cycle_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_DigFltr_Enable">DAQmx_CI_DutyCycle_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_DigFltr_MinPulseWidth">DAQmx_CI_DutyCycle_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_duty_cycle_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_DigFltr_TimebaseSrc">DAQmx_CI_DutyCycle_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_DigFltr_TimebaseRate">DAQmx_CI_DutyCycle_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DutyCycle_StartingEdge">DAQmx_CI_DutyCycle_StartingEdge</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_position">Position</a></summary>
                                                <ul>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_position_angular_encoder">Angular Encoder</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_AngEncoder_Units">DAQmx_CI_AngEncoder_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_AngEncoder_PulsesPerRev">DAQmx_CI_AngEncoder_PulsesPerRev</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_AngEncoder_InitialAngle">DAQmx_CI_AngEncoder_InitialAngle</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_position_linear_encoder">Linear Encoder</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_LinEncoder_Units">DAQmx_CI_LinEncoder_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_LinEncoder_DistPerPulse">DAQmx_CI_LinEncoder_DistPerPulse</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_LinEncoder_InitialPos">DAQmx_CI_LinEncoder_InitialPos</a></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_DecodingType">DAQmx_CI_Encoder_DecodingType</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_position_a_input">A Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInputTerm">DAQmx_CI_Encoder_AInputTerm</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInputTermCfg">DAQmx_CI_Encoder_AInputTermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInputLogicLvlBehavior">DAQmx_CI_Encoder_AInputLogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_a_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInput_DigFltr_Enable">DAQmx_CI_Encoder_AInput_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInput_DigFltr_MinPulseWidth">DAQmx_CI_Encoder_AInput_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_a_input_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInput_DigFltr_TimebaseSrc">DAQmx_CI_Encoder_AInput_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInput_DigFltr_TimebaseRate">DAQmx_CI_Encoder_AInput_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_a_input_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_AInput_DigSync_Enable">DAQmx_CI_Encoder_AInput_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_position_b_input">B Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInputTerm">DAQmx_CI_Encoder_BInputTerm</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInputTermCfg">DAQmx_CI_Encoder_BInputTermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInputLogicLvlBehavior">DAQmx_CI_Encoder_BInputLogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_b_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInput_DigFltr_Enable">DAQmx_CI_Encoder_BInput_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInput_DigFltr_MinPulseWidth">DAQmx_CI_Encoder_BInput_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_b_input_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInput_DigFltr_TimebaseSrc">DAQmx_CI_Encoder_BInput_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInput_DigFltr_TimebaseRate">DAQmx_CI_Encoder_BInput_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_b_input_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_BInput_DigSync_Enable">DAQmx_CI_Encoder_BInput_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#z_input">Z Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInputTerm">DAQmx_CI_Encoder_ZInputTerm</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInputTermCfg">DAQmx_CI_Encoder_ZInputTermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInputLogicLvlBehavior">DAQmx_CI_Encoder_ZInputLogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_z_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInput_DigFltr_Enable">DAQmx_CI_Encoder_ZInput_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInput_DigFltr_MinPulseWidth">DAQmx_CI_Encoder_ZInput_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_z_input_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseSrc">DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseRate">DAQmx_CI_Encoder_ZInput_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_z_input_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZInput_DigSync_Enable">DAQmx_CI_Encoder_ZInput_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZIndexEnable">DAQmx_CI_Encoder_ZIndexEnable</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZIndexVal">DAQmx_CI_Encoder_ZIndexVal</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Encoder_ZIndexPhase">DAQmx_CI_Encoder_ZIndexPhase</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#pulse_width">Pulse Width</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_Units">DAQmx_CI_PulseWidth_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_pulse_width_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_Term">DAQmx_CI_PulseWidth_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_TermCfg">DAQmx_CI_PulseWidth_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_LogicLvlBehavior">DAQmx_CI_PulseWidth_LogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_width_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_DigFltr_Enable">DAQmx_CI_PulseWidth_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_DigFltr_MinPulseWidth">DAQmx_CI_PulseWidth_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_width_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_DigFltr_TimebaseSrc">DAQmx_CI_PulseWidth_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_DigFltr_TimebaseRate">DAQmx_CI_PulseWidth_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_width_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_DigSync_Enable">DAQmx_CI_PulseWidth_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_PulseWidth_StartingEdge">DAQmx_CI_PulseWidth_StartingEdge</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#timestamp">Timestamp</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Timestamp_Units">DAQmx_CI_Timestamp_Units</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Timestamp_InitialSeconds">DAQmx_CI_Timestamp_InitialSeconds</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#gps">Gps</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_GPS_SyncMethod">DAQmx_CI_GPS_SyncMethod</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_GPS_SyncSrc">DAQmx_CI_GPS_SyncSrc</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_velocity">Velocity</a></summary>
                                                <ul>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_velocity_angular_encoder">Angular Encoder</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_AngEncoder_Units">DAQmx_CI_Velocity_AngEncoder_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_AngEncoder_PulsesPerRev">DAQmx_CI_Velocity_AngEncoder_PulsesPerRev</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_velocity_linear_encoder">Linear Encoder</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_LinEncoder_Units">DAQmx_CI_Velocity_LinEncoder_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_LinEncoder_DistPerPulse">DAQmx_CI_Velocity_LinEncoder_DistPerPulse</a></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_DecodingType">DAQmx_CI_Velocity_Encoder_DecodingType</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_velocity_a_input">A Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputTerm">DAQmx_CI_Velocity_Encoder_AInputTerm</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputTermCfg">DAQmx_CI_Velocity_Encoder_AInputTermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputLogicLvlBehavior">DAQmx_CI_Velocity_Encoder_AInputLogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#a_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputDigFltr_Enable">DAQmx_CI_Velocity_Encoder_AInputDigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputDigFltr_MinPulseWidth">DAQmx_CI_Velocity_Encoder_AInputDigFltr_MinPulseWidth</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseSrc">DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseSrc</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseRate">DAQmx_CI_Velocity_Encoder_AInputDigFltr_TimebaseRate</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_velocity_b_input">B Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputTerm">DAQmx_CI_Velocity_Encoder_BInputTerm</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputTermCfg">DAQmx_CI_Velocity_Encoder_BInputTermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputLogicLvlBehavior">DAQmx_CI_Velocity_Encoder_BInputLogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#b_input_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputDigFltr_Enable">DAQmx_CI_Velocity_Encoder_BInputDigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputDigFltr_MinPulseWidth">DAQmx_CI_Velocity_Encoder_BInputDigFltr_MinPulseWidth</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseSrc">DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseSrc</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseRate">DAQmx_CI_Velocity_Encoder_BInputDigFltr_TimebaseRate</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#velocity_advanced">Advanced</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_MeasTime">DAQmx_CI_Velocity_MeasTime</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Velocity_Div">DAQmx_CI_Velocity_Div</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation">Two Edge Separation</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Units">DAQmx_CI_TwoEdgeSep_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_first">First</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_first_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_FirstTerm">DAQmx_CI_TwoEdgeSep_FirstTerm</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_FirstTermCfg">DAQmx_CI_TwoEdgeSep_FirstTermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_FirstLogicLvlBehavior">DAQmx_CI_TwoEdgeSep_FirstLogicLvlBehavior</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_first_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_First_DigFltr_Enable">DAQmx_CI_TwoEdgeSep_First_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_First_DigFltr_MinPulseWidth">DAQmx_CI_TwoEdgeSep_First_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_first_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseSrc">DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseRate">DAQmx_CI_TwoEdgeSep_First_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_first_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_First_DigSync_Enable">DAQmx_CI_TwoEdgeSep_First_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_FirstEdge">DAQmx_CI_TwoEdgeSep_FirstEdge</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_second">Second</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_second_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_SecondTerm">DAQmx_CI_TwoEdgeSep_SecondTerm</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_SecondTermCfg">DAQmx_CI_TwoEdgeSep_SecondTermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_SecondLogicLvlBehavior">DAQmx_CI_TwoEdgeSep_SecondLogicLvlBehavior</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_second_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Second_DigFltr_Enable">DAQmx_CI_TwoEdgeSep_Second_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Second_DigFltr_MinPulseWidth">DAQmx_CI_TwoEdgeSep_Second_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_second_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseSrc">DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseRate">DAQmx_CI_TwoEdgeSep_Second_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#two_edge_separation_second_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_Second_DigSync_Enable">DAQmx_CI_TwoEdgeSep_Second_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TwoEdgeSep_SecondEdge">DAQmx_CI_TwoEdgeSep_SecondEdge</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#semi-period">Semi-Period</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_Units">DAQmx_CI_SemiPeriod_Units</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#semi-period_input">Input</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_Term">DAQmx_CI_SemiPeriod_Term</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_TermCfg">DAQmx_CI_SemiPeriod_TermCfg</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_LogicLvlBehavior">DAQmx_CI_SemiPeriod_LogicLvlBehavior</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#semi-period_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_DigFltr_Enable">DAQmx_CI_SemiPeriod_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_DigFltr_MinPulseWidth">DAQmx_CI_SemiPeriod_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#semi-period_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_DigFltr_TimebaseSrc">DAQmx_CI_SemiPeriod_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_DigFltr_TimebaseRate">DAQmx_CI_SemiPeriod_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#semi-period_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_DigSync_Enable">DAQmx_CI_SemiPeriod_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SemiPeriod_StartingEdge">DAQmx_CI_SemiPeriod_StartingEdge</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse">Pulse</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_pulse_frequency">Frequency</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_Units">DAQmx_CI_Pulse_Freq_Units</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_frequency_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_Term">DAQmx_CI_Pulse_Freq_Term</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_TermCfg">DAQmx_CI_Pulse_Freq_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_LogicLvlBehavior">DAQmx_CI_Pulse_Freq_LogicLvlBehavior</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_frequency_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_DigFltr_Enable">DAQmx_CI_Pulse_Freq_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_DigFltr_MinPulseWidth">DAQmx_CI_Pulse_Freq_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_frequency_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_DigFltr_TimebaseSrc">DAQmx_CI_Pulse_Freq_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_DigFltr_TimebaseRate">DAQmx_CI_Pulse_Freq_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_frequency_digital_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_DigSync_Enable">DAQmx_CI_Pulse_Freq_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Freq_Start_Edge">DAQmx_CI_Pulse_Freq_Start_Edge</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_time">Time</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_Units">DAQmx_CI_Pulse_Time_Units</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_time_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_Term">DAQmx_CI_Pulse_Time_Term</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_TermCfg">DAQmx_CI_Pulse_Time_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_LogicLvlBehavior">DAQmx_CI_Pulse_Time_LogicLvlBehavior</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_time_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_DigFltr_Enable">DAQmx_CI_Pulse_Time_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_DigFltr_MinPulseWidth">DAQmx_CI_Pulse_Time_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_time_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_DigFltr_TimebaseSrc">DAQmx_CI_Pulse_Time_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_DigFltr_TimebaseRate">DAQmx_CI_Pulse_Time_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_time_digital_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_DigSync_Enable">DAQmx_CI_Pulse_Time_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Time_StartEdge">DAQmx_CI_Pulse_Time_StartEdge</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#input_pulse_ticks">Ticks</a></summary>
                                                        <ul>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_ticks_input">Input</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_Term">DAQmx_CI_Pulse_Ticks_Term</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_TermCfg">DAQmx_CI_Pulse_Ticks_TermCfg</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_LogicLvlBehavior">DAQmx_CI_Pulse_Ticks_LogicLvlBehavior</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_ticks_digital_filter">Digital Filter</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_DigFltr_Enable">DAQmx_CI_Pulse_Ticks_DigFltr_Enable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_DigFltr_MinPulseWidth">DAQmx_CI_Pulse_Ticks_DigFltr_MinPulseWidth</a></li>
                                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_ticks_timebase">Timebase</a></summary>
                                                                                <ul>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseSrc">DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseSrc</a></li>
                                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseRate">DAQmx_CI_Pulse_Ticks_DigFltr_TimebaseRate</a></li>
                                                                                </ul></details></li>
                                                                        </ul></details></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_pulse_ticks_digital_synchronization">Digital Synchronization</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_DigSync_Enable">DAQmx_CI_Pulse_Ticks_DigSync_Enable</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Pulse_Ticks_StartEdge">DAQmx_CI_Pulse_Ticks_StartEdge</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_timebase">Counter Input Timebase</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebaseSrc">DAQmx_CI_CtrTimebaseSrc</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebaseRate">DAQmx_CI_CtrTimebaseRate</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebaseActiveEdge">DAQmx_CI_CtrTimebaseActiveEdge</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebase_DigFltr_Enable">DAQmx_CI_CtrTimebase_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebase_DigFltr_MinPulseWidth">DAQmx_CI_CtrTimebase_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_counter_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebase_DigFltr_TimebaseSrc">DAQmx_CI_CtrTimebase_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebase_DigFltr_TimebaseRate">DAQmx_CI_CtrTimebase_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_counter_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebase_DigSync_Enable">DAQmx_CI_CtrTimebase_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_configuration">Input Configuration</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_ThreshVoltage">DAQmx_CI_ThreshVoltage</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_filter">Filter</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Filter_Enable">DAQmx_CI_Filter_Enable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Filter_Freq">DAQmx_CI_Filter_Freq</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Filter_Response">DAQmx_CI_Filter_Response</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Filter_Order">DAQmx_CI_Filter_Order</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_FilterDelay">DAQmx_CI_FilterDelay</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_FilterDelayUnits">DAQmx_CI_FilterDelayUnits</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_more">More</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Count">DAQmx_CI_Count</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_OutputState">DAQmx_CI_OutputState</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_TCReached">DAQmx_CI_TCReached</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_CtrTimebaseMasterTimebaseDiv">DAQmx_CI_CtrTimebaseMasterTimebaseDiv</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SampClkOverrunBehavior">DAQmx_CI_SampClkOverrunBehavior</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_SampClkOverrunSentinelVal">DAQmx_CI_SampClkOverrunSentinelVal</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_advanced">Advanced</a></summary>
                                                                <ul>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_input_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DataXferMech">DAQmx_CI_DataXferMech</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DataXferReqCond">DAQmx_CI_DataXferReqCond</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_UsbXferReqSize">DAQmx_CI_UsbXferReqSize</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_UsbXferReqCount">DAQmx_CI_UsbXferReqCount</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_MemMapEnable">DAQmx_CI_MemMapEnable</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_NumPossiblyInvalidSamps">DAQmx_CI_NumPossiblyInvalidSamps</a></li>
                                                                        </ul></details></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_DupCountPrevent">DAQmx_CI_DupCountPrevent</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_Prescaler">DAQmx_CI_Prescaler</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CI_MaxMeasPeriod">DAQmx_CI_MaxMeasPeriod</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output">Counter Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_OutputType">DAQmx_CO_OutputType</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_pulse">Pulse</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_IdleState">DAQmx_CO_Pulse_IdleState</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Term">DAQmx_CO_Pulse_Term</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_pulse_time">Time</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Time_Units">DAQmx_CO_Pulse_Time_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_HighTime">DAQmx_CO_Pulse_HighTime</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_LowTime">DAQmx_CO_Pulse_LowTime</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Time_InitialDelay">DAQmx_CO_Pulse_Time_InitialDelay</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_pulse_frequency">Frequency</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_DutyCyc">DAQmx_CO_Pulse_DutyCyc</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Freq_Units">DAQmx_CO_Pulse_Freq_Units</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Freq">DAQmx_CO_Pulse_Freq</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Freq_InitialDelay">DAQmx_CO_Pulse_Freq_InitialDelay</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#output_pulse_ticks">Ticks</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_HighTicks">DAQmx_CO_Pulse_HighTicks</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_LowTicks">DAQmx_CO_Pulse_LowTicks</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Pulse_Ticks_InitialDelay">DAQmx_CO_Pulse_Ticks_InitialDelay</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_general_properties">General Properties</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_timebase">Counter Output Timebase</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebaseSrc">DAQmx_CO_CtrTimebaseSrc</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebaseRate">DAQmx_CO_CtrTimebaseRate</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebaseActiveEdge">DAQmx_CO_CtrTimebaseActiveEdge</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_digital_filter">Digital Filter</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebase_DigFltr_Enable">DAQmx_CO_CtrTimebase_DigFltr_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebase_DigFltr_MinPulseWidth">DAQmx_CO_CtrTimebase_DigFltr_MinPulseWidth</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_counter_timebase">Timebase</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebase_DigFltr_TimebaseSrc">DAQmx_CO_CtrTimebase_DigFltr_TimebaseSrc</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebase_DigFltr_TimebaseRate">DAQmx_CO_CtrTimebase_DigFltr_TimebaseRate</a></li>
                                                                        </ul></details></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_counter_digital_synchronization">Digital Synchronization</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebase_DigSync_Enable">DAQmx_CO_CtrTimebase_DigSync_Enable</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_more">More</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Count">DAQmx_CO_Count</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_OutputState">DAQmx_CO_OutputState</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_AutoIncrCnt">DAQmx_CO_AutoIncrCnt</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_CtrTimebaseMasterTimebaseDiv">DAQmx_CO_CtrTimebaseMasterTimebaseDiv</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_PulseDone">DAQmx_CO_PulseDone</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_EnableInitialDelayOnRetrigger">DAQmx_CO_EnableInitialDelayOnRetrigger</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_advanced">Advanced</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_ConstrainedGenMode">DAQmx_CO_ConstrainedGenMode</a></li>
                                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#counter_output_data_transfer_and_memory">Data Transfer And Memory</a></summary>
                                                                        <ul>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_UseOnlyOnBrdMem">DAQmx_CO_UseOnlyOnBrdMem</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_DataXferMech">DAQmx_CO_DataXferMech</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_DataXferReqCond">DAQmx_CO_DataXferReqCond</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_UsbXferReqSize">DAQmx_CO_UsbXferReqSize</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_UsbXferReqCount">DAQmx_CO_UsbXferReqCount</a></li>
                                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_MemMapEnable">DAQmx_CO_MemMapEnable</a></li>
                                                                        </ul></details></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_Prescaler">DAQmx_CO_Prescaler</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_CO_RdyForNewVal">DAQmx_CO_RdyForNewVal</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#general_properties">General Properties</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_ChanType">DAQmx_ChanType</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_PhysicalChanName">DAQmx_PhysicalChanName</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_ChanDescr">DAQmx_ChanDescr</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_ChanIsGlobal">DAQmx_ChanIsGlobal</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#DAQmx_Chan_SyncUnlockBehavior">DAQmx_Chan_SyncUnlockBehavior</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                                </blockquote>
                        </details>
                                                <!--  --------------NI-DC POWER details block------------------- -->
                                                <details>
                                                        <summary><a href="NI-DCPOWER-C-Function-Reference">NI-DCPOWER</a></summary>
                                                        <blockquote>
                                                                <details>
                                                                        <summary><a href="NI-DCPOWER-Setup-Functions">Setup Functions</a></summary>
                                                                        <ul>
                                                                                <li><a href="NI-DCPOWER-Setup-Functions#niDCPower_InitializeWithIndependentChannels">niDCPower_InitializeWithIndependentChannels</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Setup-Functions#niDCPower_InitializeWithChannels">niDCPower_InitializeWithChannels</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Setup-Functions#niDCPower_close">niDCPower_close</a>
                                                                                </li>
                                                                        </ul>
                                                                </details>
                                                                <details>
                                                                        <summary><a href="NI-DCPOWER-Configure-Functions">Configure Functions</a>
                                                                        </summary>
                                                                        <ul>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureVoltageLevel">niDCPower_ConfigureVoltageLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureVoltageLevelRange">niDCPower_ConfigureVoltageLevelRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureCurrentLimit">niDCPower_ConfigureCurrentLimit</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureCurrentLimitRange">niDCPower_ConfigureCurrentLimitRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureOutputResistance">niDCPower_ConfigureOutputResistance</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureCurrentLevel">niDCPower_ConfigureCurrentLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureCurrentLevelRange">niDCPower_ConfigureCurrentLevelRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureVoltageLimit">niDCPower_ConfigureVoltageLimit</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureVoltageLimitRange">niDCPower_ConfigureVoltageLimitRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseVoltageLevel">niDCPower_ConfigurePulseVoltageLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseVoltageLevelRange">niDCPower_ConfigurePulseVoltageLevelRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseBiasVoltageLevel">niDCPower_ConfigurePulseBiasVoltageLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseCurrentLimit">niDCPower_ConfigurePulseCurrentLimit</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseCurrentLimitRange">niDCPower_ConfigurePulseCurrentLimitRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseBiasCurrentLimit">niDCPower_ConfigurePulseBiasCurrentLimit</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseCurrentLevel">niDCPower_ConfigurePulseCurrentLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseCurrentLevelRange">niDCPower_ConfigurePulseCurrentLevelRange</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseBiasCurrentLevel">niDCPower_ConfigurePulseBiasCurrentLevel</a>
                                                                                </li>
                                                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseVoltageLimit">niDCPower_ConfigurePulseVoltageLimit</a>
                                                                                </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseVoltageLimitRange">niDCPower_ConfigurePulseVoltageLimitRange</a>
                                                                        </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigurePulseBiasVoltageLimit">niDCPower_ConfigurePulseBiasVoltageLimit</a>
                                                                        </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureSourceModeWithChannels">niDCPower_ConfigureSourceModeWithChannels</a>
                                                                        </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureSourceMode">niDCPower_ConfigureSourceMode</a>
                                                                        </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureOutputFunction">niDCPower_ConfigureOutputFunction</a>
                                                                        </li>
                                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_SetSequence">niDCPower_SetSequence</a>
                                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_ConfigureOutputEnabled">niDCPower_ConfigureOutputEnabled</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_CreateAdvancedSequenceWithChannels">niDCPower_CreateAdvancedSequenceWithChannels</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_CreateAdvancedSequence">niDCPower_CreateAdvancedSequence</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_CreateAdvancedSequenceCommitStepWithChannels">niDCPower_CreateAdvancedSequenceCommitStepWithChannels</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_CreateAdvancedSequenceStepWithChannels">niDCPower_CreateAdvancedSequenceStepWithChannels</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_CreateAdvancedSequenceStep">niDCPower_CreateAdvancedSequenceStep</a>
                                                        </li>
                                                        <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_DeleteAdvancedSequenceWithChannels">niDCPower_DeleteAdvancedSequenceWithChannels</a>
                                                        </li>
                                                <li><a href="NI-DCPOWER-Configure-Functions#niDCPower_DeleteAdvancedSequence">niDCPower_DeleteAdvancedSequence</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Measurement-Functions">Measurement Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_ConfigureApertureTime">niDCPower_ConfigureApertureTime</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_ConfigureAutoZero">niDCPower_ConfigureAutoZero</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_ConfigurePowerLineFrequency">niDCPower_ConfigurePowerLineFrequency</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_ConfigureSense">niDCPower_ConfigureSense</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_Measure">niDCPower_Measure</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_MeasureMultiple">niDCPower_MeasureMultiple</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_FetchMultiple">niDCPower_FetchMultiple</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Functions#niDCPower_QueryInCompliance">niDCPower_QueryInCompliance</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Setup-Functions#niDCPower_QueryOutputState">niDCPower_QueryOutputState</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Control-Functions">Control Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_CommitWithChannels">niDCPower_CommitWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_Commit">niDCPower_Commit</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_InitiateWithChannels">niDCPower_InitiateWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_Initiate">niDCPower_Initiate</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_AbortWithChannels">niDCPower_AbortWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Control-Functions#niDCPower_Abort">niDCPower_Abort</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Trigger-And-Event-Functions">Trigger And Event
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels">niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeStartTrigger">niDCPower_ConfigureDigitalEdgeStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels">niDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeStartTrigger">niDCPower_ConfigureSoftwareEdgeStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableStartTriggerWithChannels">niDCPower_DisableStartTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableStartTrigger">niDCPower_DisableStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels">niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeSourceTrigger">niDCPower_ConfigureDigitalEdgeSourceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels">niDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeSourceTrigger">niDCPower_ConfigureSoftwareEdgeSourceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableSourceTriggerWithChannels">niDCPower_DisableSourceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableSourceTrigger">niDCPower_DisableSourceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels">niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeMeasureTrigger">niDCPower_ConfigureDigitalEdgeMeasureTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels">niDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeMeasureTrigger">niDCPower_ConfigureSoftwareEdgeMeasureTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels">niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeSequenceAdvanceTrigger">niDCPower_ConfigureDigitalEdgeSequenceAdvanceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels">niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTrigger">niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableSequenceAdvanceTriggerWithChannels">niDCPower_DisableSequenceAdvanceTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableSequenceAdvanceTrigger">niDCPower_DisableSequenceAdvanceTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels">niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgePulseTrigger">niDCPower_ConfigureDigitalEdgePulseTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels">niDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgePulseTrigger">niDCPower_ConfigureSoftwareEdgePulseTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisablePulseTriggerWithChannels">niDCPower_DisablePulseTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisablePulseTrigger">niDCPower_DisablePulseTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels">niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ConfigureSoftwareEdgeShutdownTriggerWithChannels">niDCPower_ConfigureSoftwareEdgeShutdownTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_DisableShutdownTriggerWithChannels">niDCPower_DisableShutdownTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ExportSignalWithChannels">niDCPower_ExportSignalWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_ExportSignal">niDCPower_ExportSignal</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_SendSoftwareEdgeTriggerWithChannels">niDCPower_SendSoftwareEdgeTriggerWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_SendSoftwareEdgeTrigger">niDCPower_SendSoftwareEdgeTrigger</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_WaitForEventWithChannels">niDCPower_WaitForEventWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-And-Event-Functions#niDCPower_WaitForEvent">niDCPower_WaitForEvent</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Attribute-Functions">Attribute Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_SetAttributeViInt32">niDCPower_SetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_SetAttributeViReal64">niDCPower_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_SetAttributeViString">niDCPower_SetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_SetAttributeViBoolean">niDCPower_SetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_SetAttributeViSession">niDCPower_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_GetAttributeViInt32">niDCPower_GetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_GetAttributeViReal64">niDCPower_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_GetAttributeViString">niDCPower_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_GetAttributeViBoolean">niDCPower_GetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Attribute-Functions#niDCPower_GetAttributeViSession">niDCPower_GetAttributeViSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Query-Functions">Query Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Query-Functions#niDCPower_QueryMaxCurrentLimit">niDCPower_QueryMaxCurrentLimit</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Query-Functions#niDCPower_QueryMaxVoltageLevel">niDCPower_QueryMaxVoltageLevel</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Query-Functions#niDCPower_QueryMinCurrentLimit">niDCPower_QueryMinCurrentLimit</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Query-Functions#niDCPower_QueryLatchedOutputCutoffState">niDCPower_QueryLatchedOutputCutoffState</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Query-Functions#niDCPower_ClearLatchedOutputCutoffState">niDCPower_ClearLatchedOutputCutoffState</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Calibration-Functions">Calibration Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_CalSelfCalibrate">niDCPower_CalSelfCalibrate</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_GetExtCalRecommendedInterval">niDCPower_GetExtCalRecommendedInterval</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_GetExtCalLastDateAndTime">niDCPower_GetExtCalLastDateAndTime</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_GetSelfCalLastDateAndTime">niDCPower_GetSelfCalLastDateAndTime</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_ReadCurrentTemperature">niDCPower_ReadCurrentTemperature</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_GetExtCalLastTemp">niDCPower_GetExtCalLastTemp</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Calibration-Functions#niDCPower_GetSelfCalLastTemp">niDCPower_GetSelfCalLastTemp</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Utility-Functions">Utility Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_Disable">niDCPower_Disable</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ResetWithChannels">niDCPower_ResetWithChannels</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_reset">niDCPower_reset</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ResetDevice">niDCPower_ResetDevice</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_self_test">niDCPower_self_test</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ImportAttributeConfigurationFile">niDCPower_ImportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ExportAttributeConfigurationFile">niDCPower_ExportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ImportAttributeConfigurationBuffer">niDCPower_ImportAttributeConfigurationBuffer</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ExportAttributeConfigurationBuffer">niDCPower_ExportAttributeConfigurationBuffer</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_revision_query">niDCPower_revision_query</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ResetWithDefaults">niDCPower_ResetWithDefaults</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_GetChannelName">niDCPower_GetChannelName</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_GetChannelNameFromString">niDCPower_GetChannelNameFromString</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_GetNextCoercionRecord">niDCPower_GetNextCoercionRecord</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ClearInterchangeWarnings">niDCPower_ClearInterchangeWarnings</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ResetInterchangeCheck">niDCPower_ResetInterchangeCheck</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_GetNextInterchangeWarning">niDCPower_GetNextInterchangeWarning</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_GetError">niDCPower_GetError</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_ClearError">niDCPower_ClearError</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_error_message">niDCPower_error_message</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_LockSession">niDCPower_LockSession</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Utility-Functions#niDCPower_UnlockSession">niDCPower_UnlockSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Supported-Device-Functions">Supported Device
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXI-4110">FunctionsSupportedbythePXI-4110</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4112/4113">FunctionsSupportedbythePXIe-4112/4113</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXI-4130">FunctionsSupportedbythePXI-4130</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXI-4132">FunctionsSupportedbythePXI-4132</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4135">FunctionsSupportedbythePXIe-4135</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4136/4137">FunctionsSupportedbythePXIe-4136/4137</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4138/4139">FunctionsSupportedbythePXIe-4138/4139</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4140/4141/4142/4143/4144/4145">FunctionsSupportedbythePXIe-4140/4141/4142/4143/4144/4145</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4147">FunctionsSupportedbythePXIe-4147</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4154">FunctionsSupportedbythePXIe-4154</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Functions#FunctionsSupportedbythePXIe-4162/4163">FunctionsSupportedbythePXIe-4162/4163</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Source-Attributes">Source Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_MODE">NIDCPOWER_ATTRIBUTE_SOURCE_MODE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION">NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED">NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED">NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_RESISTANCE">NIDCPOWER_ATTRIBUTE_OUTPUT_RESISTANCE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Source-Attributes#NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE">NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Transient-Attributes">Transient Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_GAIN_BANDWIDTH">NIDCPOWER_ATTRIBUTE_VOLTAGE_GAIN_BANDWIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_COMPENSATION_FREQUENCY">NIDCPOWER_ATTRIBUTE_VOLTAGE_COMPENSATION_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_POLE_ZERO_RATIO">NIDCPOWER_ATTRIBUTE_VOLTAGE_POLE_ZERO_RATIO</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_GAIN_BANDWIDTH">NIDCPOWER_ATTRIBUTE_CURRENT_GAIN_BANDWIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_COMPENSATION_FREQUENCY">NIDCPOWER_ATTRIBUTE_CURRENT_COMPENSATION_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Transient-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_POLE_ZERO_RATIO">NIDCPOWER_ATTRIBUTE_CURRENT_POLE_ZERO_RATIO</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Voltage-Attributes">Voltage Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL">NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL_RANGE">NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL_AUTORANGE">NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL_AUTORANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT">NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_RANGE">NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_AUTORANGE">NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_AUTORANGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Current-Attributes">Current Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL">NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL_RANGE">NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL_AUTORANGE">NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL_AUTORANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT">NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_RANGE">NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Current-Attributes#NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_AUTORANGE">NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_AUTORANGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Pulse-Voltage-Attributes">Pulse Voltage
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LEVEL">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Voltage-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Pulse-Current-Attributes">Pulse Current
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LEVEL">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL_RANGE">NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Pulse-Current-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_RANGE">NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_RANGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Cutoff-Attributes">Cutoff Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_ENABLED">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_OUTPUT_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_OUTPUT_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_OUTPUT_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_OUTPUT_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_MEASURE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_MEASURE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_MEASURE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_MEASURE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_CHANGE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_CHANGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_CHANGE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_VOLTAGE_CHANGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_CHANGE_LIMIT_HIGH">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_CHANGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_CHANGE_LIMIT_LOW">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_CHANGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Cutoff-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_OVERRANGE_ENABLED">NIDCPOWER_ATTRIBUTE_OUTPUT_CUTOFF_CURRENT_OVERRANGE_ENABLED</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Measurement-Attributes">Measurement Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_SENSE">NIDCPOWER_ATTRIBUTE_SENSE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_AUTO_ZERO">NIDCPOWER_ATTRIBUTE_AUTO_ZERO</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_APERTURE_TIME_UNITS">NIDCPOWER_ATTRIBUTE_APERTURE_TIME_UNITS</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_APERTURE_TIME">NIDCPOWER_ATTRIBUTE_APERTURE_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_POWER_LINE_FREQUENCY">NIDCPOWER_ATTRIBUTE_POWER_LINE_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_SAMPLES_TO_AVERAGE">NIDCPOWER_ATTRIBUTE_SAMPLES_TO_AVERAGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_LENGTH">NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_LENGTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_LENGTH_IS_FINITE">NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_LENGTH_IS_FINITE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_DELTA_TIME">NIDCPOWER_ATTRIBUTE_MEASURE_RECORD_DELTA_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_FETCH_BACKLOG">NIDCPOWER_ATTRIBUTE_FETCH_BACKLOG</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_AUTORANGE_MINIMUM_CURRENT_RANGE">NIDCPOWER_ATTRIBUTE_AUTORANGE_MINIMUM_CURRENT_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_AUTORANGE_MINIMUM_VOLTAGE_RANGE">NIDCPOWER_ATTRIBUTE_AUTORANGE_MINIMUM_VOLTAGE_RANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_AUTORANGE_THRESHOLD_MODE">NIDCPOWER_ATTRIBUTE_AUTORANGE_THRESHOLD_MODE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE">NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_APERTURE_TIME_MODE">NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_APERTURE_TIME_MODE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_BEHAVIOR">NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_BEHAVIOR</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME">NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME_UNITS">NIDCPOWER_ATTRIBUTE_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME_UNITS</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_WHEN">NIDCPOWER_ATTRIBUTE_MEASURE_WHEN</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_RESET_AVERAGE_BEFORE_MEASUREMENT">NIDCPOWER_ATTRIBUTE_RESET_AVERAGE_BEFORE_MEASUREMENT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_DC_NOISE_REJECTION">NIDCPOWER_ATTRIBUTE_DC_NOISE_REJECTION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Measurement-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_BUFFER_SIZE">NIDCPOWER_ATTRIBUTE_MEASURE_BUFFER_SIZE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Trigger-Attributes">Trigger Attributes
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_START_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_START_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_SOURCE_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_EXPORTED_SOURCE_TRIGGER_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_EXPORTED_SOURCE_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SOURCE_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SOURCE_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SOURCE_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SOURCE_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_MEASURE_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_EXPORTED_MEASURE_TRIGGER_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_EXPORTED_MEASURE_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_MEASURE_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_MEASURE_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_MEASURE_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_MEASURE_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ADVANCE_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_SEQUENCE_ADVANCE_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_EXPORTED_SEQUENCE_ADVANCE_TRIGGER_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_EXPORTED_SEQUENCE_ADVANCE_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_PULSE_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_EXPORTED_PULSE_TRIGGER_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_EXPORTED_PULSE_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_PULSE_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_PULSE_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_PULSE_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_PULSE_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_SHUTDOWN_TRIGGER_TYPE">NIDCPOWER_ATTRIBUTE_SHUTDOWN_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SHUTDOWN_TRIGGER_EDGE">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SHUTDOWN_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Trigger-Attributes#NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SHUTDOWN_TRIGGER_INPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_DIGITAL_EDGE_SHUTDOWN_TRIGGER_INPUT_TERMINAL</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Event-Attributes">Event Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_SOURCE_COMPLETE_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_DELAY">NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_DELAY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_MEASURE_COMPLETE_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_SEQUENCE_ENGINE_DONE_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_PULSE_COMPLETE_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_OUTPUT_TERMINAL">NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_POLARITY">NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_POLARITY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_WIDTH">NIDCPOWER_ATTRIBUTE_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_POWER_SOURCE">NIDCPOWER_ATTRIBUTE_POWER_SOURCE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_POWER_SOURCE_IN_USE">NIDCPOWER_ATTRIBUTE_POWER_SOURCE_IN_USE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_AUXILIARY_POWER_SOURCE_AVAILABLE">NIDCPOWER_ATTRIBUTE_AUXILIARY_POWER_SOURCE_AVAILABLE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_SELF_CALIBRATION_PERSISTENCE">NIDCPOWER_ATTRIBUTE_SELF_CALIBRATION_PERSISTENCE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Event-Attributes#NIDCPOWER_ATTRIBUTE_INTERLOCK_INPUT_OPEN">NIDCPOWER_ATTRIBUTE_INTERLOCK_INPUT_OPEN</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Advanced-Attributes">Advanced Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_SOURCE_DELAY">NIDCPOWER_ATTRIBUTE_SOURCE_DELAY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_DELAY">NIDCPOWER_ATTRIBUTE_PULSE_BIAS_DELAY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_ON_TIME">NIDCPOWER_ATTRIBUTE_PULSE_ON_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_PULSE_OFF_TIME">NIDCPOWER_ATTRIBUTE_PULSE_OFF_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED">NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_OUTPUT_CAPACITANCE">NIDCPOWER_ATTRIBUTE_OUTPUT_CAPACITANCE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_LOOP_COUNT">NIDCPOWER_ATTRIBUTE_SEQUENCE_LOOP_COUNT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_LOOP_COUNT_IS_FINITE">NIDCPOWER_ATTRIBUTE_SEQUENCE_LOOP_COUNT_IS_FINITE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_OVP_ENABLED">NIDCPOWER_ATTRIBUTE_OVP_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_OVP_LIMIT">NIDCPOWER_ATTRIBUTE_OVP_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY">NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_STEP_DELTA_TIME">NIDCPOWER_ATTRIBUTE_SEQUENCE_STEP_DELTA_TIME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_SEQUENCE_STEP_DELTA_TIME_ENABLED">NIDCPOWER_ATTRIBUTE_SEQUENCE_STEP_DELTA_TIME_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_ACTUAL_POWER_ALLOCATION">NIDCPOWER_ATTRIBUTE_ACTUAL_POWER_ALLOCATION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_POWER_ALLOCATION_MODE">NIDCPOWER_ATTRIBUTE_POWER_ALLOCATION_MODE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_REQUESTED_POWER_ALLOCATION">NIDCPOWER_ATTRIBUTE_REQUESTED_POWER_ALLOCATION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Advanced-Attributes#NIDCPOWER_ATTRIBUTE_MERGED_CHANNELS">NIDCPOWER_ATTRIBUTE_MERGED_CHANNELS</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Inherent-Ivi-Attributes">Inherent Ivi
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_RANGE_CHECK">NIDCPOWER_ATTRIBUTE_RANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_QUERY_INSTRUMENT_STATUS">NIDCPOWER_ATTRIBUTE_QUERY_INSTRUMENT_STATUS</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_CACHE">NIDCPOWER_ATTRIBUTE_CACHE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SIMULATE">NIDCPOWER_ATTRIBUTE_SIMULATE</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_RECORD_COERCIONS">NIDCPOWER_ATTRIBUTE_RECORD_COERCIONS</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_INTERCHANGE_CHECK">NIDCPOWER_ATTRIBUTE_INTERCHANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_REVISION">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_REVISION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NIDCPOWER_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS">NIDCPOWER_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_GROUP_CAPABILITIES">NIDCPOWER_ATTRIBUTE_GROUP_CAPABILITIES</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_CHANNEL_COUNT">NIDCPOWER_ATTRIBUTE_CHANNEL_COUNT</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_INSTRUMENT_MANUFACTURER">NIDCPOWER_ATTRIBUTE_INSTRUMENT_MANUFACTURER</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_INSTRUMENT_MODEL">NIDCPOWER_ATTRIBUTE_INSTRUMENT_MODEL</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION">NIDCPOWER_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_SERIAL_NUMBER">NIDCPOWER_ATTRIBUTE_SERIAL_NUMBER</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_DRIVER_SETUP">NIDCPOWER_ATTRIBUTE_DRIVER_SETUP</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_LOGICAL_NAME">NIDCPOWER_ATTRIBUTE_LOGICAL_NAME</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Inherent-Ivi-Attributes#NIDCPOWER_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR">NIDCPOWER_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DCPOWER-Supported-Device-Attributes">Supported Device
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-4110">AttributesSupportedbythePXI-4110</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Supported-Device-Attributes#attributes-supported-by-the-pxie-41124113">AttributesSupportedbythePXIe-4112/4113</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxi-4130">AttributesSupportedbythePXI-4130</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxi-4132">AttributesSupportedbythePXI-4132</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-4135">AttributesSupportedbythePXIe-4135</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41364137">AttributesSupportedbythePXIe-4136/4137</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41384139">AttributesSupportedbythePXIe-4138/4139</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41404141">AttributesSupportedbythePXIe-4140/4141</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41424143">AttributesSupportedbythePXIe-4142/4143</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41444145">AttributesSupportedbythePXIe-4144/4145</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-4147">AttributesSupportedbythePXIe-4147</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-4154">AttributesSupportedbythePXIe-4154</a>
                                                </li>
                                                <li><a href="NI-DCPOWER-Supported-Device-Attributes#attributes-supported-by-the-pxie-41624163">AttributesSupportedbythePXIe-4162/4163</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-DIGITAL details block------------------- -->
                <details>
                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-C-Function-Reference">NI-DIGITAL PATTERN DRIVER</a>
                        </summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Init-And-Close-Functions">Init And
                                                        Close Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Init-And-Close-Functions#niDigital_init">niDigital_init</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Init-And-Close-Functions#niDigital_InitWithOptions">niDigital_InitWithOptions</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Init-And-Close-Functions#niDigital_close">niDigital_close</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Session-Locking-Functions">Session
                                                        Locking Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Session-Locking-Functions#niDigital_LockSession">niDigital_LockSession</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Session-Locking-Functions#niDigital_UnlockSession">niDigital_UnlockSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Utility-Functions">Utility
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Utility-Functions#niDigital_reset">niDigital_reset</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Utility-Functions#niDigital_ResetDevice">niDigital_ResetDevice</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Utility-Functions#niDigital_self_test">niDigital_self_test</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Error-Handling-Functions">Error
                                                        Handling Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Error-Handling-Functions#niDigital_GetError">niDigital_GetError</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Error-Handling-Functions#niDigital_ClearError">niDigital_ClearError</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Error-Handling-Functions#niDigital_error_message">niDigital_error_message</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Calibration-Functions">Calibration
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Calibration-Functions#niDigital_SelfCalibrate">niDigital_SelfCalibrate</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions">Attributes
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViInt32">niDigital_GetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViInt64">niDigital_GetAttributeViInt64</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViReal64">niDigital_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViString">niDigital_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViSession">niDigital_GetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_GetAttributeViBoolean">niDigital_GetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViInt32">niDigital_SetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViInt64">niDigital_SetAttributeViInt64</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViReal64">niDigital_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViString">niDigital_SetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViSession">niDigital_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_SetAttributeViBoolean">niDigital_SetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Attributes-Functions#niDigital_ResetAttribute">niDigital_ResetAttribute</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Map-Functions">Pin Map
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Map-Functions#niDigital_LoadPinMap">niDigital_LoadPinMap</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Map-Functions#niDigital_EnableSites">niDigital_EnableSites</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Map-Functions#niDigital_DisableSites">niDigital_DisableSites</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Map-Functions#niDigital_IsSiteEnabled">niDigital_IsSiteEnabled</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions">Low Level
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_CreatePinMap">niDigital_CreatePinMap</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_CreatePinGroup">niDigital_CreatePinGroup</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_CreateChannelMap">niDigital_CreateChannelMap</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_MapPinToChannel">niDigital_MapPinToChannel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_EndChannelMap">niDigital_EndChannelMap</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_GetPinName">niDigital_GetPinName</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_GetChannelName">niDigital_GetChannelName</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Functions#niDigital_GetChannelNameFromString">niDigital_GetChannelNameFromString</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions">Low
                                                        Level Action Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_Commit">niDigital_Commit</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_Initiate">niDigital_Initiate</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_IsDone">niDigital_IsDone</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_WaitUntilDone">niDigital_WaitUntilDone</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_Abort">niDigital_Abort</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Low-Level-Action-Functions#niDigital_AbortKeepAlive">niDigital_AbortKeepAlive</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Control-Functions">Pin
                                                        Control Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Control-Functions#niDigital_SelectFunction">niDigital_SelectFunction</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Static-IO-Functions">Static IO
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Static-IO-Functions#niDigital_ReadStatic">niDigital_ReadStatic</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Static-IO-Functions#niDigital_WriteStatic">niDigital_WriteStatic</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Functions">Clock
                                                        Generator Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Functions#niDigital_ClockGenerator_GenerateClock">niDigital_ClockGenerator_GenerateClock</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Functions#niDigital_ClockGenerator_Initiate">niDigital_ClockGenerator_Initiate</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Functions#niDigital_ClockGenerator_Abort">niDigital_ClockGenerator_Abort</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions">Levels
                                                        And Timing Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_LoadSpecifications">niDigital_LoadSpecifications</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_UnloadSpecifications">niDigital_UnloadSpecifications</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_LoadLevels">niDigital_LoadLevels</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_LoadTiming">niDigital_LoadTiming</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ApplyLevelsAndTiming">niDigital_ApplyLevelsAndTiming</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureVoltageLevels">niDigital_ConfigureVoltageLevels</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureActiveLoadLevels">niDigital_ConfigureActiveLoadLevels</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTerminationMode">niDigital_ConfigureTerminationMode</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_CreateTimeSet">niDigital_CreateTimeSet</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetPeriod">niDigital_ConfigureTimeSetPeriod</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetDriveEdges">niDigital_ConfigureTimeSetDriveEdges</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetCompareEdgesStrobe">niDigital_ConfigureTimeSetCompareEdgesStrobe</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetDriveFormat">niDigital_ConfigureTimeSetDriveFormat</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_DeleteAllTimeSets">niDigital_DeleteAllTimeSets</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetEdgeMultiplier">niDigital_ConfigureTimeSetEdgeMultiplier</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetDriveEdges2x">niDigital_ConfigureTimeSetDriveEdges2x</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetCompareEdgesStrobe2x">niDigital_ConfigureTimeSetCompareEdgesStrobe2x</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_ConfigureTimeSetEdge">niDigital_ConfigureTimeSetEdge</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_GetTimeSetPeriod">niDigital_GetTimeSetPeriod</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_GetTimeSetEdge">niDigital_GetTimeSetEdge</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_GetTimeSetEdgeMultiplier">niDigital_GetTimeSetEdgeMultiplier</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_GetTimeSetDriveFormat">niDigital_GetTimeSetDriveFormat</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Levels-And-Timing-Functions#niDigital_GetTimeSetName">niDigital_GetTimeSetName</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-TDR-Functions">TDR Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-TDR-Functions#niDigital_TDR">niDigital_TDR</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-TDR-Functions#niDigital_ApplyTDROffsets">niDigital_ApplyTDROffsets</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Configuration-Functions">PPMU
                                                        Configuration Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Configuration-Functions#niDigital_PPMU_ConfigureOutputFunction">niDigital_PPMU_ConfigureOutputFunction</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Configuration-Functions#niDigital_PPMU_ConfigureApertureTime">niDigital_PPMU_ConfigureApertureTime</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Voltage-Functions">DC Voltage
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Voltage-Functions#niDigital_PPMU_ConfigureVoltageLevel">niDigital_PPMU_ConfigureVoltageLevel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Voltage-Functions#niDigital_PPMU_ConfigureCurrentLimit">niDigital_PPMU_ConfigureCurrentLimit</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Voltage-Functions#niDigital_PPMU_ConfigureCurrentLimitRange">niDigital_PPMU_ConfigureCurrentLimitRange</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Current-Functions">DC Current
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Current-Functions#niDigital_PPMU_ConfigureCurrentLevel">niDigital_PPMU_ConfigureCurrentLevel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Current-Functions#niDigital_PPMU_ConfigureCurrentLevelRange">niDigital_PPMU_ConfigureCurrentLevelRange</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-DC-Current-Functions#niDigital_PPMU_ConfigureVoltageLimits">niDigital_PPMU_ConfigureVoltageLimits</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Action-Functions">PPMU Action
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Action-Functions#niDigital_PPMU_Source">niDigital_PPMU_Source</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Action-Functions#niDigital_PPMU_Measure">niDigital_PPMU_Measure</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions">Pattern
                                                        Configuration Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_LoadPattern">niDigital_LoadPattern</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_UnloadAllPatterns">niDigital_UnloadAllPatterns</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_ConfigureStartLabel">niDigital_ConfigureStartLabel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_ConfigurePatternBurstSites">niDigital_ConfigurePatternBurstSites</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_GetPatternPinIndexes">niDigital_GetPatternPinIndexes</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_GetPatternPinList">niDigital_GetPatternPinList</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Configuration-Functions#niDigital_GetPatternName">niDigital_GetPatternName</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Action-Functions">Pattern
                                                        Action Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Action-Functions#niDigital_BurstPattern">niDigital_BurstPattern</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Action-Functions#niDigital_BurstPatternSynchronized">niDigital_BurstPatternSynchronized</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions">History
                                                        Ram Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger">niDigital_ConfigurePatternLabelHistoryRAMTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureCycleNumberHistoryRAMTrigger">niDigital_ConfigureCycleNumberHistoryRAMTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureFirstFailureHistoryRAMTrigger">niDigital_ConfigureFirstFailureHistoryRAMTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureHistoryRAMCyclesToAcquire">niDigital_ConfigureHistoryRAMCyclesToAcquire</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_GetHistoryRAMSampleCount">niDigital_GetHistoryRAMSampleCount</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_FetchHistoryRAMCycleInformation">niDigital_FetchHistoryRAMCycleInformation</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_FetchHistoryRAMCyclePinData">niDigital_FetchHistoryRAMCyclePinData</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_FetchHistoryRAMScanCycleNumber">niDigital_FetchHistoryRAMScanCycleNumber</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions">Source
                                                        Memory Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_CreateSourceWaveformParallel">niDigital_CreateSourceWaveformParallel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_CreateSourceWaveformSerial">niDigital_CreateSourceWaveformSerial</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_CreateSourceWaveformFromFileTDMS">niDigital_CreateSourceWaveformFromFileTDMS</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_WriteSourceWaveformBroadcastU32">niDigital_WriteSourceWaveformBroadcastU32</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_WriteSourceWaveformSiteUniqueU32">niDigital_WriteSourceWaveformSiteUniqueU32</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Source-Memory-Functions#niDigital_WriteSourceWaveformDataFromFileTDMS">niDigital_WriteSourceWaveformDataFromFileTDMS</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Capture-Memory-Functions">Capture
                                                        Memory Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Capture-Memory-Functions#niDigital_CreateCaptureWaveformParallel">niDigital_CreateCaptureWaveformParallel</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Capture-Memory-Functions#niDigital_CreateCaptureWaveformSerial">niDigital_CreateCaptureWaveformSerial</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Capture-Memory-Functions#niDigital_CreateCaptureWaveformFromFileDigicapture">niDigital_CreateCaptureWaveformFromFileDigicapture</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Capture-Memory-Functions#niDigital_FetchCaptureWaveformU32">niDigital_FetchCaptureWaveformU32</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions">Triggers
                                                        And
                                                        Events Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ExportSignal">niDigital_ExportSignal</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureDigitalEdgeStartTrigger">niDigital_ConfigureDigitalEdgeStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureSoftwareEdgeStartTrigger">niDigital_ConfigureSoftwareEdgeStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_DisableStartTrigger">niDigital_DisableStartTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_SendSoftwareEdgeTrigger">niDigital_SendSoftwareEdgeTrigger</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions">Conditional
                                                        Jump
                                                        Trigger Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger">niDigital_ConfigureDigitalEdgeConditionalJumpTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureSoftwareEdgeConditionalJumpTrigger">niDigital_ConfigureSoftwareEdgeConditionalJumpTrigger</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_DisableConditionalJumpTrigger">niDigital_DisableConditionalJumpTrigger</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Flag-Functions">Sequencer
                                                        Flag Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Flag-Functions#niDigital_WriteSequencerFlag">niDigital_WriteSequencerFlag</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Flag-Functions#niDigital_WriteSequencerFlagSynchronized">niDigital_WriteSequencerFlagSynchronized</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Flag-Functions#niDigital_ReadSequencerFlag">niDigital_ReadSequencerFlag</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Register-Functions">Sequencer
                                                        Register Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Register-Functions#niDigital_WriteSequencerRegister">niDigital_WriteSequencerRegister</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sequencer-Register-Functions#niDigital_ReadSequencerRegister">niDigital_ReadSequencerRegister</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Match-Fail-Combination-Functions">Match
                                                        Fail
                                                        Combination Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Match-Fail-Combination-Functions#niDigital_EnableMatchFailCombination">niDigital_EnableMatchFailCombination</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Results-Functions">Pattern
                                                        Results Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Results-Functions#niDigital_GetSitePassFail">niDigital_GetSitePassFail</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Results-Functions#niDigital_GetFailCount">niDigital_GetFailCount</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Sort-Results-Functions">Sort Results
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sort-Results-Functions#niDigital_GetPinResultsPinInformation">niDigital_GetPinResultsPinInformation</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Sort-Results-Functions#niDigital_GetSiteResultsSiteNumbers">niDigital_GetSiteResultsSiteNumbers</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Frequency-Measurement-Functions">Frequency
                                                        Measurement Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Frequency-Measurement-Functions#niDigital_FrequencyCounter_ConfigureMeasurementTimeniDigital_FrequencyCounter_MeasureFrequency">niDigital_FrequencyCounter_ConfigureMeasurementTimeniDigital_FrequencyCounter_MeasureFrequency</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes">IVI
                                                        Inherent
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_CACHE">NIDIGITAL_ATTRIBUTE_CACHE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_RANGE_CHECK">NIDIGITAL_ATTRIBUTE_RANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_QUERY_INSTRUMENT_STATUS">NIDIGITAL_ATTRIBUTE_QUERY_INSTRUMENT_STATUS</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_RECORD_COERCIONS">NIDIGITAL_ATTRIBUTE_RECORD_COERCIONS</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_SIMULATE">NIDIGITAL_ATTRIBUTE_SIMULATE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_INTERCHANGE_CHECK">NIDIGITAL_ATTRIBUTE_INTERCHANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_LOGICAL_NAME">NIDIGITAL_ATTRIBUTE_LOGICAL_NAME</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_GROUP_CAPABILITIES">NIDIGITAL_ATTRIBUTE_GROUP_CAPABILITIES</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-IVI-Inherent-Attributes#NIDIGITAL_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS">NIDIGITAL_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a
                                                        href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes">Specific
                                                        Driver
                                                        Information Attributes, Read Only</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_REVISION">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_REVISION</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_CHANNEL_COUNT">NIDIGITAL_ATTRIBUTE_CHANNEL_COUNT</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_INSTRUMENT_MANUFACTURER">NIDIGITAL_ATTRIBUTE_INSTRUMENT_MANUFACTURER</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_INSTRUMENT_MODEL">NIDIGITAL_ATTRIBUTE_INSTRUMENT_MODEL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION">NIDIGITAL_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NIDIGITAL_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSIO</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Specific-Driver-Information-Attributes#NIDIGITAL_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR">NNIDIGITAL_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Driver-Setup-Information">Driver
                                                        Setup
                                                        Information Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Driver-Setup-Information-Attributes#NIDIGITAL_ATTRIBUTE_DRIVER_SETUP">NIDIGITAL_ATTRIBUTE_DRIVER_SETUP</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Device-Attributes-Attributes">Device
                                                        Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Device-Attributes#NIDIGITAL_ATTRIBUTE_SERIAL_NUMBER">NIDIGITAL_ATTRIBUTE_SERIAL_NUMBER</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Control-Attributes">Pin Control
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pin-Control-Attributes#NIDIGITAL_ATTRIBUTE_SELECTED_FUNCTION">NIDIGITAL_ATTRIBUTE_SELECTED_FUNCTION</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes">Level
                                                        Configuration Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_VIL">NIDIGITAL_ATTRIBUTE_VIL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_VIH">NIDIGITAL_ATTRIBUTE_VIH</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_VOL">NIDIGITAL_ATTRIBUTE_VOL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_VOH">NIDIGITAL_ATTRIBUTE_VOH</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_VTERM">NIDIGITAL_ATTRIBUTE_VTERM</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_TERMINATION_MODE">NIDIGITAL_ATTRIBUTE_TERMINATION_MODE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_IOL">NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_IOL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_IOH">NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_IOH</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Level-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_VCOM">NIDIGITAL_ATTRIBUTE_ACTIVE_LOAD_VCOM</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes">Trigger
                                                        Configuration Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_START_TRIGGER_TYPE">NIDIGITAL_ATTRIBUTE_START_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_SOURCE">NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_SOURCE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE">NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL">NIDIGITAL_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TYPE">NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_SOURCE">NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_SOURCE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_EDGE">NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_EDGE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_EXPORTED_CONDITIONAL_JUMP_TRIGGER_OUTPUT_TERMINAL">NIDIGITAL_ATTRIBUTE_EXPORTED_CONDITIONAL_JUMP_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Trigger-Configuration-Attributes#NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TERMINAL_NAME">NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TERMINAL_NAME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes">PPMU Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_OUTPUT_FUNCTION">NIDIGITAL_ATTRIBUTE_PPMU_OUTPUT_FUNCTION</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LEVEL">NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_RANGE">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_RANGE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_SUPPORTED">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_SUPPORTED</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_BEHAVIOR">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_BEHAVIOR</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL_RANGE">NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL_RANGE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_LOW">NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_LOW</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_HIGH">NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_HIGH</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME">NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-AttributesNIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME_UNITS">NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME_UNITS</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-PPMU-Attributes#NIDIGITAL_ATTRIBUTE_PPMU_ALLOW_EXTENDED_VOLTAGE_RANGE">NIDIGITAL_ATTRIBUTE_PPMU_ALLOW_EXTENDED_VOLTAGE_RANGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Patterns-Attributes">Patterns
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Patterns-Attributes#NIDIGITAL_ATTRIBUTE_START_LABEL">NIDIGITAL_ATTRIBUTE_START_LABEL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Patterns-Attributes#NIDIGITAL_ATTRIBUTE_MASK_COMPARE">NIDIGITAL_ATTRIBUTE_MASK_COMPARE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Opcode-Event-Attributes">Pattern
                                                        Opcode
                                                        Event Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Pattern-Opcode-Event-Attributes#NIDIGITAL_ATTRIBUTE_EXPORTED_PATTERN_OPCODE_EVENT_OUTPUT_TERMINAL">NIDIGITAL_ATTRIBUTE_EXPORTED_PATTERN_OPCODE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Timing-Offset-Attributes">Timing
                                                        Offset Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Timing-Offset-Attributes#NIDIGITAL_ATTRIBUTE_TDR_OFFSET">NIDIGITAL_ATTRIBUTE_TDR_OFFSET</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Timing-Offset-Attributes#NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY_ENABLED">NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY_ENABLED</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Timing-Offset-Attributes#NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY">NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Keep-Alive-Attributes">Keep Alive
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Keep-Alive-Attributes#NIDIGITAL_ATTRIBUTE_HALT_ON_KEEP_ALIVE_OPCODE">NIDIGITAL_ATTRIBUTE_HALT_ON_KEEP_ALIVE_OPCODE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Keep-Alive-Attributes#NIDIGITAL_ATTRIBUTE_IS_KEEP_ALIVE_ACTIVE">NIDIGITAL_ATTRIBUTE_IS_KEEP_ALIVE_ACTIVE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Frequency-Measurement-Attributes">Frequency
                                                        Measurement Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Frequency-Measurement-Attributes#NIDIGITAL_ATTRIBUTE_FREQUENCY_COUNTER_MEASUREMENT_TIME">NIDIGITAL_ATTRIBUTE_FREQUENCY_COUNTER_MEASUREMENT_TIME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Attributes">Clock
                                                        Generator Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Attributes#NIDIGITAL_ATTRIBUTE_CLOCK_GENERATOR_FREQUENCY">NIDIGITAL_ATTRIBUTE_CLOCK_GENERATOR_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Clock-Generator-Attributes#NIDIGITAL_ATTRIBUTE_CLOCK_GENERATOR_IS_RUNNING">NIDIGITAL_ATTRIBUTE_CLOCK_GENERATOR_IS_RUNNING</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes">History
                                                        RAM</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_TRIGGER_TYPE">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_CYCLE_NUMBER_HISTORY_RAM_TRIGGER_CYCLE_NUMBER">NIDIGITAL_ATTRIBUTE_CYCLE_NUMBER_HISTORY_RAM_TRIGGER_CYCLE_NUMBER</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_VECTOR_OFFSET">NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_VECTOR_OFFSET</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_CYCLE_OFFSET">NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_CYCLE_OFFSET</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_LABEL">NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_LABEL</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_CYCLES_TO_ACQUIRE">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_CYCLES_TO_ACQUIRE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_PRETRIGGER_SAMPLES">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_PRETRIGGER_SAMPLES</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_MAX_SAMPLES_TO_ACQUIRE_PER_SITE">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_MAX_SAMPLES_TO_ACQUIRE_PER_SITE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_NUMBER_OF_SAMPLES_IS_FINITE">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_NUMBER_OF_SAMPLES_IS_FINITE</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-History-RAM-Attributes#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_BUFFER_SIZE_PER_SITE">NIDIGITAL_ATTRIBUTE_HISTORY_RAM_BUFFER_SIZE_PER_SITE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DIGITAL-PATTERN-DRIVER-Synchronization-Attributes">Synchronization
                                                        Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Synchronization-Attributes#NIDIGITAL_ATTRIBUTE_START_TRIGGER_TERMINAL_NAME">NIDIGITAL_ATTRIBUTE_START_TRIGGER_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Synchronization-Attributes#NIDIGITAL_ATTRIBUTE_SEQUENCER_FLAG_TERMINAL_NAME">NIDIGITAL_ATTRIBUTE_SEQUENCER_FLAG_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-Synchronization-Attributes#NIDIGITAL_ATTRIBUTE_PATTERN_OPCODE_EVENT_TERMINAL_NAME">NIDIGITAL_ATTRIBUTE_PATTERN_OPCODE_EVENT_TERMINAL_NAME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a
                                                        href="NI-DIGITAL-PATTERN-DRIVER-TDR-Endpoint-Termination-Attributes">TDR
                                                        Endpoint
                                                        Termination Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-DIGITAL-PATTERN-DRIVER-TDR-Endpoint-Termination-Attributes#NIDIGITAL_ATTRIBUTE_TDR_ENDPOINT_TERMINATION">NIDIGITAL_ATTRIBUTE_TDR_ENDPOINT_TERMINATION</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-DMM details block------------------- -->
                <details>
                        <summary><a href="NI-DMM-C-Function-Reference">NI-DMM</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-DMM-Setup-Functions">Setup Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DMM-Setup-Functions#niDMM_init">niDMM_init</a></li>
                                                <li><a href="NI-DMM-Setup-Functions#niDMM_InitWithOptions">niDMM_InitWithOptions</a>
                                                </li>
                                                <li><a href="NI-DMM-Setup-Functions#niDMM_close">niDMM_close</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Configuration-Functions">Configuration Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Configuration-Functions#niDMM_ConfigureMeasurementDigits">niDMM_ConfigureMeasurementDigits</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Functions#niDMM_ConfigureMeasurementAbsolute">niDMM_ConfigureMeasurementAbsolute</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Functions#niDMM_ConfigureMultiPoint">niDMM_ConfigureMultiPoint</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Functions#niDMM_ConfigureWaveformAcquisition">niDMM_ConfigureWaveformAcquisition</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Functions#niDMM_4022Control">niDMM_4022Control</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Measurement-Functions">Measurement Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureCableCompType">niDMM_ConfigureCableCompType</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureOpenCableCompValues">niDMM_ConfigureOpenCableCompValues</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureShortCableCompValues">niDMM_ConfigureShortCableCompValues</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_PerformOpenCableComp">niDMM_PerformOpenCableComp</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_PerformShortCableComp">niDMM_PerformShortCableComp</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureTransducerType">niDMM_ConfigureTransducerType</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureThermocouple">niDMM_ConfigureThermocouple</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureFixedRefJunction">niDMM_ConfigureFixedRefJunction</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureRTDType">niDMM_ConfigureRTDType</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureRTDCustom">niDMM_ConfigureRTDCustom</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureThermistorType">niDMM_ConfigureThermistorType</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureThermistorCustom">niDMM_ConfigureThermistorCustom</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureAutoZeroMode">niDMM_ConfigureAutoZeroMode</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureADCCalibration">niDMM_ConfigureADCCalibration</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureOffsetCompOhms">niDMM_ConfigureOffsetCompOhms</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureACBandwidth">niDMM_ConfigureACBandwidth</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureFrequencyVoltageRange">niDMM_ConfigureFrequencyVoltageRange</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigurePowerLineFrequency">niDMM_ConfigurePowerLineFrequency</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureCurrentSource">niDMM_ConfigureCurrentSource</a>
                                                </li>
                                                <li><a href="NI-DMM-Measurement-Functions#niDMM_ConfigureWaveformCoupling">niDMM_ConfigureWaveformCoupling</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Trigger-Functions">Trigger Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_ConfigureTrigger">niDMM_ConfigureTrigger</a>
                                                </li>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_SendSoftwareTrigger">niDMM_SendSoftwareTrigger</a>
                                                </li>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_ConfigureMeasCompleteDest">niDMM_ConfigureMeasCompleteDest</a>
                                                </li>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_ConfigureTriggerSlope">niDMM_ConfigureTriggerSlope</a>
                                                </li>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_ConfigureSampleTriggerSlope">niDMM_ConfigureSampleTriggerSlope</a>
                                                </li>
                                                <li><a href="NI-DMM-Trigger-Functions#niDMM_ConfigureMeasCompleteSlope">niDMM_ConfigureMeasCompleteSlope</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Values-And-Attribute-Functions">Values And Attribute
                                                        Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAutoRangeValue">niDMM_GetAutoRangeValue</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetApertureTimeInfo">niDMM_GetApertureTimeInfo</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetMeasurementPeriod">niDMM_GetMeasurementPeriod</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_SetAttributeViBoolean">niDMM_SetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_SetAttributeViInt32">niDMM_SetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_SetAttributeViReal64">niDMM_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_SetAttributeViSession">niDMM_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_SetAttributeViString">niDMM_SetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAttributeViBoolean">niDMM_GetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAttributeViInt32">niDMM_GetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAttributeViReal64">niDMM_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAttributeViSession">niDMM_GetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_GetAttributeViString">niDMM_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_CheckAttributeViBoolean">niDMM_CheckAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_CheckAttributeViInt32">niDMM_CheckAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_CheckAttributeViReal64">niDMM_CheckAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_CheckAttributeViSession">niDMM_CheckAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_CheckAttributeViString">niDMM_CheckAttributeViString</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_ImportAttributeConfigurationFile">niDMM_ImportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_ExportAttributeConfigurationFile">niDMM_ExportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-DMM-Values-And-Attribute-Functions#niDMM_ImportAttributeConfigurationBuffer">niDMM_ImportAttributeConfigurationBuffer</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Acquisition-Functions">Acquisition Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_Read">niDMM_Read</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_ReadMultiPoint">niDMM_ReadMultiPoint</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_ReadWaveform">niDMM_ReadWaveform</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_IsOverRange">niDMM_IsOverRange</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_IsUnderRange">niDMM_IsUnderRange</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_Initiate">niDMM_Initiate</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_Fetch">niDMM_Fetch</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_FetchMultiPoint">niDMM_FetchMultiPoint</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_FetchWaveform">niDMM_FetchWaveform</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_Abort">niDMM_Abort</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_ReadStatus">niDMM_ReadStatus</a>
                                                </li>
                                                <li><a href="NI-DMM-Acquisition-Functions#niDMM_Control">niDMM_Control</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Calibration-Functions">Calibration Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_SelfCal">niDMM_SelfCal</a>
                                                </li>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_GetCalDateAndTime">niDMM_GetCalDateAndTime</a>
                                                </li>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_GetDevTemp">niDMM_GetDevTemp</a>
                                                </li>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_GetLastCalTemp">niDMM_GetLastCalTemp</a>
                                                </li>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_GetExtCalRecommendedInterval">niDMM_GetExtCalRecommendedInterval</a>
                                                </li>
                                                <li><a href="NI-DMM-Calibration-Functions#niDMM_GetSelfCalSupported">niDMM_GetSelfCalSupported</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Utility-Functions">Utility Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_reset">niDMM_reset</a></li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_ResetWithDefaults">niDMM_ResetWithDefaults</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_self_test">niDMM_self_test</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_revision_query">niDMM_revision_query</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_Disable">niDMM_Disable</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_GetChannelName">niDMM_GetChannelName</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_ClearError">niDMM_ClearError</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_GetError">niDMM_GetError</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_GetErrorMessage">niDMM_GetErrorMessage</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_LockSession">niDMM_LockSession</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_UnlockSession">niDMM_UnlockSession</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_GetNextInterchangeWarning">niDMM_GetNextInterchangeWarning</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_ClearInterchangeWarnings">niDMM_ClearInterchangeWarnings</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_ResetInterchangeCheck">niDMM_ResetInterchangeCheck</a>
                                                </li>
                                                <li><a href="NI-DMM-Utility-Functions#niDMM_GetNextCoercionRecord">niDMM_GetNextCoercionRecord</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Configuration-Attributes">Configuration Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_RESOLUTION_ABSOLUTE">NIDMM_ATTRIBUTE_RESOLUTION_ABSOLUTE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_APERTURE_TIME">NIDMM_ATTRIBUTE_APERTURE_TIME</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_APERTURE_TIME_UNITS">NIDMM_ATTRIBUTE_APERTURE_TIME_UNITS</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_NUMBER_OF_AVERAGES">NIDMM_ATTRIBUTE_NUMBER_OF_AVERAGES</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_OPERATION_MODE">NIDMM_ATTRIBUTE_OPERATION_MODE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_SETTLE_TIME">NIDMM_ATTRIBUTE_SETTLE_TIME</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_AUTO_RANGE_VALUE">NIDMM_ATTRIBUTE_AUTO_RANGE_VALUE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_RESOLUTION_DIGITS">NIDMM_ATTRIBUTE_RESOLUTION_DIGITS</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_FUNCTION">NIDMM_ATTRIBUTE_FUNCTION</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_ADC_CALIBRATION">NIDMM_ATTRIBUTE_ADC_CALIBRATION</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_AUTO_ZERO">NIDMM_ATTRIBUTE_AUTO_ZERO</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_DC_BIAS">NIDMM_ATTRIBUTE_DC_BIAS</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_LC_CALCULATION_MODEL">NIDMM_ATTRIBUTE_LC_CALCULATION_MODEL</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_CABLE_COMP_TYPE">NIDMM_ATTRIBUTE_CABLE_COMP_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_OPEN_CABLE_COMP_CONDUCTANCE">NIDMM_ATTRIBUTE_OPEN_CABLE_COMP_CONDUCTANCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_OPEN_CABLE_COMP_SUSCEPTANCE">NIDMM_ATTRIBUTE_OPEN_CABLE_COMP_SUSCEPTANCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_LC_NUMBER_MEAS_TO_AVERAGE">NIDMM_ATTRIBUTE_LC_NUMBER_MEAS_TO_AVERAGE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_SHORT_CABLE_COMP_REACTANCE">NIDMM_ATTRIBUTE_SHORT_CABLE_COMP_REACTANCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_SHORT_CABLE_COMP_RESISTANCE">NIDMM_ATTRIBUTE_SHORT_CABLE_COMP_RESISTANCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_CURRENT_SOURCE">NIDMM_ATTRIBUTE_CURRENT_SOURCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_DC_NOISE_REJECTION">NIDMM_ATTRIBUTE_DC_NOISE_REJECTION</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_FREQ_VOLTAGE_AUTO_RANGE">NIDMM_ATTRIBUTE_FREQ_VOLTAGE_AUTO_RANGE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_FREQ_VOLTAGE_RANGE">NIDMM_ATTRIBUTE_FREQ_VOLTAGE_RANGE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_INPUT_RESISTANCE">NIDMM_ATTRIBUTE_INPUT_RESISTANCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_AC_MAX_FREQ">NIDMM_ATTRIBUTE_AC_MAX_FREQ</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_AC_MIN_FREQ">NIDMM_ATTRIBUTE_AC_MIN_FREQ</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_OFFSET_COMP_OHMS">NIDMM_ATTRIBUTE_OFFSET_COMP_OHMS</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_POWERLINE_FREQ">NIDMM_ATTRIBUTE_POWERLINE_FREQ</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_SHUNT_VALUE">NIDMM_ATTRIBUTE_SHUNT_VALUE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_RTD_A">NIDMM_ATTRIBUTE_TEMP_RTD_A</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_RTD_B">NIDMM_ATTRIBUTE_TEMP_RTD_B</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_RTD_C">NIDMM_ATTRIBUTE_TEMP_RTD_C</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_RTD_RES">NIDMM_ATTRIBUTE_TEMP_RTD_RES</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_RTD_TYPE">NIDMM_ATTRIBUTE_TEMP_RTD_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_TC_FIXED_REF_JUNC">NIDMM_ATTRIBUTE_TEMP_TC_FIXED_REF_JUNC</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_TC_REF_JUNC_TYPE">NIDMM_ATTRIBUTE_TEMP_TC_REF_JUNC_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_TC_TYPE">NIDMM_ATTRIBUTE_TEMP_TC_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_THERMISTOR_A">NIDMM_ATTRIBUTE_TEMP_THERMISTOR_A</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_THERMISTOR_B">NIDMM_ATTRIBUTE_TEMP_THERMISTOR_B</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_THERMISTOR_C">NIDMM_ATTRIBUTE_TEMP_THERMISTOR_C</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_THERMISTOR_TYPE">NIDMM_ATTRIBUTE_TEMP_THERMISTOR_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_TEMP_TRANSDUCER_TYPE">NIDMM_ATTRIBUTE_TEMP_TRANSDUCER_TYPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_RANGE">NIDMM_ATTRIBUTE_RANGE</a>
                                                </li>
                                                <li><a href="NI-DMM-Configuration-Attributes#NIDMM_ATTRIBUTE_APERTURE_TIME_UNITS">NIDMM_ATTRIBUTE_APERTURE_TIME_UNITS</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Inherent-IVI-Attributes">Inherent IVI Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_RESOURCE_DESCRIPTOR">NIDMM_ATTRIBUTE_RESOURCE_DESCRIPTOR</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_LOGICAL_NAME">NIDMM_ATTRIBUTE_LOGICAL_NAME</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_CHANNEL_COUNT">NIDMM_ATTRIBUTE_CHANNEL_COUNT</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION">NIDMM_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_INSTRUMENT_MANUFACTURER">NIDMM_ATTRIBUTE_INSTRUMENT_MANUFACTURER</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_INSTRUMENT_MODEL">NIDMM_ATTRIBUTE_INSTRUMENT_MODEL</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_INSTR_SERIAL_NUMBER">NIDMM_ATTRIBUTE_INSTR_SERIAL_NUMBER</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_GROUP_CAPABILITIES">NIDMM_ATTRIBUTE_GROUP_CAPABILITIES</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS">NIDMM_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_CACHE">NIDMM_ATTRIBUTE_CACHE</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_DRIVER_SETUP">NIDMM_ATTRIBUTE_DRIVER_SETUP</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_INTERCHANGE_CHECK">NIDMM_ATTRIBUTE_INTERCHANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_QUERY_INSTRUMENT_STATUS">NIDMM_ATTRIBUTE_QUERY_INSTRUMENT_STATUS</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_RANGE_CHECK">NIDMM_ATTRIBUTE_RANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_RECORD_COERCIONS">NIDMM_ATTRIBUTE_RECORD_COERCIONS</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SIMULATE">NIDMM_ATTRIBUTE_SIMULATE</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MAJOR_VERSION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MAJOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MINOR_VERSION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MINOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_REVISION">NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_REVISION</a>
                                                </li>
                                                <li><a href="NI-DMM-Inherent-IVI-Attributes#NIDMM_ATTRIBUTE_ID_QUERY_RESPONSE">NIDMM_ATTRIBUTE_ID_QUERY_RESPONSE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-DMM-Multi-Point-Acquisition-Attributes">Multi Point
                                                        Acquisition Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_BUFFER_SIZE">NIDMM_ATTRIBUTE_BUFFER_SIZE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_LATENCY">NIDMM_ATTRIBUTE_LATENCY</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_SAMPLE_COUNT">NIDMM_ATTRIBUTE_SAMPLE_COUNT</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_SAMPLE_DELAY_MODE">NIDMM_ATTRIBUTE_SAMPLE_DELAY_MODE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_SAMPLE_INTERVAL">NIDMM_ATTRIBUTE_SAMPLE_INTERVAL</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_SAMPLE_TRIGGER_SLOPE">NIDMM_ATTRIBUTE_SAMPLE_TRIGGER_SLOPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_SAMPLE_TRIGGER">NIDMM_ATTRIBUTE_SAMPLE_TRIGGER</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_TRIGGER_COUNT">NIDMM_ATTRIBUTE_TRIGGER_COUNT</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_MEAS_COMPLETE_DEST">NIDMM_ATTRIBUTE_MEAS_COMPLETE_DEST</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_MEAS_DEST_SLOPE">NIDMM_ATTRIBUTE_MEAS_DEST_SLOPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_TRIGGER_DELAY">NIDMM_ATTRIBUTE_TRIGGER_DELAY</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_TRIGGER_SLOPE">NIDMM_ATTRIBUTE_TRIGGER_SLOPE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_TRIGGER_SOURCE">NIDMM_ATTRIBUTE_TRIGGER_SOURCE</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_WAVEFORM_COUPLING">NIDMM_ATTRIBUTE_WAVEFORM_COUPLING</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_WAVEFORM_POINTS">NIDMM_ATTRIBUTE_WAVEFORM_POINTS</a>
                                                </li>
                                                <li><a href="NI-DMM-Multi-Point-Acquisition-Attributes#NIDMM_ATTRIBUTE_WAVEFORM_RATE">NIDMM_ATTRIBUTE_WAVEFORM_RATE</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-FGEN details block------------------- -->
                <details>
                        <summary><a href="NI-FGEN-C-Function-Reference">NI-FGEN</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-FGEN-Setup-Functions">Setup Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Setup-Functions#niFgen_init">niFgen_init</a></li>
                                                <li><a href="NI-FGEN-Setup-Functions#niFgen_InitializeWithChannels">niFgen_InitializeWithChannels</a></li>
                                                <li><a href="NI-FGEN-Setup-Functions#niFgen_InitWithOptions">niFgen_InitWithOptions</a></li>
                                                <li><a href="NI-FGEN-Setup-Functions#niFgen_close">niFgen_close</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Configuration-Functions">Configuration Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_ConfigureOperationMode">niFgen_ConfigureOperationMode</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_ConfigureOutputMode">niFgen_ConfigureOutputMode</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_ConfigureChannels">niFgen_ConfigureChannels</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_ConfigureOutputEnabled">niFgen_ConfigureOutputEnabled</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_ConfigureOutputImpedance">niFgen_ConfigureOutputImpedance</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_EnableAnalogFilter">niFgen_EnableAnalogFilter</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_DisableAnalogFilter">niFgen_DisableAnalogFilter</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_EnableDigitalFilter">niFgen_EnableDigitalFilter</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_DisableDigitalFilter">niFgen_DisableDigitalFilter</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_EnableDigitalPatterning">niFgen_EnableDigitalPatterning</a></li>
                                                <li><a href="NI-FGEN-Configuration-Functions#niFgen_DisableDigitalPatterning">niFgen_DisableDigitalPatterning</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Standard-Output-Functions">Standard Output Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Standard-Output-Functions#niFgen_ConfigureStandardWaveform">niFgen_ConfigureStandardWaveform</a></li>
                                                <li><a href="NI-FGEN-Standard-Output-Functions#niFgen_DefineUserStandardWaveform">niFgen_DefineUserStandardWaveform</a></li>
                                                <li><a href="NI-FGEN-Standard-Output-Functions#niFgen_ClearUserStandardWaveform">niFgen_ClearUserStandardWaveform</a></li>
                                                <li><a href="NI-FGEN-Standard-Output-Functions#niFgen_ConfigureFrequency">niFgen_ConfigureFrequency</a></li>
                                                <li><a href="NI-FGEN-Standard-Output-Functions#niFgen_ConfigureAmplitude">niFgen_ConfigureAmplitude</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Frequency-List-Output-Functions">Frequency List Output Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Frequency-List-Output-Functions#niFgen_CreateFreqList">niFgen_CreateFreqList</a></li>
                                                <li><a href="NI-FGEN-Frequency-List-Output-Functions#niFgen_ConfigureFreqList">niFgen_ConfigureFreqList</a></li>
                                                <li><a href="NI-FGEN-Frequency-List-Output-Functions#niFgen_ClearFreqList">niFgen_ClearFreqList</a></li>
                                                <li><a href="NI-FGEN-Frequency-List-Output-Functions#niFgen_QueryFreqListCapabilities">niFgen_QueryFreqListCapabilities</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions">Arbitrary Waveform Output Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureGain">niFgen_ConfigureGain</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureSampleRate">niFgen_ConfigureSampleRate</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_QueryArbWfmCapabilities">niFgen_QueryArbWfmCapabilities</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformF64">niFgen_CreateWaveformF64</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformI16">niFgen_CreateWaveformI16</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformComplexF64">niFgen_CreateWaveformComplexF64</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformFromFileI16">niFgen_CreateWaveformFromFileI16</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformFromFileF64">niFgen_CreateWaveformFromFileF64</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_CreateWaveformFromFileHWS">niFgen_CreateWaveformFromFileHWS</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureArbWaveform">niFgen_ConfigureArbWaveform</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ClearArbWaveform">niFgen_ClearArbWaveform</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions">Arbitrary Sequence Output Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_QueryArbSeqCapabilities">niFgen_QueryArbSeqCapabilities</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_CreateArbSequence">niFgen_CreateArbSequence</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_CreateAdvancedArbSequence">niFgen_CreateAdvancedArbSequence</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_ConfigureArbSequence">niFgen_ConfigureArbSequence</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_ClearArbSequence">niFgen_ClearArbSequence</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_ClearArbMemory">niFgen_ClearArbMemory</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Incremental-Waveform-Write-Functions">Incremental Waveform Write Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_AllocateWaveform">niFgen_AllocateWaveform</a></li>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_SetWaveformNextWritePosition">niFgen_SetWaveformNextWritePosition</a></li>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_WriteWaveform">niFgen_WriteWaveform</a></li>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_WriteWaveformComplexF64">niFgen_WriteWaveformComplexF64</a></li>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_WriteBinary16Waveform">niFgen_WriteBinary16Waveform</a></li>
                                                <li><a href="NI-FGEN-Incremental-Waveform-Write-Functions#niFgen_WriteComplexBinary16Waveform">niFgen_WriteComplexBinary16Waveform</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Configure-Clock-Functions">Configure Clock Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Configure-Clock-Functions#niFgen_ConfigureReferenceClock">niFgen_ConfigureReferenceClock</a></li>
                                                <li><a href="NI-FGEN-Configure-Clock-Functions#niFgen_ConfigureSampleClockSource">niFgen_ConfigureSampleClockSource</a></li>
                                                <li><a href="NI-FGEN-Configure-Clock-Functions#niFgen_ConfigureClockMode">niFgen_ConfigureClockMode</a></li>
                                                <li><a href="NI-FGEN-Configure-Clock-Functions#niFgen_AdjustSampleClockRelativeDelay">niFgen_AdjustSampleClockRelativeDelay</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Trigger-And-Syncronizations-Functions">Trigger And Syncronizations Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureDigitalEdgeStartTrigger">niFgen_ConfigureDigitalEdgeStartTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureP2PEndpointFullnessStartTrigger">niFgen_ConfigureP2PEndpointFullnessStartTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureSoftwareEdgeStartTrigger">niFgen_ConfigureSoftwareEdgeStartTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_DisableStartTrigger">niFgen_DisableStartTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureDigitalEdgeScriptTrigger">niFgen_ConfigureDigitalEdgeScriptTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureDigitalLevelScriptTrigger">niFgen_ConfigureDigitalLevelScriptTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureSoftwareEdgeScriptTrigger">niFgen_ConfigureSoftwareEdgeScriptTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_DisableScriptTrigger">niFgen_DisableScriptTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureTriggerMode">niFgen_ConfigureTriggerMode</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_SendSoftwareEdgeTrigger">niFgen_SendSoftwareEdgeTrigger</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ConfigureSynchronization">niFgen_ConfigureSynchronization</a></li>
                                                <li><a href="NI-FGEN-Trigger-And-Syncronizations-Functions#niFgen_ExportSignal">niFgen_ExportSignal</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-5404-Routing-Function">5404 Routing Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-5404-Routing-Function#niFgen_RouteSignalOut">niFgen_RouteSignalOut</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Script-Output-Functions">Script Output Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_AllocateNamedWaveform">niFgen_AllocateNamedWaveform</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_SetNamedWaveformNextWritePosition">niFgen_SetNamedWaveformNextWritePosition</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_WriteNamedWaveformF64">niFgen_WriteNamedWaveformF64</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_WriteNamedWaveformI16">niFgen_WriteNamedWaveformI16</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_WriteNamedWaveformComplexF64">niFgen_WriteNamedWaveformComplexF64</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_WriteNamedComplexWaveformI16">niFgen_WriteNamedComplexWaveformI16</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_DeleteNamedWaveform">niFgen_DeleteNamedWaveform</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_WriteScript">niFgen_WriteScript</a></li>
                                                <li><a href="NI-FGEN-Script-Output-Functions#niFgen_DeleteScript">niFgen_DeleteScript</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Configure-Onboard-Signal-Processing-Functions">Configure Onboard Signal Processing Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Configure-Onboard-Signal-Processing-Functions#niFgen_ConfigureCustomFIRFilterCoefficients">niFgen_ConfigureCustomFIRFilterCoefficients</a></li>
                                                <li><a href="NI-FGEN-Configure-Onboard-Signal-Processing-Functions#niFgen_GetFIRFilterCoefficients">niFgen_GetFIRFilterCoefficients</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Configure-Peer-To-Peer-Functions">Configure Peer To Peer Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Configure-Peer-To-Peer-Functions#niFgen_ManualEnableP2PStream">niFgen_ManualEnableP2PStream</a></li>
                                                <li><a href="NI-FGEN-Configure-Peer-To-Peer-Functions#niFgen_WriteP2PEndpointI16">niFgen_WriteP2PEndpointI16</a></li>
                                                <li><a href="NI-FGEN-Configure-Peer-To-Peer-Functions#niFgen_GetStreamEndpointHandle">niFgen_GetStreamEndpointHandle</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Attribute-Functions">Attribute Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViInt32">niFgen_SetAttributeViInt32</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViInt64">niFgen_SetAttributeViInt64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViReal64">niFgen_SetAttributeViReal64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViString">niFgen_SetAttributeViString</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViBoolean">niFgen_SetAttributeViBoolean</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_SetAttributeViSession">niFgen_SetAttributeViSession</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViInt32">niFgen_GetAttributeViInt32</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViInt64">niFgen_GetAttributeViInt64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViReal64">niFgen_GetAttributeViReal64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViString">niFgen_GetAttributeViString</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViBoolean">niFgen_GetAttributeViBoolean</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_GetAttributeViSession">niFgen_GetAttributeViSession</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViInt32">niFgen_CheckAttributeViInt32</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViInt64">niFgen_CheckAttributeViInt64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViReal64">niFgen_CheckAttributeViReal64</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViString">niFgen_CheckAttributeViString</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViBoolean">niFgen_CheckAttributeViBoolean</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_CheckAttributeViSession">niFgen_CheckAttributeViSession</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_ResetAttribute">niFgen_ResetAttribute</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_ImportAttributeConfigurationFile">niFgen_ImportAttributeConfigurationFile</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_ExportAttributeConfigurationFile">niFgen_ExportAttributeConfigurationFile</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_ImportAttributeConfigurationBuffer">niFgen_ImportAttributeConfigurationBuffer</a></li>
                                                <li><a href="NI-FGEN-Attribute-Functions#niFgen_ExportAttributeConfigurationBuffer">niFgen_ExportAttributeConfigurationBuffer</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Waveform-Control-Functions">Waveform Control Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Waveform-Control-Functions#niFgen_InitiateGeneration">niFgen_InitiateGeneration</a></li>
                                                <li><a href="NI-FGEN-Waveform-Control-Functions#niFgen_AbortGeneration">niFgen_AbortGeneration</a></li>
                                                <li><a href="NI-FGEN-Waveform-Control-Functions#niFgen_SendSoftwareEdgeTrigger">niFgen_SendSoftwareEdgeTrigger</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Utility-Functions">Utility Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_GetHardwareState">niFgen_GetHardwareState</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_WaitUntilDone">niFgen_WaitUntilDone</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_IsDone">niFgen_IsDone</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_ResetWithDefaults">niFgen_ResetWithDefaults</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_ResetDevice">niFgen_ResetDevice</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_Disable">niFgen_Disable</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_self_test">niFgen_self_test</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_revision_query">niFgen_revision_query</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_GetNextCoercionRecord">niFgen_GetNextCoercionRecord</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_LockSession">niFgen_LockSession</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_UnlockSession">niFgen_UnlockSession</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_Commit">niFgen_Commit</a></li>
                                                <li><a href="NI-FGEN-Utility-Functions#niFgen_reset">niFgen_reset</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Error-Functions">Error Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Error-Functions#niFgen_error_query">niFgen_error_query</a></li>
                                                <li><a href="NI-FGEN-Error-Functions#niFgen_ErrorHandler">niFgen_ErrorHandler</a></li>
                                                <li><a href="NI-FGEN-Error-Functions#niFgen_error_message">niFgen_error_message</a></li>
                                                <li><a href="NI-FGEN-Error-Functions#niFgen_GetError">niFgen_GetError</a></li>
                                                <li><a href="NI-FGEN-Error-Functions#niFgen_ClearError">niFgen_ClearError</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Interchangeability-Info-Functions">Interchangeability Info Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Interchangeability-Info-Functions#niFgen_GetNextInterchangeWarning">niFgen_GetNextInterchangeWarning</a></li>
                                                <li><a href="NI-FGEN-Interchangeability-Info-Functions#niFgen_ClearInterchangeWarnings">niFgen_ClearInterchangeWarnings</a></li>
                                                <li><a href="NI-FGEN-Interchangeability-Info-Functions#niFgen_ResetInterchangeCheck">niFgen_ResetInterchangeCheck</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Calibration-Functions">Calibration Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_SelfCal">niFgen_SelfCal</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetSelfCalSupported">niFgen_GetSelfCalSupported</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetSelfCalLastDateAndTime">niFgen_GetSelfCalLastDateAndTime</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetExtCalLastDateAndTime">niFgen_GetExtCalLastDateAndTime</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetSelfCalLastTemp">niFgen_GetSelfCalLastTemp</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetExtCalLastTemp">niFgen_GetExtCalLastTemp</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_GetExtCalRecommendedInterval">niFgen_GetExtCalRecommendedInterval</a></li>
                                                <li><a href="NI-FGEN-Calibration-Functions#niFgen_ReadCurrentTemperature">niFgen_ReadCurrentTemperature</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Output-Attributes">Output Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_OUTPUT_MODE">NIFGEN_ATTRIBUTE_OUTPUT_MODE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_OUTPUT_ENABLED">NIFGEN_ATTRIBUTE_OUTPUT_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_GAIN">NIFGEN_ATTRIBUTE_DIGITAL_GAIN</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_ANALOG_PATH">NIFGEN_ATTRIBUTE_ANALOG_PATH</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_LOAD_IMPEDANCE">NIFGEN_ATTRIBUTE_LOAD_IMPEDANCE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_OUTPUT_IMPEDANCE">NIFGEN_ATTRIBUTE_OUTPUT_IMPEDANCE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_TERMINAL_CONFIGURATION">NIFGEN_ATTRIBUTE_TERMINAL_CONFIGURATION</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_COMMON_MODE_OFFSET">NIFGEN_ATTRIBUTE_COMMON_MODE_OFFSET</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_CHANNEL_DELAY">NIFGEN_ATTRIBUTE_CHANNEL_DELAY</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_ABSOLUTE_DELAY">NIFGEN_ATTRIBUTE_ABSOLUTE_DELAY</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_ANALOG_FILTER_ENABLED">NIFGEN_ATTRIBUTE_ANALOG_FILTER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_FILTER_ENABLED">NIFGEN_ATTRIBUTE_DIGITAL_FILTER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_FILTER_INTERPOLATION_FACTOR">NIFGEN_ATTRIBUTE_DIGITAL_FILTER_INTERPOLATION_FACTOR</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_FLATNESS_CORRECTION_ENABLED">NIFGEN_ATTRIBUTE_FLATNESS_CORRECTION_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_ANALOG_DATA_MASK">NIFGEN_ATTRIBUTE_ANALOG_DATA_MASK</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_ANALOG_STATIC_VALUE">NIFGEN_ATTRIBUTE_ANALOG_STATIC_VALUE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_DATA_MASK">NIFGEN_ATTRIBUTE_DIGITAL_DATA_MASK</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_STATIC_VALUE">NIFGEN_ATTRIBUTE_DIGITAL_STATIC_VALUE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_AUX_POWER_ENABLED">NIFGEN_ATTRIBUTE_AUX_POWER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_PATTERN_ENABLED">NIFGEN_ATTRIBUTE_DIGITAL_PATTERN_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_IDLE_BEHAVIOR">NIFGEN_ATTRIBUTE_IDLE_BEHAVIOR</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_IDLE_VALUE">NIFGEN_ATTRIBUTE_IDLE_VALUE</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_WAIT_BEHAVIOR">NIFGEN_ATTRIBUTE_WAIT_BEHAVIOR</a></li>
                                                <li><a href="NI-FGEN-Output-Attributes#NIFGEN_ATTRIBUTE_WAIT_VALUE">NIFGEN_ATTRIBUTE_WAIT_VALUE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Arbitrary-Waveform-Attributes">Arbitrary Waveform Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_GAIN">NIFGEN_ATTRIBUTE_ARB_GAIN</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_OFFSET">NIFGEN_ATTRIBUTE_ARB_OFFSET</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_WAVEFORM_HANDLE">NIFGEN_ATTRIBUTE_ARB_WAVEFORM_HANDLE</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_MARKER_POSITION">NIFGEN_ATTRIBUTE_ARB_MARKER_POSITION</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_REPEAT_COUNT">NIFGEN_ATTRIBUTE_ARB_REPEAT_COUNT</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_ARB_SEQUENCE_HANDLE">NIFGEN_ATTRIBUTE_ARB_SEQUENCE_HANDLE</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MAX_NUM_SEQUENCES">NIFGEN_ATTRIBUTE_MAX_NUM_SEQUENCES</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MAX_SEQUENCE_LENGTH">NIFGEN_ATTRIBUTE_MAX_SEQUENCE_LENGTH</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MIN_SEQUENCE_LENGTH">NIFGEN_ATTRIBUTE_MIN_SEQUENCE_LENGTH</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MAX_LOOP_COUNT">NIFGEN_ATTRIBUTE_MAX_LOOP_COUNT</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_SCRIPT_TO_GENERATE">NIFGEN_ATTRIBUTE_SCRIPT_TO_GENERATE</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_WAVEFORM_QUANTUM">NIFGEN_ATTRIBUTE_WAVEFORM_QUANTUM</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MAX_NUM_WAVEFORMS">NIFGEN_ATTRIBUTE_MAX_NUM_WAVEFORMS</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MIN_WAVEFORM_SIZE">NIFGEN_ATTRIBUTE_MIN_WAVEFORM_SIZE</a></li>
                                                <li><a href="NI-FGEN-Arbitrary-Waveform-Attributes#NIFGEN_ATTRIBUTE_MAX_WAVEFORM_SIZE">NIFGEN_ATTRIBUTE_MAX_WAVEFORM_SIZE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Data-Transfer-Attributes">Data Transfer Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DATA_TRANSFER_BLOCK_SIZE">NIFGEN_ATTRIBUTE_DATA_TRANSFER_BLOCK_SIZE</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_FILE_TRANSFER_BLOCK_SIZE">NIFGEN_ATTRIBUTE_FILE_TRANSFER_BLOCK_SIZE</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_BANDWIDTH">NIFGEN_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_BANDWIDTH</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DIRECT_DMA_ENABLED">NIFGEN_ATTRIBUTE_DIRECT_DMA_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DIRECT_DMA_WINDOW_ADDRESS">NIFGEN_ATTRIBUTE_DIRECT_DMA_WINDOW_ADDRESS</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DIRECT_DMA_WINDOW_SIZE">NIFGEN_ATTRIBUTE_DIRECT_DMA_WINDOW_SIZE</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_STREAMING_WAVEFORM_NAME">NIFGEN_ATTRIBUTE_STREAMING_WAVEFORM_NAME</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_STREAMING_WAVEFORM_HANDLE">NIFGEN_ATTRIBUTE_STREAMING_WAVEFORM_HANDLE</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_STREAMING_SPACE_AVAILABLE_IN_WAVEFORM">NIFGEN_ATTRIBUTE_STREAMING_SPACE_AVAILABLE_IN_WAVEFORM</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_STREAMING_WRITE_TIMEOUT">NIFGEN_ATTRIBUTE_STREAMING_WRITE_TIMEOUT</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_IN_FLIGHT_READS">NIFGEN_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_IN_FLIGHT_READS</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_PCI_DMA_OPTIMIZATIONS_ENABLED">NIFGEN_ATTRIBUTE_PCI_DMA_OPTIMIZATIONS_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Data-Transfer-Attributes#NIFGEN_ATTRIBUTE_DATA_TRANSFER_PREFERRED_PACKET_SIZE">NIFGEN_ATTRIBUTE_DATA_TRANSFER_PREFERRED_PACKET_SIZE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Onboard-Signal-Processing-Attributes">Onboard Signal Processing Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_ENABLED">NIFGEN_ATTRIBUTE_OSP_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_IQ_RATE">NIFGEN_ATTRIBUTE_OSP_IQ_RATE</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE">NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_MODE">NIFGEN_ATTRIBUTE_OSP_MODE</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CARRIER_ENABLED">NIFGEN_ATTRIBUTE_OSP_CARRIER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CARRIER_FREQUENCY">NIFGEN_ATTRIBUTE_OSP_CARRIER_FREQUENCY</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FREQUENCY_SHIFT">NIFGEN_ATTRIBUTE_OSP_FREQUENCY_SHIFT</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_FLAT_PASSBAND">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_FLAT_PASSBAND</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_RAISED_COSINE_ALPHA">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_RAISED_COSINE_ALPHA</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ROOT_RAISED_COSINE_ALPHA">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ROOT_RAISED_COSINE_ALPHA</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_GAUSSIAN_BT">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_GAUSSIAN_BT</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_I">NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_I</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_Q">NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_Q</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_I">NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_I</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_Q">NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_Q</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_I">NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_I</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_Q">NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_Q</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ENABLED">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_INTERPOLATION">NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_INTERPOLATION</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_ENABLED">NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_GAIN">NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_GAIN</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_INTERPOLATION">NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_INTERPOLATION</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_COMPENSATE_FOR_FILTER_GROUP_DELAY">NIFGEN_ATTRIBUTE_OSP_COMPENSATE_FOR_FILTER_GROUP_DELAY</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_OVERFLOW_ERROR_REPORTING">NIFGEN_ATTRIBUTE_OSP_OVERFLOW_ERROR_REPORTING</a></li>
                                                <li><a href="NI-FGEN-Onboard-Signal-Processing-Attributes#NIFGEN_ATTRIBUTE_OSP_OVERFLOW_STATUS">NIFGEN_ATTRIBUTE_OSP_OVERFLOW_STATUS</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Peer-to-Peer-Attributes">Peer To Peer Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENABLED">NIFGEN_ATTRIBUTE_P2P_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DESTINATION_CHANNELS">NIFGEN_ATTRIBUTE_P2P_DESTINATION_CHANNELS</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_SIZE">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_SIZE</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_SPACE_AVAILABLE_IN_ENDPOINT">NIFGEN_ATTRIBUTE_P2P_SPACE_AVAILABLE_IN_ENDPOINT</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_MOST_SPACE_AVAILABLE_IN_ENDPOINT">NIFGEN_ATTRIBUTE_P2P_MOST_SPACE_AVAILABLE_IN_ENDPOINT</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_COUNT">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_COUNT</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_INTERVAL">NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_INTERVAL</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_INITIAL_CREDITS">NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_INITIAL_CREDITS</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_MANUAL_CONFIGURATION_ENABLED">NIFGEN_ATTRIBUTE_P2P_MANUAL_CONFIGURATION_ENABLED</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_ADDRESS">NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_ADDRESS</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_ADDRESS_TYPE">NIFGEN_ATTRIBUTE_P2P_DATA_TRANSFER_PERMISSION_ADDRESS_TYPE</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_ADDRESS">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_ADDRESS</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_ADDRESS_TYPE">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_ADDRESS_TYPE</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_SIZE">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_WINDOW_SIZE</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_ADDRESS">NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_ADDRESS</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_ADDRESS_TYPE">NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_ADDRESS_TYPE</a></li>
                                                <li><a href="NI-FGEN-Peer-to-Peer-Attributes#NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_VALUE">NIFGEN_ATTRIBUTE_P2P_DONE_NOTIFICATION_VALUE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Standard-Function-Attributes">Standard Function Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_WAVEFORM">NIFGEN_ATTRIBUTE_FUNC_WAVEFORM</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_AMPLITUDE">NIFGEN_ATTRIBUTE_FUNC_AMPLITUDE</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_DC_OFFSET">NIFGEN_ATTRIBUTE_FUNC_DC_OFFSET</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_START_PHASE">NIFGEN_ATTRIBUTE_FUNC_START_PHASE</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_DUTY_CYCLE_HIGH">NIFGEN_ATTRIBUTE_FUNC_DUTY_CYCLE_HIGH</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_SYNC_DUTY_CYCLE_HIGH">NIFGEN_ATTRIBUTE_SYNC_DUTY_CYCLE_HIGH</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_SYNC_OUT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_SYNC_OUT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_FREQUENCY">NIFGEN_ATTRIBUTE_FUNC_FREQUENCY</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_MAX_BUFFER_SIZE">NIFGEN_ATTRIBUTE_FUNC_MAX_BUFFER_SIZE</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FUNC_BUFFER_SIZE">NIFGEN_ATTRIBUTE_FUNC_BUFFER_SIZE</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FREQ_LIST_HANDLE">NIFGEN_ATTRIBUTE_FREQ_LIST_HANDLE</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_MAX_NUM_FREQ_LISTS">NIFGEN_ATTRIBUTE_MAX_NUM_FREQ_LISTS</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_MAX_FREQ_LIST_LENGTH">NIFGEN_ATTRIBUTE_MAX_FREQ_LIST_LENGTH</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_MIN_FREQ_LIST_LENGTH">NIFGEN_ATTRIBUTE_MIN_FREQ_LIST_LENGTH</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_FREQ_LIST_DURATION_QUANTUM">NIFGEN_ATTRIBUTE_FREQ_LIST_DURATION_QUANTUM</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_MAX_FREQ_LIST_DURATION">NIFGEN_ATTRIBUTE_MAX_FREQ_LIST_DURATION</a></li>
                                                <li><a href="NI-FGEN-Standard-Function-Attributes#NIFGEN_ATTRIBUTE_MIN_FREQ_LIST_DURATION">NIFGEN_ATTRIBUTE_MIN_FREQ_LIST_DURATION</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Clock-Attributes">Clock Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_REF_CLOCK_FREQUENCY">NIFGEN_ATTRIBUTE_REF_CLOCK_FREQUENCY</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_REFERENCE_CLOCK_SOURCE">NIFGEN_ATTRIBUTE_REFERENCE_CLOCK_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#>NIFGEN_ATTRIBUTE_EXPORTED_REFERENCE_CLOCK_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_REFERENCE_CLOCK_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_ONBOARD_REFERENCE_CLOCK_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_ONBOARD_REFERENCE_CLOCK_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_ARB_SAMPLE_RATE">NIFGEN_ATTRIBUTE_ARB_SAMPLE_RATE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_CLOCK_MODE">NIFGEN_ATTRIBUTE_CLOCK_MODE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_SOURCE">NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_DIVISOR">NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_DIVISOR</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_TIMEBASE_RATE">NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_TIMEBASE_RATE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_TIMEBASE_SOURCE">NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_TIMEBASE_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_TIMEBASE_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_TIMEBASE_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_TIMEBASE_DIVISOR">NIFGEN_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_TIMEBASE_DIVISOR</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXTERNAL_SAMPLE_CLOCK_MULTIPLIER">NIFGEN_ATTRIBUTE_EXTERNAL_SAMPLE_CLOCK_MULTIPLIER</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_ABSOLUTE_DELAY">NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_ABSOLUTE_DELAY</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_EXTERNAL_CLOCK_DELAY_BINARY_VALUE">NIFGEN_ATTRIBUTE_EXTERNAL_CLOCK_DELAY_BINARY_VALUE</a></li>
                                                <li><a href="NI-FGEN-Clock-Attributes#NIFGEN_ATTRIBUTE_OSCILLATOR_PHASE_DAC_VALUE">NIFGEN_ATTRIBUTE_OSCILLATOR_PHASE_DAC_VALUE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Event-Attributes">Event Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_MARKER_EVENT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_OUTPUT_BEHAVIOR">NIFGEN_ATTRIBUTE_MARKER_EVENT_OUTPUT_BEHAVIOR</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_POLARITY">NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_POLARITY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_WIDTH_UNITS">NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_WIDTH_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_WIDTH">NIFGEN_ATTRIBUTE_MARKER_EVENT_PULSE_WIDTH</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_TOGGLE_INITIAL_STATE">NIFGEN_ATTRIBUTE_MARKER_EVENT_TOGGLE_INITIAL_STATE</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_DELAY_UNITS">NIFGEN_ATTRIBUTE_MARKER_EVENT_DELAY_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_DELAY">NIFGEN_ATTRIBUTE_MARKER_EVENT_DELAY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_LATCHED_STATUS">NIFGEN_ATTRIBUTE_MARKER_EVENT_LATCHED_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_ALL_MARKER_EVENTS_LATCHED_STATUS">NIFGEN_ATTRIBUTE_ALL_MARKER_EVENTS_LATCHED_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENT_LIVE_STATUS">NIFGEN_ATTRIBUTE_MARKER_EVENT_LIVE_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_ALL_MARKER_EVENTS_LIVE_STATUS">NIFGEN_ATTRIBUTE_ALL_MARKER_EVENTS_LIVE_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_DATA_BIT_NUMBER">NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_DATA_BIT_NUMBER</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_LEVEL_POLARITY">NIFGEN_ATTRIBUTE_DATA_MARKER_EVENT_LEVEL_POLARITY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_LEVEL_ACTIVE_LEVEL">NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_LEVEL_ACTIVE_LEVEL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_LIVE_STATUS">NIFGEN_ATTRIBUTE_READY_FOR_START_EVENT_LIVE_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_STARTED_EVENT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_OUTPUT_BEHAVIOR">NIFGEN_ATTRIBUTE_STARTED_EVENT_OUTPUT_BEHAVIOR</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_POLARITY">NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_POLARITY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_WIDTH_UNITS">NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_WIDTH_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_WIDTH">NIFGEN_ATTRIBUTE_STARTED_EVENT_PULSE_WIDTH</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_LEVEL_ACTIVE_LEVEL">NIFGEN_ATTRIBUTE_STARTED_EVENT_LEVEL_ACTIVE_LEVEL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_DELAY">NIFGEN_ATTRIBUTE_STARTED_EVENT_DELAY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_DELAY_UNITS">NIFGEN_ATTRIBUTE_STARTED_EVENT_DELAY_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_STARTED_EVENT_LATCHED_STATUS">NIFGEN_ATTRIBUTE_STARTED_EVENT_LATCHED_STATUS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_OUTPUT_BEHAVIOR">NIFGEN_ATTRIBUTE_DONE_EVENT_OUTPUT_BEHAVIOR</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_DONE_EVENT_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_POLARITY">NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_POLARITY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_WIDTH_UNITS">NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_WIDTH_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_WIDTH">NIFGEN_ATTRIBUTE_DONE_EVENT_PULSE_WIDTH</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_LEVEL_ACTIVE_LEVEL">NIFGEN_ATTRIBUTE_DONE_EVENT_LEVEL_ACTIVE_LEVEL</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_DELAY">NIFGEN_ATTRIBUTE_DONE_EVENT_DELAY</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_DELAY_UNITS">NIFGEN_ATTRIBUTE_DONE_EVENT_DELAY_UNITS</a></li>
                                                <li><a href="NI-FGEN-Event-Attributes#NIFGEN_ATTRIBUTE_DONE_EVENT_LATCHED_STATUS">NIFGEN_ATTRIBUTE_DONE_EVENT_LATCHED_STATUS</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Triggering-Attributes">Triggering Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_TRIGGER_MODE">NIFGEN_ATTRIBUTE_TRIGGER_MODE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_START_TRIGGER_TYPE">NIFGEN_ATTRIBUTE_START_TRIGGER_TYPE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_SOURCE">NIFGEN_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE">NIFGEN_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL">NIFGEN_ATTRIBUTE_P2P_ENDPOINT_FULLNESS_START_TRIGGER_LEVEL</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_SCRIPT_TRIGGER_TYPE">NIFGEN_ATTRIBUTE_SCRIPT_TRIGGER_TYPE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_EXPORTED_SCRIPT_TRIGGER_OUTPUT_TERMINAL">NIFGEN_ATTRIBUTE_EXPORTED_SCRIPT_TRIGGER_OUTPUT_TERMINAL</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE">NIFGEN_ATTRIBUTE_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_EDGE_SCRIPT_TRIGGER_EDGE">NIFGEN_ATTRIBUTE_DIGITAL_EDGE_SCRIPT_TRIGGER_EDGE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE">NIFGEN_ATTRIBUTE_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE</a></li>
                                                <li><a href="NI-FGEN-Triggering-Attributes#NIFGEN_ATTRIBUTE_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL">NIFGEN_ATTRIBUTE_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Instrument-Specific-Attributes">Instrument Specific Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_BUS_TYPE">NIFGEN_ATTRIBUTE_BUS_TYPE</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_MEMORY_SIZE">NIFGEN_ATTRIBUTE_MEMORY_SIZE</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_SERIAL_NUMBER">NIFGEN_ATTRIBUTE_SERIAL_NUMBER</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_MARKER_EVENTS_COUNT">NIFGEN_ATTRIBUTE_MARKER_EVENTS_COUNT</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_DATA_MARKER_EVENTS_COUNT">NIFGEN_ATTRIBUTE_DATA_MARKER_EVENTS_COUNT</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NNIFGEN_ATTRIBUTE_SCRIPT_TRIGGERS_COUNT">NNIFGEN_ATTRIBUTE_SCRIPT_TRIGGERS_COUNT</a></li>
                                                <li><a href="NI-FGEN-Instrument-Specific-Attributes#NIFGEN_ATTRIBUTE_FPGA_BITFILE_PATH">NIFGEN_ATTRIBUTE_FPGA_BITFILE_PATH</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-Inherent-IVI-Attributes">Inherent IVI Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_DRIVER_SETUP">NIFGEN_ATTRIBUTE_DRIVER_SETUP</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_LOGICAL_NAME">NIFGEN_ATTRIBUTE_LOGICAL_NAME</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR">NIFGEN_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_CHANNEL_COUNT">NIFGEN_ATTRIBUTE_CHANNEL_COUNT</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_GROUP_CAPABILITIES">NIFGEN_ATTRIBUTE_GROUP_CAPABILITIES</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS">NIFGEN_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_REVISION">NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_REVISION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_INSTRUMENT_MANUFACTURER">NIFGEN_ATTRIBUTE_INSTRUMENT_MANUFACTURER</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_INSTRUMENT_MODEL">NIFGEN_ATTRIBUTE_INSTRUMENT_MODEL</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION">NIFGEN_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_MODULE_REVISION">NIFGEN_ATTRIBUTE_MODULE_REVISION</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_CACHE">NIFGEN_ATTRIBUTE_CACHE</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_INTERCHANGE_CHECK">NIFGEN_ATTRIBUTE_INTERCHANGE_CHECK</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_QUERY_INSTRUMENT_STATUS">NIFGEN_ATTRIBUTE_QUERY_INSTRUMENT_STATUS</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_RANGE_CHECK">NIFGEN_ATTRIBUTE_RANGE_CHECK</a></li>
                                                <li><a href="NI-FGEN-Inherent-IVI-Attributes#NIFGEN_ATTRIBUTE_RECORD_COERCIONSNIFGEN_ATTRIBUTE_SIMULATE">NIFGEN_ATTRIBUTE_RECORD_COERCIONSNIFGEN_ATTRIBUTE_SIMULATE</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-FGEN-5401-5411-5431">5401 5411 5431</a></summary>
                                        <ul>
                                                <li><a href="NI-FGEN-5401-5411-5431#NIFGEN_ATTRIBUTE_FILTER_CORRECTION_FREQUENCY">NIFGEN_ATTRIBUTE_FILTER_CORRECTION_FREQUENCY</a></li>
                                                <li><a href="NI-FGEN-5401-5411-5431#NIFGEN_ATTRIBUTE_TRIGGER_SOURCE">NIFGEN_ATTRIBUTE_TRIGGER_SOURCE</a></li>
                                                <li><a href="NI-FGEN-5401-5411-5431#NIFGEN_ATTRIBUTE_SYNCHRONIZATION">NIFGEN_ATTRIBUTE_SYNCHRONIZATION</a></li>
                                                <li><a href="NI-FGEN-5401-5411-5431#NIFGEN_ATTRIBUTE_VIDEO_WAVEFORM_TYPE">NIFGEN_ATTRIBUTE_VIDEO_WAVEFORM_TYPE</a></li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-SCOPE details block------------------- -->
                <details>
                        <summary><a href="NI-SCOPE-C-Function-Reference">NI-SCOPE</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-SCOPE-Setup-Functions">Setup Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Setup-Functions#niScope_init">niScope_init</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Setup-Functions#niScope_InitWithOptions">niScope_InitWithOptions</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Setup-Functions#niScope_close">niScope_close</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Setup-Functions#niScope_LockSession">niScope_LockSession</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Setup-Functions#niScope_UnlockSession">niScope_UnlockSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Configure-Functions">Configure Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_AutoSetup">niScope_AutoSetup</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureAcquisition">niScope_ConfigureAcquisition</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureHorizontalTiming">niScope_ConfigureHorizontalTiming</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureChanCharacteristics">niScope_ConfigureChanCharacteristics</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureVertical">niScope_ConfigureVertical</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ActualMeasWfmSize">niScope_ActualMeasWfmSize</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ActualNumWfms">niScope_ActualNumWfms</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ActualRecordLength">niScope_ActualRecordLength</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_SampleMode">niScope_SampleMode</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_SampleRate">niScope_SampleRate</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerDigital">niScope_ConfigureTriggerDigital</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerEdge">niScope_ConfigureTriggerEdge</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerGlitch">niScope_ConfigureTriggerGlitch</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerHysteresis">niScope_ConfigureTriggerHysteresis</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerImmediate">niScope_ConfigureTriggerImmediate</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerRunt">niScope_ConfigureTriggerRunt</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerSoftware">niScope_ConfigureTriggerSoftware</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerVideo">niScope_ConfigureTriggerVideo</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerWidth">niScope_ConfigureTriggerWidth</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerWindow">niScope_ConfigureTriggerWindow</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_SendSoftwareTriggerEdge">niScope_SendSoftwareTriggerEdge</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_AdjustSampleClockRelativeDelay">niScope_AdjustSampleClockRelativeDelay</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureClock">niScope_ConfigureClock</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ExportSignal">niScope_ExportSignal</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_GetEqualizationFilterCoefficients">niScope_GetEqualizationFilterCoefficients</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_GetFrequencyResponse">niScope_GetFrequencyResponse</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ConfigureEqualizationFilterCoefficients">niScope_ConfigureEqualizationFilterCoefficients</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ImportAttributeConfigurationFile">niScope_ImportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ExportAttributeConfigurationFile">niScope_ExportAttributeConfigurationFile</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ImportAttributeConfigurationBuffer">niScope_ImportAttributeConfigurationBuffer</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Configure-Functions#niScope_ExportAttributeConfigurationBuffer">niScope_ExportAttributeConfigurationBuffer</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Attribute-Functions">Attribute Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViInt32">niScope_SetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViInt64">niScope_SetAttributeViInt64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViReal64">niScope_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViString">niScope_SetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViBoolean">niScope_SetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_SetAttributeViSession">niScope_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViInt32">niScope_GetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViInt64">niScope_GetAttributeViInt64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViReal64">niScope_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViString">niScope_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViBoolean">niScope_GetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_GetAttributeViSession">niScope_GetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViInt32">niScope_CheckAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViInt64">niScope_CheckAttributeViInt64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViReal64">niScope_CheckAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViString">niScope_CheckAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViBoolean">niScope_CheckAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViSession">niScope_CheckAttributeViSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Acquisition-Functions">Acquisition Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_Abort">niScope_Abort</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_AcquisitionStatus">niScope_AcquisitionStatus</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_Commit">niScope_Commit</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_Fetch">niScope_Fetch</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_FetchComplex">niScope_FetchComplex</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_FetchComplexBinary16">niScope_FetchComplexBinary16</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_FetchBinary8">niScope_FetchBinary8</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_FetchBinary16">niScope_FetchBinary16</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_FetchBinary32">niScope_FetchBinary32</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_GetNormalizationCoefficients">niScope_GetNormalizationCoefficients</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_GetScalingCoefficients">niScope_GetScalingCoefficients</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_InitiateAcquisition">niScope_InitiateAcquisition</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Functions#niScope_Read">niScope_Read</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Measurement-Functions">Measurement Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_AddWaveformProcessing">niScope_AddWaveformProcessing</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_ClearWaveformMeasurementStats">niScope_ClearWaveformMeasurementStats</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_ClearWaveformProcessing">niScope_ClearWaveformProcessing</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_FetchArrayMeasurement">niScope_FetchArrayMeasurement</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_FetchMeasurement">niScope_FetchMeasurement</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_FetchMeasurementStats">niScope_FetchMeasurementStats</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Measurement-Functions#niScope_ReadMeasurement">niScope_ReadMeasurement</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Calibrate-Functions">Calibrate Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Calibrate-Functions#niScope_CalSelfCalibrate">niScope_CalSelfCalibrate</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Utility-Funcitons">Utility Funcitons</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_ResetDevice">niScope_ResetDevice</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_Disable">niScope_Disable</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_ProbeCompensationSignalStart">niScope_ProbeCompensationSignalStart</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_ProbeCompensationSignalStop">niScope_ProbeCompensationSignalStop</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_IsDeviceReady">niScope_IsDeviceReady</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_reset">niScope_reset</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_ResetWithDefaults">niScope_ResetWithDefaults</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_revision_query">niScope_revision_query</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_self_test">niScope_self_test</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_GetStreamEndpointHandle">niScope_GetStreamEndpointHandle</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_CableSenseSignalStart">niScope_CableSenseSignalStart</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Utility-Funcitons#niScope_CableSenseSignalStop">niScope_CableSenseSignalStop</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Error-Handling-Functions">Error Handling
                                                        Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Error-Handling-Functions#niScope_errorHandler">niScope_errorHandler</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Error-Handling-Functions#niScope_GetError">niScope_GetError</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Error-Handling-Functions#niScope_GetErrorMessage">niScope_GetErrorMessage</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Vertical-Attributes">Vertical Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_CHANNEL_ENABLED">NISCOPE_ATTRIBUTE_CHANNEL_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_VERTICAL_RANGE">NISCOPE_ATTRIBUTE_VERTICAL_RANGE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_VERTICAL_OFFSET">NISCOPE_ATTRIBUTE_VERTICAL_OFFSET</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_MAX_INPUT_FREQUENCY">NISCOPE_ATTRIBUTE_MAX_INPUT_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_VERTICAL_COUPLING">NISCOPE_ATTRIBUTE_VERTICAL_COUPLING</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_INPUT_IMPEDANCE">NISCOPE_ATTRIBUTE_INPUT_IMPEDANCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_PROBE_ATTENUATION">NISCOPE_ATTRIBUTE_PROBE_ATTENUATION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_CHANNEL_TERMINAL_CONFIGURATION">NISCOPE_ATTRIBUTE_CHANNEL_TERMINAL_CONFIGURATION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_DIGITAL_GAIN">NISCOPE_ATTRIBUTE_DIGITAL_GAIN</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_DIGITAL_OFFSET">NISCOPE_ATTRIBUTE_DIGITAL_OFFSET</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_BANDPASS_FILTER_ENABLED">NISCOPE_ATTRIBUTE_BANDPASS_FILTER_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_DITHER_ENABLED">NISCOPE_ATTRIBUTE_DITHER_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_FLEX_FIR_ANTIALIAS_FILTER_TYPE">NISCOPE_ATTRIBUTE_FLEX_FIR_ANTIALIAS_FILTER_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_HIGH_PASS_FILTER_FREQUENCY">NISCOPE_ATTRIBUTE_HIGH_PASS_FILTER_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Vertical-Attributes#NISCOPE_ATTRIBUTE_INTERLEAVING_OFFSET_CORRECTION_ENABLED">NISCOPE_ATTRIBUTE_INTERLEAVING_OFFSET_CORRECTION_ENABLED</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Horizontal-Attributes">Horizontal Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_MIN_SAMPLE_RATE">NISCOPE_ATTRIBUTE_MIN_SAMPLE_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_MIN_NUM_PTS">NISCOPE_ATTRIBUTE_HORZ_MIN_NUM_PTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_NUM_RECORDS">NISCOPE_ATTRIBUTE_HORZ_NUM_RECORDS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_RECORD_REF_POSITION">NISCOPE_ATTRIBUTE_HORZ_RECORD_REF_POSITION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_SAMPLE_RATE">NISCOPE_ATTRIBUTE_HORZ_SAMPLE_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_RECORD_LENGTH">NISCOPE_ATTRIBUTE_HORZ_RECORD_LENGTH</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_ENABLE_TIME_INTERLEAVED_SAMPLING">NISCOPE_ATTRIBUTE_ENABLE_TIME_INTERLEAVED_SAMPLING</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_ENFORCE_REALTIME">NISCOPE_ATTRIBUTE_HORZ_ENFORCE_REALTIME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_ALLOW_MORE_RECORDS_THAN_MEMORY">NISCOPE_ATTRIBUTE_ALLOW_MORE_RECORDS_THAN_MEMORY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_RIS_NUM_AVERAGES">NISCOPE_ATTRIBUTE_RIS_NUM_AVERAGES</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_RIS_METHOD">NISCOPE_ATTRIBUTE_RIS_METHOD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_POLL_INTERVAL">NISCOPE_ATTRIBUTE_POLL_INTERVAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_REF_TRIG_TDC_ENABLE">NISCOPE_ATTRIBUTE_REF_TRIG_TDC_ENABLE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_HORZ_TIME_PER_RECORD">NISCOPE_ATTRIBUTE_HORZ_TIME_PER_RECORD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTRIBUTE_ACQUISITION_START_TIME">NISCOPE_ATTRIBUTE_ACQUISITION_START_TIME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Trigger-Attributes">Trigger Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_TYPE">NISCOPE_ATTRIBUTE_TRIGGER_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_SOURCE">NISCOPE_ATTRIBUTE_TRIGGER_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_END_OF_RECORD_TO_ADVANCE_TRIGGER_HOLDOFF">NISCOPE_ATTRIBUTE_END_OF_RECORD_TO_ADVANCE_TRIGGER_HOLDOFF</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_REF_TRIGGER_TERMINAL_NAME">NISCOPE_ATTRIBUTE_REF_TRIGGER_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_LEVEL">NISCOPE_ATTRIBUTE_TRIGGER_LEVEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_MODIFIER">NISCOPE_ATTRIBUTE_TRIGGER_MODIFIER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_AUTO_TRIGGERED">NISCOPE_ATTRIBUTE_TRIGGER_AUTO_TRIGGERED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_HYSTERESIS">NISCOPE_ATTRIBUTE_TRIGGER_HYSTERESIS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_DELAY_TIME">NISCOPE_ATTRIBUTE_TRIGGER_DELAY_TIME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_HOLDOFF">NISCOPE_ATTRIBUTE_TRIGGER_HOLDOFF</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_SLOPE">NISCOPE_ATTRIBUTE_TRIGGER_SLOPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_COUPLING">NISCOPE_ATTRIBUTE_TRIGGER_COUPLING</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_IMPEDANCE">NISCOPE_ATTRIBUTE_TRIGGER_IMPEDANCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_START_TO_REF_TRIGGER_HOLDOFF">NISCOPE_ATTRIBUTE_START_TO_REF_TRIGGER_HOLDOFF</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_GLITCH_CONDITION">NISCOPE_ATTRIBUTE_GLITCH_CONDITION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_GLITCH_POLARITY">NISCOPE_ATTRIBUTE_GLITCH_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_GLITCH_WIDTH">NISCOPE_ATTRIBUTE_GLITCH_WIDTH</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD">NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD">NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_POLARITY">NISCOPE_ATTRIBUTE_RUNT_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_TIME_CONDITION">NISCOPE_ATTRIBUTE_RUNT_TIME_CONDITION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT">NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT">NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_WIDTH_CONDITION">NISCOPE_ATTRIBUTE_WIDTH_CONDITION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD">NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD">NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_WIDTH_POLARITY">NISCOPE_ATTRIBUTE_WIDTH_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_MODE">NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_MODE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_LOW_LEVEL">NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_LOW_LEVEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_HIGH_LEVEL">NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_HIGH_LEVEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TV_TRIGGER_SIGNAL_FORMAT">NISCOPE_ATTRIBUTE_TV_TRIGGER_SIGNAL_FORMAT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TV_TRIGGER_LINE_NUMBER">NISCOPE_ATTRIBUTE_TV_TRIGGER_LINE_NUMBER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TV_TRIGGER_POLARITY">NISCOPE_ATTRIBUTE_TV_TRIGGER_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_TV_TRIGGER_EVENT">NISCOPE_ATTRIBUTE_TV_TRIGGER_EVENT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_ENABLE_DC_RESTORE">NISCOPE_ATTRIBUTE_ENABLE_DC_RESTORE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_REF_TRIGGER_DETECTOR_LOCATION">NISCOPE_ATTRIBUTE_REF_TRIGGER_DETECTOR_LOCATION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Trigger-Attributes#NISCOPE_ATTRIBUTE_REF_TRIGGER_MINIMUM_QUIET_TIME">NISCOPE_ATTRIBUTE_REF_TRIGGER_MINIMUM_QUIET_TIME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Clocking-Attributes">Clocking Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_INPUT_CLOCK_SOURCE">NISCOPE_ATTRIBUTE_INPUT_CLOCK_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_REF_CLK_RATE">NISCOPE_ATTRIBUTE_REF_CLK_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_OUTPUT_CLOCK_SOURCE">NISCOPE_ATTRIBUTE_OUTPUT_CLOCK_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC">NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_RATE">NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_DIV">NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_DIV</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_MULT">NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_MULT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_CLOCK_SYNC_PULSE_SOURCE">NISCOPE_ATTRIBUTE_CLOCK_SYNC_PULSE_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_PLL_LOCK_STATUS">NISCOPE_ATTRIBUTE_PLL_LOCK_STATUS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Clocking-Attributes#NISCOPE_ATTRIBUTE_OSCILLATOR_PHASE_DAC_VALUE">NISCOPE_ATTRIBUTE_OSCILLATOR_PHASE_DAC_VALUE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Synchronization-Attributes">Synchronization
                                                        Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_5V_OUT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_5V_OUT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_MASTER_ENABLE">NISCOPE_ATTRIBUTE_MASTER_ENABLE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_ACQ_ARM_SOURCE">NISCOPE_ATTRIBUTE_ACQ_ARM_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_TERMINAL_NAME">NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_ARM_REF_TRIG_SRC">NISCOPE_ATTRIBUTE_ARM_REF_TRIG_SRC</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_ADV_TRIG_SRC">NISCOPE_ATTRIBUTE_ADV_TRIG_SRC</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_ADVANCE_TRIGGER_TERMINAL_NAME">NISCOPE_ATTRIBUTE_ADVANCE_TRIGGER_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_TERMINAL_NAME">NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME">NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_TERMINAL_NAME">NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_TERMINAL_NAME">NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_TERMINAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTRIBUTE_START_TRIGGER_TERMINAL_NAME">NISCOPE_ATTRIBUTE_START_TRIGGER_TERMINAL_NAME</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Acquisition-Attributes">Acquisition Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_BINARY_SAMPLE_WIDTH">NISCOPE_ATTRIBUTE_BINARY_SAMPLE_WIDTH</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_RESOLUTION">NISCOPE_ATTRIBUTE_RESOLUTION</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_ACQUISITION_TYPE">NISCOPE_ATTRIBUTE_ACQUISITION_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_SAMPLE_MODE">NISCOPE_ATTRIBUTE_SAMPLE_MODE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_FETCH_RELATIVE_TO">NISCOPE_ATTRIBUTE_FETCH_RELATIVE_TO</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_FETCH_OFFSET">NISCOPE_ATTRIBUTE_FETCH_OFFSET</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_FETCH_RECORD_NUMBER">NISCOPE_ATTRIBUTE_FETCH_RECORD_NUMBER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_FETCH_NUM_RECORDS">NISCOPE_ATTRIBUTE_FETCH_NUM_RECORDS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_FETCH_MEAS_NUM_SAMPLES">NISCOPE_ATTRIBUTE_FETCH_MEAS_NUM_SAMPLES</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_POINTS_DONE">NISCOPE_ATTRIBUTE_POINTS_DONE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_RECORDS_DONE">NISCOPE_ATTRIBUTE_RECORDS_DONE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_DATA_TRANSFER_BLOCK_SIZE">NISCOPE_ATTRIBUTE_DATA_TRANSFER_BLOCK_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_BACKLOG">NISCOPE_ATTRIBUTE_BACKLOG</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_ENABLED_CHANNELS">NISCOPE_ATTRIBUTE_ENABLED_CHANNELS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_RIS_IN_AUTO_SETUP_ENABLE">NISCOPE_ATTRIBUTE_RIS_IN_AUTO_SETUP_ENABLE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_BANDWIDTH">NISCOPE_ATTRIBUTE_DATA_TRANSFER_MAXIMUM_BANDWIDTH</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTRIBUTE_DATA_TRANSFER_PREFERRED_PACKET_SIZE">NISCOPE_ATTRIBUTE_DATA_TRANSFER_PREFERRED_PACKET_SIZE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Waveform-Measurements-Attributes">Waveform
                                                        Measurements Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_OTHER_CHANNEL">NISCOPE_ATTRIBUTE_MEAS_OTHER_CHANNEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_ARRAY_GAIN">NISCOPE_ATTRIBUTE_MEAS_ARRAY_GAIN</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_ARRAY_OFFSET">NISCOPE_ATTRIBUTE_MEAS_ARRAY_OFFSET</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_HYSTERESIS_PERCENT">NISCOPE_ATTRIBUTE_MEAS_HYSTERESIS_PERCENT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_LAST_ACQ_HISTOGRAM_SIZE">NISCOPE_ATTRIBUTE_MEAS_LAST_ACQ_HISTOGRAM_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_SIZE">NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_LOW_VOLTS">NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_LOW_VOLTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_HIGH_VOLTS">NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_HIGH_VOLTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_SIZE">NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_VOLTS">NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_VOLTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_VOLTS">NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_VOLTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_TIME">NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_TIME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_TIME">NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_TIME</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_POLYNOMIAL_INTERPOLATION_ORDER">NISCOPE_ATTRIBUTE_MEAS_POLYNOMIAL_INTERPOLATION_ORDER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_INTERPOLATION_SAMPLING_FACTOR">NISCOPE_ATTRIBUTE_MEAS_INTERPOLATION_SAMPLING_FACTOR</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_TYPE">NISCOPE_ATTRIBUTE_MEAS_FILTER_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_TAPS">NISCOPE_ATTRIBUTE_MEAS_FILTER_TAPS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FIR_FILTER_WINDOW">NISCOPE_ATTRIBUTE_MEAS_FIR_FILTER_WINDOW</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_WIDTH">NISCOPE_ATTRIBUTE_MEAS_FILTER_WIDTH</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_ORDER">NISCOPE_ATTRIBUTE_MEAS_FILTER_ORDER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_CUTOFF_FREQ">NISCOPE_ATTRIBUTE_MEAS_FILTER_CUTOFF_FREQ</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_CENTER_FREQ">NISCOPE_ATTRIBUTE_MEAS_FILTER_CENTER_FREQ</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_RIPPLE">NISCOPE_ATTRIBUTE_MEAS_FILTER_RIPPLE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_FILTER_TRANSIENT_WAVEFORM_PERCENT">NISCOPE_ATTRIBUTE_MEAS_FILTER_TRANSIENT_WAVEFORM_PERCENT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_CHAN_LOW_REF_LEVEL">NISCOPE_ATTRIBUTE_MEAS_CHAN_LOW_REF_LEVEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_CHAN_MID_REF_LEVEL">NISCOPE_ATTRIBUTE_MEAS_CHAN_MID_REF_LEVEL</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTRIBUTE_MEAS_CHAN_HIGH_REF_LEVEL">NISCOPE_ATTRIBUTE_MEAS_CHAN_HIGH_REF_LEVEL</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes">Onboard Signal
                                                        Processing
                                                        Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_ENABLED">NISCOPE_ATTRIBUTE_DDC_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_DATA_PROCESSING_MODE">NISCOPE_ATTRIBUTE_DDC_DATA_PROCESSING_MODE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_ENABLED">NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_CENTER_FREQUENCY">NISCOPE_ATTRIBUTE_DDC_CENTER_FREQUENCY</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_FETCH_INTERLEAVED_IQ_DATA">NISCOPE_ATTRIBUTE_FETCH_INTERLEAVED_IQ_DATA</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_Q_SOURCE">NISCOPE_ATTRIBUTE_DDC_Q_SOURCE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_PHASE_I">NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_PHASE_I</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_PHASE_Q">NISCOPE_ATTRIBUTE_DDC_FREQUENCY_TRANSLATION_PHASE_Q</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_EQUALIZATION_FILTER_ENABLED">NISCOPE_ATTRIBUTE_EQUALIZATION_FILTER_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_EQUALIZATION_NUM_COEFFICIENTS">NISCOPE_ATTRIBUTE_EQUALIZATION_NUM_COEFFICIENTS</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_FRACTIONAL_RESAMPLE_ENABLED">NISCOPE_ATTRIBUTE_FRACTIONAL_RESAMPLE_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTRIBUTE_OVERFLOW_ERROR_REPORTING">NISCOPE_ATTRIBUTE_OVERFLOW_ERROR_REPORTING</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes">Peer To Peer
                                                        Streaming Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_ENABLED">NISCOPE_ATTRIBUTE_P2P_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_CHANNELS_TO_STREAM">NISCOPE_ATTRIBUTE_P2P_CHANNELS_TO_STREAM</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_ENDPOINT_SIZE">NISCOPE_ATTRIBUTE_P2P_ENDPOINT_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_SAMPLES_AVAIL_IN_ENDPOINT">NISCOPE_ATTRIBUTE_P2P_SAMPLES_AVAIL_IN_ENDPOINT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_MOST_SAMPLES_AVAIL_IN_ENDPOINT">NISCOPE_ATTRIBUTE_P2P_MOST_SAMPLES_AVAIL_IN_ENDPOINT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED">NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_ENDPOINT_OVERFLOW">NISCOPE_ATTRIBUTE_P2P_ENDPOINT_OVERFLOW</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_FIFO_ENDPOINT_COUNT">NISCOPE_ATTRIBUTE_P2P_FIFO_ENDPOINT_COUNT</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_ONBOARD_MEMORY_ENABLED">NISCOPE_ATTRIBUTE_P2P_ONBOARD_MEMORY_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_STREAM_RELATIVE_TO">NISCOPE_ATTRIBUTE_P2P_STREAM_RELATIVE_TO</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED_PER_RECORD">NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED_PER_RECORD</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_MANUAL_CONFIGURATION_ENABLED">NISCOPE_ATTRIBUTE_P2P_MANUAL_CONFIGURATION_ENABLED</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR">NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE">NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR">NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR_TYPE">NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_SIZE">NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_SIZE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_NOTIFY_PUSH_MESSAGE_ON">NISCOPE_ATTRIBUTE_P2P_NOTIFY_PUSH_MESSAGE_ON</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR">NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR_TYPE">NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR_TYPE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_VALUE">NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_VALUE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Device-Attributes">Device Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_DEVICE_TEMPERATURE">NISCOPE_ATTRIBUTE_DEVICE_TEMPERATURE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_SERIAL_NUMBER">NISCOPE_ATTRIBUTE_SERIAL_NUMBER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_SIGNAL_COND_GAIN">NISCOPE_ATTRIBUTE_SIGNAL_COND_GAIN</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_SIGNAL_COND_OFFSET">NISCOPE_ATTRIBUTE_SIGNAL_COND_OFFSET</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_CABLE_SENSE_MODE">NISCOPE_ATTRIBUTE_CABLE_SENSE_MODE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Device-Attributes#NISCOPE_ATTRIBUTE_CABLE_SENSE_VOLTAGE">NISCOPE_ATTRIBUTE_CABLE_SENSE_VOLTAGE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-Instrument-Capabilities-Attributes">Instrument
                                                        Capabilities
                                                        Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTRIBUTE_MAX_RIS_RATE">NISCOPE_ATTRIBUTE_MAX_RIS_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTRIBUTE_MAX_REAL_TIME_SAMPLING_RATE">NISCOPE_ATTRIBUTE_MAX_REAL_TIME_SAMPLING_RATE</a>
                                                </li>
                                                <li><a href="NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTRIBUTE_ONBOARD_MEMORY_SIZE">NISCOPE_ATTRIBUTE_ONBOARD_MEMORY_SIZE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SCOPE-IF-Digitizer-Attributes">IF Digitizer Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SCOPE-If-Digitizer-Attributes#NISCOPE_ATTRIBUTE_DEVICE_NUMBER">NISCOPE_ATTRIBUTE_DEVICE_NUMBER</a>
                                                </li>
                                                <li><a href="NI-SCOPE-If-Digitizer-Attributes#NISCOPE_ATTRIBUTE_FETCH_INTERLEAVED_DATA">NISCOPE_ATTRIBUTE_FETCH_INTERLEAVED_DATA</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-SWITCH details block------------------- -->
                <details>
                        <summary><a href="NI-SWITCH-C-Function-Reference">NI-SWITCH</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-SWITCH-Setup-Functions">Setup Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Setup-Functions#niSwitch_close">niSwitch_close</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Setup-Functions#niSwitch_InitWithOptions">niSwitch_InitWithOptions</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Setup-Functions#niSwitch_init">niSwitch_init</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Setup-Functions#niSwitch_InitWithTopology">niSwitch_InitWithTopology</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Attribute-Functions">Attribute Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViBoolean">niSwitch_SetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViInt32">niSwitch_SetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViBoolean">niSwitch_GetAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViReal64">niSwitch_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViString">niSwitch_CheckAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViReal64">niSwitch_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViInt32">niSwitch_GetAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViReal64">niSwitch_CheckAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViSession">niSwitch_CheckAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViBoolean">niSwitch_CheckAttributeViBoolean</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViInt32">niSwitch_CheckAttributeViInt32</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViString">niSwitch_SetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViSession">niSwitch_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViString">niSwitch_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViSession">niSwitch_GetAttributeViSession</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Route-Functions">Route Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_IsDebounced">niSwitch_IsDebounced</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_Connect">niSwitch_Connect</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_ConnectMultiple">niSwitch_ConnectMultiple</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_GetPath">niSwitch_GetPath</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_DisconnectAll">niSwitch_DisconnectAll</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_SetPath">niSwitch_SetPath</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_CanConnect">niSwitch_CanConnect</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_WaitForDebounce">niSwitch_WaitForDebounce</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_DisconnectMultiple">niSwitch_DisconnectMultiple</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Route-Functions#niSwitch_Disconnect">niSwitch_Disconnect</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Scan-Functions">Scan Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_SendSoftwareTrigger">niSwitch_SendSoftwareTrigger</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_WaitForScanComplete">niSwitch_WaitForScanComplete</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_Scan">niSwitch_Scan</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_AbortScan">niSwitch_AbortScan</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_ConfigureScanTrigger">niSwitch_ConfigureScanTrigger</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_RouteTriggerInput">niSwitch_RouteTriggerInput</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_IsScanning">niSwitch_IsScanning</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_InitiateScan">niSwitch_InitiateScan</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_SetContinuousScan">niSwitch_SetContinuousScan</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_RouteScanAdvancedOutput">niSwitch_RouteScanAdvancedOutput</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scan-Functions#niSwitch_ConfigureScanList">niSwitch_ConfigureScanList</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Relay-Functions">Relay Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Relay-Functions#niSwitch_GetRelayName">niSwitch_GetRelayName</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Relay-Functions#niSwitch_RelayControl">niSwitch_RelayControl</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Relay-Functions#niSwitch_GetRelayCount">niSwitch_GetRelayCount</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Relay-Functions#niSwitch_GetRelayPosition">niSwitch_GetRelayPosition</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Utility-Functions">Utility Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_reset">niSwitch_reset</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_LockSession">niSwitch_LockSession</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_self_test">niSwitch_self_test</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_Commit">niSwitch_Commit</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_error_message">niSwitch_error_message</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_ClearError">niSwitch_ClearError</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_GetNextCoercionRecord">niSwitch_GetNextCoercionRecord</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_GetNextInterchangeWarning">niSwitch_GetNextInterchangeWarning</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_GetError">niSwitch_GetError</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_ClearInterchangeWarnings">niSwitch_ClearInterchangeWarnings</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_error_query">niSwitch_error_query</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_GetChannelName">niSwitch_GetChannelName</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_Disable">niSwitch_Disable</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_revision_query">niSwitch_revision_query</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_ResetWithDefaults">niSwitch_ResetWithDefaults</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_UnlockSession">niSwitch_UnlockSession</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_InvalidateAllAttributes">niSwitch_InvalidateAllAttributes</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Utility-Functions#niSwitch_ResetInterchangeCheck">niSwitch_ResetInterchangeCheck</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Value-Constants">Value Constants</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE8">NISWITCH_VAL_REARCONNECTOR_MODULE8</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE12">NISWITCH_VAL_FRONTCONNECTOR_MODULE12</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE2">NISWITCH_VAL_REARCONNECTOR_MODULE2</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL0">NISWITCH_VAL_TTL0</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE9">NISWITCH_VAL_REARCONNECTOR_MODULE9</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE3">NISWITCH_VAL_FRONTCONNECTOR_MODULE3</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE10">NISWITCH_VAL_REARCONNECTOR_MODULE10</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE7">NISWITCH_VAL_REARCONNECTOR_MODULE7</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE12">NISWITCH_VAL_REARCONNECTOR_MODULE12</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_BREAK_BEFORE_MAKE">NISWITCH_VAL_BREAK_BEFORE_MAKE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#VI_TRUE">VI_TRUE</a></li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_MASTER">NISWITCH_VAL_MASTER</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_NONE">NISWITCH_VAL_NONE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE4">NISWITCH_VAL_REARCONNECTOR_MODULE4</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL1">NISWITCH_VAL_TTL1</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE5">NISWITCH_VAL_FRONTCONNECTOR_MODULE5</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#VI_FALSE">VI_FALSE</a></li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_RISING_EDGE">NISWITCH_VAL_RISING_EDGE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE5">NISWITCH_VAL_REARCONNECTOR_MODULE5</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL7">NISWITCH_VAL_TTL7</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL2">NISWITCH_VAL_TTL2</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE1">NISWITCH_VAL_FRONTCONNECTOR_MODULE1</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE6">NISWITCH_VAL_REARCONNECTOR_MODULE6</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR">NISWITCH_VAL_REARCONNECTOR</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_BREAK_AFTER_MAKE">NISWITCH_VAL_BREAK_AFTER_MAKE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL4">NISWITCH_VAL_TTL4</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_SINGLE">NISWITCH_VAL_SINGLE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE7">NISWITCH_VAL_FRONTCONNECTOR_MODULE7</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE10">NISWITCH_VAL_FRONTCONNECTOR_MODULE10</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_SW_TRIG_FUNC">NISWITCH_VAL_SW_TRIG_FUNC</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_PXI_STAR">NISWITCH_VAL_PXI_STAR</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_EXTERNAL">NISWITCH_VAL_EXTERNAL</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE11">NISWITCH_VAL_REARCONNECTOR_MODULE11</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE9">NISWITCH_VAL_FRONTCONNECTOR_MODULE9</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE4">NISWITCH_VAL_FRONTCONNECTOR_MODULE4</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE8">NISWITCH_VAL_FRONTCONNECTOR_MODULE8</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE2">NISWITCH_VAL_FRONTCONNECTOR_MODULE2</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_SLAVE">NISWITCH_VAL_SLAVE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL3">NISWITCH_VAL_TTL3</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FALLING_EDGE">NISWITCH_VAL_FALLING_EDGE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE11">NISWITCH_VAL_FRONTCONNECTOR_MODULE11</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL6">NISWITCH_VAL_TTL6</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE3">NISWITCH_VAL_REARCONNECTOR_MODULE3</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL5">NISWITCH_VAL_TTL5</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE6">NISWITCH_VAL_FRONTCONNECTOR_MODULE6</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE1">NISWITCH_VAL_REARCONNECTOR_MODULE1</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR">NISWITCH_VAL_FRONTCONNECTOR</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Value-Constants#NISWITCH_VAL_IMMEDIATE">NISWITCH_VAL_IMMEDIATE</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Channel-Configuration-Attributes">Channel
                                                        Configuration Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTRIBUTE_ANALOG_BUS_SHARING_ENABLE">NISWITCH_ATTRIBUTE_ANALOG_BUS_SHARING_ENABLE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTRIBUTE_IS_SOURCE_CHANNEL">NISWITCH_ATTRIBUTE_IS_SOURCE_CHANNEL</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTRIBUTE_IS_CONFIGURATION_CHANNEL">NISWITCH_ATTRIBUTE_IS_CONFIGURATION_CHANNEL</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-IVI-Attributes">IVI Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_QUERY_INSTRUMENT_STATUS">NISWITCH_ATTRIBUTE_QUERY_INSTRUMENT_STATUS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_INTERCHANGE_CHECK">NISWITCH_ATTRIBUTE_INTERCHANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_LOGICAL_NAME">NISWITCH_ATTRIBUTE_LOGICAL_NAME</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_GROUP_CAPABILITIES">NISWITCH_ATTRIBUTE_GROUP_CAPABILITIES</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SIMULATE">NISWITCH_ATTRIBUTE_SIMULATE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_RECORD_COERCIONS">NISWITCH_ATTRIBUTE_RECORD_COERCIONS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_DRIVER_SETUP">NISWITCH_ATTRIBUTE_DRIVER_SETUP</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_INSTRUMENT_MODEL">NISWITCH_ATTRIBUTE_INSTRUMENT_MODEL</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_RANGE_CHECK">NISWITCH_ATTRIBUTE_RANGE_CHECK</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION">NISWITCH_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_CACHE">NISWITCH_ATTRIBUTE_CACHE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_CHANNEL_COUNT">NISWITCH_ATTRIBUTE_CHANNEL_COUNT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS">NISWITCH_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_REVISION">NISWITCH_ATTRIBUTE_SPECIFIC_DRIVER_REVISION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR">NISWITCH_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR</a>
                                                </li>
                                                <li><a href="NI-SWITCH-IVI-Attributes#NISWITCH_ATTRIBUTE_INSTRUMENT_MANUFACTURER">NISWITCH_ATTRIBUTE_INSTRUMENT_MANUFACTURER</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Matrix-Configuration-Attributes">Matrix
                                                        Configuration Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Matrix-Configuration-Attributes#NISWITCH_ATTRIBUTE_NUM_OF_ROWS">NISWITCH_ATTRIBUTE_NUM_OF_ROWS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Matrix-Configuration-Attributes#NISWITCH_ATTRIBUTE_NUM_OF_COLUMNS">NISWITCH_ATTRIBUTE_NUM_OF_COLUMNS</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Module-Characteristics-Attributes">Module
                                                        Characteristics Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_SWITCHING_DC_CURRENT">NISWITCH_ATTRIBUTE_MAX_SWITCHING_DC_CURRENT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_CHARACTERISTIC_IMPEDANCE">NISWITCH_ATTRIBUTE_CHARACTERISTIC_IMPEDANCE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_CARRY_AC_POWER">NISWITCH_ATTRIBUTE_MAX_CARRY_AC_POWER</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_IS_DEBOUNCED">NISWITCH_ATTRIBUTE_IS_DEBOUNCED</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_CARRY_DC_CURRENT">NISWITCH_ATTRIBUTE_MAX_CARRY_DC_CURRENT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_BANDWIDTH">NISWITCH_ATTRIBUTE_BANDWIDTH</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_POWER_DOWN_LATCHING_RELAYS_AFTER_DEBOUNCE">NISWITCH_ATTRIBUTE_POWER_DOWN_LATCHING_RELAYS_AFTER_DEBOUNCE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_TEMPERATURE">NISWITCH_ATTRIBUTE_TEMPERATURE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_AC_VOLTAGE">NISWITCH_ATTRIBUTE_MAX_AC_VOLTAGE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_CARRY_AC_CURRENT">NISWITCH_ATTRIBUTE_MAX_CARRY_AC_CURRENT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_SETTLING_TIME">NISWITCH_ATTRIBUTE_SETTLING_TIME</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_DC_VOLTAGE">NISWITCH_ATTRIBUTE_MAX_DC_VOLTAGE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_SERIAL_NUMBER">NISWITCH_ATTRIBUTE_SERIAL_NUMBER</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_WIRE_MODE">NISWITCH_ATTRIBUTE_WIRE_MODE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_SWITCHING_AC_CURRENT">NISWITCH_ATTRIBUTE_MAX_SWITCHING_AC_CURRENT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_SWITCHING_AC_POWER">NISWITCH_ATTRIBUTE_MAX_SWITCHING_AC_POWER</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_CARRY_DC_POWER">NISWITCH_ATTRIBUTE_MAX_CARRY_DC_POWER</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_NUMBER_OF_RELAYS">NISWITCH_ATTRIBUTE_NUMBER_OF_RELAYS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTRIBUTE_MAX_SWITCHING_DC_POWER">NISWITCH_ATTRIBUTE_MAX_SWITCHING_DC_POWER</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-SWITCH-Scanning-Configuration-Attributes">Scanning
                                                        Configuration Attributes</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_CONTINUOUS_SCAN">NISWITCH_ATTRIBUTE_CONTINUOUS_SCAN</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_MASTER_SLAVE_SCAN_ADVANCED_BUS">NISWITCH_ATTRIBUTE_MASTER_SLAVE_SCAN_ADVANCED_BUS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_SCAN_DELAY">NISWITCH_ATTRIBUTE_SCAN_DELAY</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_IS_WAITING_FOR_TRIG">NISWITCH_ATTRIBUTE_IS_WAITING_FOR_TRIG</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_IS_SCANNING">NISWITCH_ATTRIBUTE_IS_SCANNING</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_TRIGGER_MODE">NISWITCH_ATTRIBUTE_TRIGGER_MODE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_PARSED_SCAN_LIST">NISWITCH_ATTRIBUTE_PARSED_SCAN_LIST</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_TRIGGER_INPUT">NISWITCH_ATTRIBUTE_TRIGGER_INPUT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_SCAN_ADVANCED_POLARITY">NISWITCH_ATTRIBUTE_SCAN_ADVANCED_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_SCAN_ADVANCED_OUTPUT">NISWITCH_ATTRIBUTE_SCAN_ADVANCED_OUTPUT</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_CABLED_MODULE_SCAN_ADVANCED_BUS">NISWITCH_ATTRIBUTE_CABLED_MODULE_SCAN_ADVANCED_BUS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_HANDSHAKING_INITIATION">NISWITCH_ATTRIBUTE_HANDSHAKING_INITIATION</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_MASTER_SLAVE_TRIGGER_BUS">NISWITCH_ATTRIBUTE_MASTER_SLAVE_TRIGGER_BUS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_CABLED_MODULE_TRIGGER_BUS">NISWITCH_ATTRIBUTE_CABLED_MODULE_TRIGGER_BUS</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_SCAN_LIST">NISWITCH_ATTRIBUTE_SCAN_LIST</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_DIGITAL_FILTER_ENABLE">NISWITCH_ATTRIBUTE_DIGITAL_FILTER_ENABLE</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_TRIGGER_INPUT_POLARITY">NISWITCH_ATTRIBUTE_TRIGGER_INPUT_POLARITY</a>
                                                </li>
                                                <li><a href="NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTRIBUTE_SCAN_MODE">NISWITCH_ATTRIBUTE_SCAN_MODE</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-TCLK details block------------------- -->
                <details>
                        <summary><a href="NI-TCLK-C-Function-Reference">NI-TCLK</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="NI-TClk-High-Level-Functions">High-Level Functions</a>
                                        </summary>
                                        <ul>
                                                <li><a href="NI-TClk-High-Level-Functions#niTClk_ConfigureForHomogeneousTriggers">niTClk_ConfigureForHomogeneousTriggers</a>
                                                </li>
                                                <li><a href="NI-TClk-High-Level-Functions#niTClk_Synchronize">niTClk_Synchronize</a>
                                                </li>
                                                <li><a href="NI-TClk-High-Level-Functions#niTClk_Initiate">niTClk_Initiate</a>
                                                </li>
                                                <li><a href="NI-TClk-High-Level-Functions#niTClk_WaitUntilDone">niTClk_WaitUntilDone</a>
                                                </li>
                                                <li><a href="NI-TClk-High-Level-Functions#niTClk_GetExtendedErrorInfo">niTClk_GetExtendedErrorInfo</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-TCLK-Advanced-Functions">Advanced Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-TCLK-Advanced-Functions#niTClk_IsDone">niTClk_IsDone</a>
                                                </li>
                                                <li><a href="NI-TCLK-Advanced-Functions#niTClk_SetupForSyncPulseSenderSynchronize">niTClk_SetupForSyncPulseSenderSynchronize</a>
                                                </li>
                                                <li><a href="NI-TCLK-Advanced-Functions#niTClk_SynchronizeToSyncPulseSender">niTClk_SynchronizeToSyncPulseSender</a>
                                                </li>
                                                <li><a href="NI-TCLK-Advanced-Functions#niTClk_FinishSyncPulseSenderSynchronize">niTClk_FinishSyncPulseSenderSynchronize</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-TCLK-Attribute-Functions">Attribute Functions</a></summary>
                                        <ul>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_GetAttributeViReal64">niTClk_GetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_GetAttributeViSession">niTClk_GetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_GetAttributeViString">niTClk_GetAttributeViString</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_SetAttributeViReal64">niTClk_SetAttributeViReal64</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_SetAttributeViSession">niTClk_SetAttributeViSession</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attribute-Functions#niTClk_SetAttributeViString">niTClk_SetAttributeViString</a>
                                                </li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="NI-TCLK-Attributes">TClk Attributes</a></summary>
                                        <ul>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_EXPORTED_SYNC_PULSE_OUTPUT_TERMINAL">NITCLK_ATTRIBUTE_EXPORTED_SYNC_PULSE_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_EXPORTED_TCLK_OUTPUT_TERMINAL">NITCLK_ATTRIBUTE_EXPORTED_TCLK_OUTPUT_TERMINAL</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_PAUSE_TRIGGER_MASTER_SESSION">NITCLK_ATTRIBUTE_PAUSE_TRIGGER_MASTER_SESSION</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_REF_TRIGGER_MASTER_SESSION">NITCLK_ATTRIBUTE_REF_TRIGGER_MASTER_SESSION</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SAMPLE_CLOCK_DELAY">NITCLK_ATTRIBUTE_SAMPLE_CLOCK_DELAY</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SCRIPT_TRIGGER_MASTER_SESSION">NITCLK_ATTRIBUTE_SCRIPT_TRIGGER_MASTER_SESSION</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_START_TRIGGER_MASTER_SESSION">NITCLK_ATTRIBUTE_START_TRIGGER_MASTER_SESSION</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SEQUENCER_FLAG_MASTER_SESSION">NITCLK_ATTRIBUTE_SEQUENCER_FLAG_MASTER_SESSION</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SYNC_PULSE_CLOCK_SOURCE">NITCLK_ATTRIBUTE_SYNC_PULSE_CLOCK_SOURCE</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SYNC_PULSE_SENDER_SYNC_PULSE_SOURCE">NITCLK_ATTRIBUTE_SYNC_PULSE_SENDER_SYNC_PULSE_SOURCE</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_SYNC_PULSE_SOURCE">NITCLK_ATTRIBUTE_SYNC_PULSE_SOURCE</a>
                                                </li>
                                                <li><a href="NI-TCLK-Attributes#NITCLK_ATTRIBUTE_TCLK_ACTUAL_PERIOD">NITCLK_ATTRIBUTE_TCLK_ACTUAL_PERIOD</a>
                                                </li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
        </blockquote>
</details>
