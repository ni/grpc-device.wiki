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
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-gRPC-API-Differences-From-C-API">gRPC API Differences From C API</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Array-Size-Parameters">Array Size Parameters</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes">Getting and Setting Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Using-Callback-Functions">Using Callback Functions</a></li>
                                </ul>
                        </details>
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
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#events">Events</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#advanced">Advanced</a></li>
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
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Triggering#advanced_trigger">Advanced Trigger</a></li>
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
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Analog-Input">Analog Input</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Analog-Output">Analog Output</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Digital-Input">Digital Input</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Digital-Output">Digital Output</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Counter-Input">Counter Input</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Counter-Output">Counter Output</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes#general_properties">General Properties</li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes">Device Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#DAQmx_Dev_IsSimulated">DAQmx_Dev_IsSimulated</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#identification">Identification</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#chassis">Chassis</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#triggering">Triggering</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#i/o_type">I/O Type</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#teds">TEDS</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#bus">Bus</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#location">Location</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#DAQmx_Dev_Terminals">DAQmx_Dev_Terminals</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Device-Attributes#time">Time</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Signal-Attributes">Export Signal Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Signal-Attributes#clocks">Clocks</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Signal-Attributes#triggers">Triggers</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Export-Signal-Attributes#events">Events</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Channel-Attributes">Persisted Channel Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Channel-Attributes#DAQmx_PersistedChan_Author">DAQmx_PersistedChan_Author</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Channel-Attributes#DAQmx_PersistedChan_AllowInteractiveEditing">DAQmx_PersistedChan_AllowInteractiveEditing</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Channel-Attributes#DAQmx_PersistedChan_AllowInteractiveDeletion">DAQmx_PersistedChan_AllowInteractiveDeletion</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Scale-Attributes">Persisted Scale Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Scale-Attributes#DAQmx_PersistedScale_Author">DAQmx_PersistedScale_Author</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Scale-Attributes#DAQmx_PersistedScale_AllowInteractiveEditing">DAQmx_PersistedScale_AllowInteractiveEditing</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Scale-Attributes#DAQmx_PersistedScale_AllowInteractiveDeletion">DAQmx_PersistedScale_AllowInteractiveDeletion</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Task-Attributes">Persisted Task Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Task-Attributes#DAQmx_PersistedTask_Author">DAQmx_PersistedTask_Author</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Task-Attributes#DAQmx_PersistedTask_AllowInteractiveEditing">DAQmx_PersistedTask_AllowInteractiveEditing</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Persisted-Task-Attributes#DAQmx_PersistedTask_AllowInteractiveDeletion">DAQmx_PersistedTask_AllowInteractiveDeletion</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes">Physical Channel Attributes</a></summary>
                                <blockquote>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#analog_input">Analog Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_SupportedMeasTypes">DAQmx_PhysicalChan_AI_SupportedMeasTypes</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#input_configuration">Input Configuration</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_TermCfgs">DAQmx_PhysicalChan_AI_TermCfgs</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_InputSrcs">DAQmx_PhysicalChan_AI_InputSrcs</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#signal_conditioning">Signal Conditioning</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#sensor_power">Sensor Power</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_SensorPower_Types">DAQmx_PhysicalChan_AI_SensorPower_Types</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_SensorPower_VoltageRangeVals">DAQmx_PhysicalChan_AI_SensorPower_VoltageRangeVals</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#power_control">Power Control</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_PowerControl_Voltage">DAQmx_PhysicalChan_AI_PowerControl_Voltage</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_PowerControl_Enable">DAQmx_PhysicalChan_AI_PowerControl_Enable</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_PowerControl_Type">DAQmx_PhysicalChan_AI_PowerControl_Type</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#status">Status</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_SensorPower_OpenChan">DAQmx_PhysicalChan_AI_SensorPower_OpenChan</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AI_SensorPower_Overcurrent">DAQmx_PhysicalChan_AI_SensorPower_Overcurrent</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#analog_output">Analog Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_SupportedOutputTypes">DAQmx_PhysicalChan_AO_SupportedOutputTypes</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_SupportedPowerUpOutputTypes">DAQmx_PhysicalChan_AO_SupportedPowerUpOutputTypes</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#output_configuration">Output Configuration</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_TermCfgs">DAQmx_PhysicalChan_AO_TermCfgs</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#advanced">Advanced</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#manual_control">Manual Control</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_ManualControlEnable">DAQmx_PhysicalChan_AO_ManualControlEnable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_ManualControl_ShortDetected">DAQmx_PhysicalChan_AO_ManualControl_ShortDetected</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_ManualControlAmplitude">DAQmx_PhysicalChan_AO_ManualControlAmplitude</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_AO_ManualControlFreq">DAQmx_PhysicalChan_AO_ManualControlFreq</a></li>
                                                        </ul></details>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#power_amplifier">Power Amplifier</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_AO_PowerAmp_ChannelEnable">DAQmx_AO_PowerAmp_ChannelEnable</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_AO_PowerAmp_ScalingCoeff">DAQmx_AO_PowerAmp_ScalingCoeff</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_AO_PowerAmp_Overcurrent">DAQmx_AO_PowerAmp_Overcurrent</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#calibration">Calibration</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_AO_PowerAmp_Gain">DAQmx_AO_PowerAmp_Gain</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_AO_PowerAmp_Offset">DAQmx_AO_PowerAmp_Offset</a></li>
                                                                </ul></details></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#digital_input">Digital Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DI_PortWidth">DAQmx_PhysicalChan_DI_PortWidth</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#input_timing">Timing</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DI_SampClkSupported">DAQmx_PhysicalChan_DI_SampClkSupported</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DI_SampModes">DAQmx_PhysicalChan_DI_SampModes</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DI_ChangeDetectSupported">DAQmx_PhysicalChan_DI_ChangeDetectSupported</a></li>
                                                </ul></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#digital_output">Digital Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DO_PortWidth">DAQmx_PhysicalChan_DO_PortWidth</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#output_timing">Timing</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DO_SampClkSupported">DAQmx_PhysicalChan_DO_SampClkSupported</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_DO_SampModes">DAQmx_PhysicalChan_DO_SampModes</a></li>
                                                </ul></details></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#counter_input">Counter Input</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_CI_SupportedMeasTypes">DAQmx_PhysicalChan_CI_SupportedMeasTypes</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#counter_output">Counter Output</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_CO_SupportedOutputTypes">DAQmx_PhysicalChan_CO_SupportedOutputTypes</a></li>
                                        </ul></details>
                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#teds">TEDS</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_MfgID">DAQmx_PhysicalChan_TEDS_MfgID</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_ModelNum">DAQmx_PhysicalChan_TEDS_ModelNum</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_SerialNum">DAQmx_PhysicalChan_TEDS_SerialNum</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_VersionNum">DAQmx_PhysicalChan_TEDS_VersionNum</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_VersionLetter">DAQmx_PhysicalChan_TEDS_VersionLetter</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_BitStream">DAQmx_PhysicalChan_TEDS_BitStream</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Physical-Channel-Attributes#DAQmx_PhysicalChan_TEDS_TemplateIDs">DAQmx_PhysicalChan_TEDS_TemplateIDs</a></li>
                                        </ul></details>
                                </blockquote>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes">Read Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_RelativeTo">DAQmx_Read_RelativeTo</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_Offset">DAQmx_Read_Offset</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_ChannelsToRead">DAQmx_Read_ChannelsToRead</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_ReadAllAvailSamp">DAQmx_Read_ReadAllAvailSamp</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_AutoStart">DAQmx_Read_AutoStart</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OverWrite">DAQmx_Read_OverWrite</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#logging">Logging</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_FilePath">DAQmx_Logging_FilePath</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_Mode">DAQmx_Logging_Mode</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#tdms">TDMS</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_TDMS_GroupName">DAQmx_Logging_TDMS_GroupName</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_TDMS_Operation">DAQmx_Logging_TDMS_Operation</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_Pause">DAQmx_Logging_Pause</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_SampsPerFile">DAQmx_Logging_SampsPerFile</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_FileWriteSize">DAQmx_Logging_FileWriteSize</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Logging_FilePreallocationSize">DAQmx_Logging_FilePreallocationSize</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#status">Status</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_CurrReadPos">DAQmx_Read_CurrReadPos</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_AvailSampPerChan">DAQmx_Read_AvailSampPerChan</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_TotalSampPerChanAcquired">DAQmx_Read_TotalSampPerChanAcquired</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#common_mode_range_error">Common Mode Range Error</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_CommonModeRangeErrorChansExist">DAQmx_Read_CommonModeRangeErrorChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_CommonModeRangeErrorChans">DAQmx_Read_CommonModeRangeErrorChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#excitation_fault">Excitation Fault</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_ExcitFaultChansExist">DAQmx_Read_ExcitFaultChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_ExcitFaultChans">DAQmx_Read_ExcitFaultChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#overcurrent">Overcurrent</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OvercurrentChansExist">DAQmx_Read_OvercurrentChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OvercurrentChans">DAQmx_Read_OvercurrentChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#overtemperature">Overtemperature</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OvertemperatureChansExist">DAQmx_Read_OvertemperatureChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OvertemperatureChans">DAQmx_Read_OvertemperatureChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#open_channels">Open Channels</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenChansExist">DAQmx_Read_OpenChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenChans">DAQmx_Read_OpenChans</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenChansDetails">DAQmx_Read_OpenChansDetails</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#open_current_loop">Open Current Loop</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenCurrentLoopChansExist">DAQmx_Read_OpenCurrentLoopChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenCurrentLoopChans">DAQmx_Read_OpenCurrentLoopChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#open_thermocouple">Open Thermocouple</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenThrmcplChansExist">DAQmx_Read_OpenThrmcplChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OpenThrmcplChans">DAQmx_Read_OpenThrmcplChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#overload">Overload</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OverloadedChansExist">DAQmx_Read_OverloadedChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_OverloadedChans">DAQmx_Read_OverloadedChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#input_limits_fault">Input Limits Fault</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_InputLimitsFaultChansExist">DAQmx_Read_InputLimitsFaultChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_InputLimitsFaultChans">DAQmx_Read_InputLimitsFaultChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#phase-locked_loop">Phase-Locked Loop</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_PLL_UnlockedChansExist">DAQmx_Read_PLL_UnlockedChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_PLL_UnlockedChans">DAQmx_Read_PLL_UnlockedChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#power_supply_fault">Power Supply Fault</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_PowerSupplyFaultChansExist">DAQmx_Read_PowerSupplyFaultChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_PowerSupplyFaultChans">DAQmx_Read_PowerSupplyFaultChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#synchronization">Synchronization</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_Sync_UnlockedChansExist">DAQmx_Read_Sync_UnlockedChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_Sync_UnlockedChans">DAQmx_Read_Sync_UnlockedChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#accessory">Accessory</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_AccessoryInsertionOrRemovalDetected">DAQmx_Read_AccessoryInsertionOrRemovalDetected</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_DevsWithInsertedOrRemovedAccessories">DAQmx_Read_DevsWithInsertedOrRemovedAccessories</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#status_advanced">Advanced</a></summary>
                                                <blockquote>
                                                        <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#changedetection">Changedetection</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_ChangeDetect_HasOverflowed">DAQmx_Read_ChangeDetect_HasOverflowed</a></li>
                                                        </ul></details>
                                                </blockquote></details></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#advanced">Advanced</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_RawDataWidth">DAQmx_Read_RawDataWidth</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_NumChans">DAQmx_Read_NumChans</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#digital_input">Digital Input</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_DigitalLines_BytesPerChan">DAQmx_Read_DigitalLines_BytesPerChan</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_WaitMode">DAQmx_Read_WaitMode</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Read-Attributes#DAQmx_Read_SleepTime">DAQmx_Read_SleepTime</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes">Scale Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Descr">DAQmx_Scale_Descr</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_ScaledUnits">DAQmx_Scale_ScaledUnits</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_PreScaledUnits">DAQmx_Scale_PreScaledUnits</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Type">DAQmx_Scale_Type</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#linear">Linear</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Lin_Slope">DAQmx_Scale_Lin_Slope</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Lin_YIntercept">DAQmx_Scale_Lin_YIntercept</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#map">Map</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Map_ScaledMax">DAQmx_Scale_Map_ScaledMax</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Map_PreScaledMax">DAQmx_Scale_Map_PreScaledMax</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Map_ScaledMin">DAQmx_Scale_Map_ScaledMin</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Map_PreScaledMin">DAQmx_Scale_Map_PreScaledMin</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#polynomial">Polynomial</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Poly_ForwardCoeff">DAQmx_Scale_Poly_ForwardCoeff</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Poly_ReverseCoeff">DAQmx_Scale_Poly_ReverseCoeff</a></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#table">Table</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Table_ScaledVals">DAQmx_Scale_Table_ScaledVals</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Scale-Attributes#DAQmx_Scale_Table_PreScaledVals">DAQmx_Scale_Table_PreScaledVals</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes">System Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes#DAQmx_Sys_GlobalChans">DAQmx_Sys_GlobalChans</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes#DAQmx_Sys_Scales">DAQmx_Sys_Scales</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes#DAQmx_Sys_Tasks">DAQmx_Sys_Tasks</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes#DAQmx_Sys_DevNames">DAQmx_Sys_DevNames</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-System-Attributes#system">System</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes">Task Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_Name">DAQmx_Task_Name</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_Channels">DAQmx_Task_Channels</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_NumChans">DAQmx_Task_NumChans</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_Devices">DAQmx_Task_Devices</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_NumDevices">DAQmx_Task_NumDevices</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Attributes#DAQmx_Task_Complete">DAQmx_Task_Complete</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes">Timing Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#sample_quantity">Sample Quantity</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#DAQmx_SampTimingType">DAQmx_SampTimingType</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#sample_clock">Sample Clock</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#handshake">Handshake</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#change_detection">Change Detection</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#on_demand">On Demand</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#implicit">Implicit</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#more">More</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Timing-Attributes#advanced">Advanced</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Trigger-Attributes">Trigger Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Trigger-Attributes#start">Start</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Trigger-Attributes#reference">Reference</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Trigger-Attributes#more">More</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Trigger-Attributes#advanced">Advanced</a></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes">Watchdog Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_Timeout">DAQmx_Watchdog_Timeout</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#expiration_trigger">Expiration Trigger</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_WatchdogExpirTrig_Type">DAQmx_WatchdogExpirTrig_Type</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_WatchdogExpirTrig_TrigOnNetworkConnLoss">DAQmx_WatchdogExpirTrig_TrigOnNetworkConnLoss</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#digital_edge">Digital Edge</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_DigEdge_WatchdogExpirTrig_Src">DAQmx_DigEdge_WatchdogExpirTrig_Src</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_DigEdge_WatchdogExpirTrig_Edge">DAQmx_DigEdge_WatchdogExpirTrig_Edge</a></li>
                                                </ul></details></li>
                                        </ul></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#expiration_states">Expiration States</a></summary>
                                        <blockquote>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#digital_output">Digital Output</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_DO_ExpirState">DAQmx_Watchdog_DO_ExpirState</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#analog_output">Analog Output</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_AO_OutputType">DAQmx_Watchdog_AO_OutputType</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_AO_ExpirState">DAQmx_Watchdog_AO_ExpirState</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#counter_output">Counter Output</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_CO_ExpirState">DAQmx_Watchdog_CO_ExpirState</a></li>
                                                </ul></details>
                                        </blockquote></details></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#status">Status</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Watchdog-Attributes#DAQmx_Watchdog_HasExpired">DAQmx_Watchdog_HasExpired</a></li>
                                        </ul></details></li>
                                </ul>
                        </details>
                        <details>
                                <summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes">Write Attributes</a></summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_RelativeTo">DAQmx_Write_RelativeTo</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_Offset">DAQmx_Write_Offset</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_RegenMode">DAQmx_Write_RegenMode</a></li>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#status">Status</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_CurrWritePos">DAQmx_Write_CurrWritePos</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#overcurrent">Overcurrent</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OvercurrentChansExist">DAQmx_Write_OvercurrentChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OvercurrentChans">DAQmx_Write_OvercurrentChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#overtemperature">Overtemperature</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OvertemperatureChansExist">DAQmx_Write_OvertemperatureChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OvertemperatureChans">DAQmx_Write_OvertemperatureChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#external_overvoltage">External Overvoltage</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_ExternalOvervoltageChansExist">DAQmx_Write_ExternalOvervoltageChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_ExternalOvervoltageChans">DAQmx_Write_ExternalOvervoltageChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#overload">Overload</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OverloadedChansExist">DAQmx_Write_OverloadedChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OverloadedChans">DAQmx_Write_OverloadedChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#open_current_loop">Open Current Loop</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OpenCurrentLoopChansExist">DAQmx_Write_OpenCurrentLoopChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_OpenCurrentLoopChans">DAQmx_Write_OpenCurrentLoopChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#power_supply_fault">Power Supply Fault</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_PowerSupplyFaultChansExist">DAQmx_Write_PowerSupplyFaultChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_PowerSupplyFaultChans">DAQmx_Write_PowerSupplyFaultChans</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#synchronization">Synchronization</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_Sync_UnlockedChansExist">DAQmx_Write_Sync_UnlockedChansExist</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_Sync_UnlockedChans">DAQmx_Write_Sync_UnlockedChans</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_SpaceAvail">DAQmx_Write_SpaceAvail</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_TotalSampPerChanGenerated">DAQmx_Write_TotalSampPerChanGenerated</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#accessory">Accessory</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_AccessoryInsertionOrRemovalDetected">DAQmx_Write_AccessoryInsertionOrRemovalDetected</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#DAQmx_Write_DevsWithInsertedOrRemovedAccessories">DAQmx_Write_DevsWithInsertedOrRemovedAccessories</a></li>
                                                </ul></details></li>
                                        </ul></details></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-DAQMX-Write-Attributes#advanced">Advanced</a></li>
                                </ul>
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
                <!--  --------------NI-RFmx Bluetooth details block------------------- -->
                <details>
                        <summary><a href="NI-RFmx-Bluetooth-C-Function-Reference">NI-RFmx Bluetooth</a></summary>
                        <blockquote>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions">General Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_Initialize">RFmxBT_Initialize</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_SelectMeasurements">RFmxBT_SelectMeasurements</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_Initiate">RFmxBT_Initiate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_Close">RFmxBT_Close</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_GetError">RFmxBT_GetError</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Functions#RFmxBT_GetErrorString">RFmxBT_GetErrorString</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions">Configuration Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgRF">RFmxBT_CfgRF</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgFrequency">RFmxBT_CfgFrequency</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgReferenceLevel">RFmxBT_CfgReferenceLevel</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_AutoLevel">RFmxBT_AutoLevel</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_AutoDetectSignal">RFmxBT_AutoDetectSignal</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgExternalAttenuation">RFmxBT_CfgExternalAttenuation</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#frequency-range-configure">Frequency Range</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_FrequencyRangeCfgSpan">RFmxBT_FrequencyRangeCfgSpan</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_FrequencyRangeCfgAveraging">RFmxBT_FrequencyRangeCfgAveraging</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#trigger">Trigger</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_DisableTrigger">RFmxBT_DisableTrigger</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgDigitalEdgeTrigger">RFmxBT_CfgDigitalEdgeTrigger</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgIQPowerEdgeTrigger">RFmxBT_CfgIQPowerEdgeTrigger</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgSoftwareEdgeTrigger">RFmxBT_CfgSoftwareEdgeTrigger</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_SendSoftwareEdgeTrigger">RFmxBT_SendSoftwareEdgeTrigger</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgPacketType">RFmxBT_CfgPacketType</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgDataRate">RFmxBT_CfgDataRate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgPayloadBitPattern">RFmxBT_CfgPayloadBitPattern</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgPayloadLength">RFmxBT_CfgPayloadLength</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgChannelNumber">RFmxBT_CfgChannelNumber</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgLEDirectionFinding">RFmxBT_CfgLEDirectionFinding</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_CfgFrequencyChannelNumber">RFmxBT_CfgFrequencyChannelNumber</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#modacc-configure">Modacc</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ModAccCfgAveraging">RFmxBT_ModAccCfgAveraging</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ModAccCfgBurstSynchronizationType">RFmxBT_ModAccCfgBurstSynchronizationType</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#acp-configure">ACP</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ACPCfgAveraging">RFmxBT_ACPCfgAveraging</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ACPCfgBurstSynchronizationType">RFmxBT_ACPCfgBurstSynchronizationType</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ACPCfgOffsetChannelMode">RFmxBT_ACPCfgOffsetChannelMode</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_ACPCfgNumberOfOffsets">RFmxBT_ACPCfgNumberOfOffsets</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#twenty-db-bandwidth-configure">Twenty Db Bandwidth</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_20dBBandwidthCfgAveraging">RFmxBT_20dBBandwidthCfgAveraging</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#txp-configure">TXP</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_TXPCfgAveraging">RFmxBT_TXPCfgAveraging</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Configuration-Functions#RFmxBT_TXPCfgBurstSynchronizationType">RFmxBT_TXPCfgBurstSynchronizationType</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions">Set And Get Attribute Functions</a></summary>
                                        <blockquote>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#set-attributes">Set Attributes</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeString">RFmxBT_SetAttributeString</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI8">RFmxBT_SetAttributeI8</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU8">RFmxBT_SetAttributeU8</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI16">RFmxBT_SetAttributeI16</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU16">RFmxBT_SetAttributeU16</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI32">RFmxBT_SetAttributeI32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU32">RFmxBT_SetAttributeU32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI64">RFmxBT_SetAttributeI64</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeF64">RFmxBT_SetAttributeF64</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeF32">RFmxBT_SetAttributeF32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI8Array">RFmxBT_SetAttributeI8Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI32Array">RFmxBT_SetAttributeI32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeI64Array">RFmxBT_SetAttributeI64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU8Array">RFmxBT_SetAttributeU8Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU32Array">RFmxBT_SetAttributeU32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeU64Array">RFmxBT_SetAttributeU64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeF32Array">RFmxBT_SetAttributeF32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeF64Array">RFmxBT_SetAttributeF64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeNIComplexSingleArray">RFmxBT_SetAttributeNIComplexSingleArray</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_SetAttributeNIComplexDoubleArray">RFmxBT_SetAttributeNIComplexDoubleArray</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#get-attributes">Get Attributes</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeString">RFmxBT_GetAttributeString</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI8">RFmxBT_GetAttributeI8</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU8">RFmxBT_GetAttributeU8</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI16">RFmxBT_GetAttributeI16</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU16">RFmxBT_GetAttributeU16</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI32">RFmxBT_GetAttributeI32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU32">RFmxBT_GetAttributeU32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI64">RFmxBT_GetAttributeI64</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeF64">RFmxBT_GetAttributeF64</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeF32">RFmxBT_GetAttributeF32</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI8Array">RFmxBT_GetAttributeI8Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI32Array">RFmxBT_GetAttributeI32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeI64Array">RFmxBT_GetAttributeI64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU8Array">RFmxBT_GetAttributeU8Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU32Array">RFmxBT_GetAttributeU32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeU64Array">RFmxBT_GetAttributeU64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeF32Array">RFmxBT_GetAttributeF32Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeF64Array">RFmxBT_GetAttributeF64Array</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeNIComplexSingleArray">RFmxBT_GetAttributeNIComplexSingleArray</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Set-And-Get-Attribute-Functions#RFmxBT_GetAttributeNIComplexDoubleArray">RFmxBT_GetAttributeNIComplexDoubleArray</a></li>
                                                </ul></details>
                                        </blockquote>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions">Fetch Results Functions</a></summary>
                                        <blockquote>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#modacc-fetch-results">Modacc</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDf1">RFmxBT_ModAccFetchDf1</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDf1maxTrace">RFmxBT_ModAccFetchDf1maxTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyTrace">RFmxBT_ModAccFetchFrequencyTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDf2">RFmxBT_ModAccFetchDf2</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDf2maxTrace">RFmxBT_ModAccFetchDf2maxTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorBR">RFmxBT_ModAccFetchFrequencyErrorBR</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorTraceBR">RFmxBT_ModAccFetchFrequencyErrorTraceBR</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorEDR">RFmxBT_ModAccFetchFrequencyErrorEDR</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorWiPlusW0TraceEDR">RFmxBT_ModAccFetchFrequencyErrorWiPlusW0TraceEDR</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorLE">RFmxBT_ModAccFetchFrequencyErrorLE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchFrequencyErrorTraceLE">RFmxBT_ModAccFetchFrequencyErrorTraceLE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDEVM">RFmxBT_ModAccFetchDEVM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchRMSDEVMTrace">RFmxBT_ModAccFetchRMSDEVMTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDEVMPerSymbolTrace">RFmxBT_ModAccFetchDEVMPerSymbolTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDemodulatedBitTrace">RFmxBT_ModAccFetchDemodulatedBitTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchConstellationTrace">RFmxBT_ModAccFetchConstellationTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchConstellationTraceSplit">RFmxBT_ModAccFetchConstellationTraceSplit</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDEVMMagnitudeError">RFmxBT_ModAccFetchDEVMMagnitudeError</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDEVMPhaseError">RFmxBT_ModAccFetchDEVMPhaseError</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#acp-fetch-results">ACP</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchMeasurementStatus">RFmxBT_ACPFetchMeasurementStatus</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchReferenceChannelPower">RFmxBT_ACPFetchReferenceChannelPower</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchOffsetMeasurement">RFmxBT_ACPFetchOffsetMeasurement</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchOffsetMeasurementArray">RFmxBT_ACPFetchOffsetMeasurementArray</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchSpectrum">RFmxBT_ACPFetchSpectrum</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchAbsolutePowerTrace">RFmxBT_ACPFetchAbsolutePowerTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ACPFetchMaskTrace">RFmxBT_ACPFetchMaskTrace</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#twenty-db-bandwidth-fetch-results">Twenty Db Bandwidth</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_20dBBandwidthFetchMeasurement">RFmxBT_20dBBandwidthFetchMeasurement</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_20dBBandwidthFetchSpectrum">RFmxBT_20dBBandwidthFetchSpectrum</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#txp-fetch-results">TXP</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchPowers">RFmxBT_TXPFetchPowers</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchEDRPowers">RFmxBT_TXPFetchEDRPowers</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchPowerTrace">RFmxBT_TXPFetchPowerTrace</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchLECTEReferencePeriodPowers">RFmxBT_TXPFetchLECTEReferencePeriodPowers</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchLECTETransmitSlotPowers">RFmxBT_TXPFetchLECTETransmitSlotPowers</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_TXPFetchLECTETransmitSlotPowersArray">RFmxBT_TXPFetchLECTETransmitSlotPowersArray</a></li>
                                                </ul></details>
                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#frequency-range-fetch-results">Frequency Range</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_FrequencyRangeFetchMeasurement">RFmxBT_FrequencyRangeFetchMeasurement</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_FrequencyRangeFetchSpectrum">RFmxBT_FrequencyRangeFetchSpectrum</a></li>
                                                </ul></details>
                                        </blockquote>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions">Utility Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions#RFmxBT_Commit">RFmxBT_Commit</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions#RFmxBT_ResetToDefault">RFmxBT_ResetToDefault</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions#RFmxBT_WaitForAcquisitionComplete">RFmxBT_WaitForAcquisitionComplete</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions#RFmxBT_WaitForMeasurementComplete">RFmxBT_WaitForMeasurementComplete</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Utility-Functions#RFmxBT_CheckMeasurementStatus">RFmxBT_CheckMeasurementStatus</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Build-String-Functions">Build String Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Build-String-Functions#RFmxBT_BuildSignalString">RFmxBT_BuildSignalString</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Build-String-Functions#RFmxBT_BuildOffsetString">RFmxBT_BuildOffsetString</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Build-String-Functions#RFmxBT_BuildSlotString">RFmxBT_BuildSlotString</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions">Advanced Functions</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_AbortMeasurements">RFmxBT_AbortMeasurements</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_AnalyzeIQ1Waveform">RFmxBT_AnalyzeIQ1Waveform</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_AnalyzeIQ1WaveformSplit">RFmxBT_AnalyzeIQ1WaveformSplit</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_CreateSignalConfiguration">RFmxBT_CreateSignalConfiguration</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_CloneSignalConfiguration">RFmxBT_CloneSignalConfiguration</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_DeleteSignalConfiguration">RFmxBT_DeleteSignalConfiguration</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_GetAllNamedResultNames">RFmxBT_GetAllNamedResultNames</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_ClearNamedResult">RFmxBT_ClearNamedResult</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Functions#RFmxBT_ClearAllNamedResults">RFmxBT_ClearAllNamedResults</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes">General Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_SELECTED_PORTS">RFMXBT_ATTR_SELECTED_PORTS</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_CENTER_FREQUENCY">RFMXBT_ATTR_CENTER_FREQUENCY</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_REFERENCE_LEVEL">RFMXBT_ATTR_REFERENCE_LEVEL</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_EXTERNAL_ATTENUATION">RFMXBT_ATTR_EXTERNAL_ATTENUATION</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_REFERENCE_LEVEL_HEADROOM">RFMXBT_ATTR_REFERENCE_LEVEL_HEADROOM</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_CHANNEL_NUMBER">RFMXBT_ATTR_CHANNEL_NUMBER</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-General-Attributes#RFMXBT_ATTR_RESULT_FETCH_TIMEOUT">RFMXBT_ATTR_RESULT_FETCH_TIMEOUT</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes">Trigger Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_TRIGGER_TYPE">RFMXBT_ATTR_TRIGGER_TYPE</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#digital-edge">Digital Edge</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE">RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_EDGE">RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_EDGE</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#iq-power-edge">IQ Power Edge</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE">RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL">RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE">RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE">RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_TRIGGER_DELAY">RFMXBT_ATTR_TRIGGER_DELAY</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#minimum-quiet-time">Minimum Quiet Time</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE">RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Trigger-Attributes#RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION">RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes">Packet Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_PACKET_TYPE">RFMXBT_ATTR_PACKET_TYPE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_DATA_RATE">RFMXBT_ATTR_DATA_RATE</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#bd-address">BD Address</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_BD_ADDRESS_LAP">RFMXBT_ATTR_BD_ADDRESS_LAP</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_ACCESS_ADDRESS">RFMXBT_ATTR_ACCESS_ADDRESS</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_PAYLOAD_BIT_PATTERN">RFMXBT_ATTR_PAYLOAD_BIT_PATTERN</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_PAYLOAD_LENGTH_MODE">RFMXBT_ATTR_PAYLOAD_LENGTH_MODE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_PAYLOAD_LENGTH">RFMXBT_ATTR_PAYLOAD_LENGTH</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#direction-finding">Direction Finding</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_DIRECTION_FINDING_MODE">RFMXBT_ATTR_DIRECTION_FINDING_MODE</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_CTE_LENGTH">RFMXBT_ATTR_CTE_LENGTH</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_CTE_SLOT_DURATION">RFMXBT_ATTR_CTE_SLOT_DURATION</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Packet-Attributes#RFMXBT_ATTR_CTE_NUMBER_OF_TRANSMIT_SLOTS">RFMXBT_ATTR_CTE_NUMBER_OF_TRANSMIT_SLOTS</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Auto-Detect-Signal-Attributes">Auto Detect Signal Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Auto-Detect-Signal-Attributes#RFMXBT_ATTR_DETECTED_PACKET_TYPE">RFMXBT_ATTR_DETECTED_PACKET_TYPE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Auto-Detect-Signal-Attributes#RFMXBT_ATTR_DETECTED_DATA_RATE">RFMXBT_ATTR_DETECTED_DATA_RATE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Auto-Detect-Signal-Attributes#RFMXBT_ATTR_DETECTED_PAYLOAD_LENGTH">RFMXBT_ATTR_DETECTED_PAYLOAD_LENGTH</a></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes">Modacc Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_MEASUREMENT_ENABLED">RFMXBT_ATTR_MODACC_MEASUREMENT_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_BURST_SYNCHRONIZATION_TYPE">RFMXBT_ATTR_MODACC_BURST_SYNCHRONIZATION_TYPE</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#modacc-edr">Edr</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED">RFMXBT_ATTR_MODACC_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED</a></li>
                                                </ul></details></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#modacc-averaging">Averaging</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_AVERAGING_ENABLED">RFMXBT_ATTR_MODACC_AVERAGING_ENABLED</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_AVERAGING_COUNT">RFMXBT_ATTR_MODACC_AVERAGING_COUNT</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_ALL_TRACES_ENABLED">RFMXBT_ATTR_MODACC_ALL_TRACES_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_NUMBER_OF_ANALYSIS_THREADS">RFMXBT_ATTR_MODACC_NUMBER_OF_ANALYSIS_THREADS</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#modacc-results">Results</a></summary>
                                                <ul>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#df1">Df1</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MEAN">RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MEAN</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MINIMUM">RFMXBT_ATTR_MODACC_RESULTS_DF1AVG_MINIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF1MAX_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF1MAX_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF1MAX_MINIMUM">RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF1MAX_MINIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF1MAX_THRESHOLD">RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF1MAX_THRESHOLD</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#df2">Df2</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MEAN">RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MEAN</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MINIMUM">RFMXBT_ATTR_MODACC_RESULTS_DF2AVG_MINIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF2MAX_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_DF2MAX_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF2MAX_MINIMUM">RFMXBT_ATTR_MODACC_RESULTS_MINIMUM_DF2MAX_MINIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF2MAX_THRESHOLD">RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_ABOVE_DF2MAX_THRESHOLD</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#frequency-error">Frequency Error</a></summary>
                                                        <blockquote>
                                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#br">Br</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_BR_INITIAL_FREQUENCY_ERROR_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_BR_INITIAL_FREQUENCY_ERROR_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_BR_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM</a></li>
                                                                </ul></details>
                                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#modacc-frequency-error-edr">Edr</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_EDR_HEADER_FREQUENCY_ERROR_WI_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_EDR_HEADER_FREQUENCY_ERROR_WI_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_WI_PLUS_W0_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_WI_PLUS_W0_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_W0_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_EDR_PEAK_FREQUENCY_ERROR_W0_MAXIMUM</a></li>
                                                                </ul></details>
                                                                <details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#le">LE</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_ERROR_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_ERROR_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_LE_INITIAL_FREQUENCY_DRIFT_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_LE_INITIAL_FREQUENCY_DRIFT_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_MAXIMUM</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_LE_PEAK_FREQUENCY_DRIFT_RATE_MAXIMUM</a></li>
                                                                </ul></details>
                                                        </blockquote></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#devm">DEVM</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_DEVM_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_DEVM_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_RMS_DEVM_MEAN">RFMXBT_ATTR_MODACC_RESULTS_RMS_DEVM_MEAN</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_DEVM_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_DEVM_MAXIMUM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_99_PERCENT_DEVM">RFMXBT_ATTR_MODACC_RESULTS_99_PERCENT_DEVM</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_BELOW_99_PERCENT_DEVM_LIMIT">RFMXBT_ATTR_MODACC_RESULTS_PERCENTAGE_OF_SYMBOLS_BELOW_99_PERCENT_DEVM_LIMIT</a></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#magnitude-error">Magnitude Error</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_MAGNITUDE_ERROR_MEAN">RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_MAGNITUDE_ERROR_MEAN</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_MAGNITUDE_ERROR_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_MAGNITUDE_ERROR_MAXIMUM</a></li>
                                                                </ul></details></li>
                                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#phase-error">Phase Error</a></summary>
                                                                <ul>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_PHASE_ERROR_MEAN">RFMXBT_ATTR_MODACC_RESULTS_AVERAGE_RMS_PHASE_ERROR_MEAN</a></li>
                                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_PHASE_ERROR_MAXIMUM">RFMXBT_ATTR_MODACC_RESULTS_PEAK_RMS_PHASE_ERROR_MAXIMUM</a></li>
                                                                </ul></details></li>
                                                        </ul></details></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Modacc-Attributes#RFMXBT_ATTR_MODACC_RESULTS_IQ_ORIGIN_OFFSET_MEAN">RFMXBT_ATTR_MODACC_RESULTS_IQ_ORIGIN_OFFSET_MEAN</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes">ACP Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_MEASUREMENT_ENABLED">RFMXBT_ATTR_ACP_MEASUREMENT_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_OFFSET_CHANNEL_MODE">RFMXBT_ATTR_ACP_OFFSET_CHANNEL_MODE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_NUMBER_OF_OFFSETS">RFMXBT_ATTR_ACP_NUMBER_OF_OFFSETS</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_OFFSET_FREQUENCY">RFMXBT_ATTR_ACP_OFFSET_FREQUENCY</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_BURST_SYNCHRONIZATION_TYPE">RFMXBT_ATTR_ACP_BURST_SYNCHRONIZATION_TYPE</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#acp-averaging">Averaging</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_AVERAGING_ENABLED">RFMXBT_ATTR_ACP_AVERAGING_ENABLED</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_AVERAGING_COUNT">RFMXBT_ATTR_ACP_AVERAGING_COUNT</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_ALL_TRACES_ENABLED">RFMXBT_ATTR_ACP_ALL_TRACES_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS">RFMXBT_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#acp-results">Results</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_MEASUREMENT_STATUS">RFMXBT_ATTR_ACP_RESULTS_MEASUREMENT_STATUS</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_REFERENCE_CHANNEL_POWER">RFMXBT_ATTR_ACP_RESULTS_REFERENCE_CHANNEL_POWER</a></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#lower-offset">Lower Offset</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER">RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER">RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_MARGIN">RFMXBT_ATTR_ACP_RESULTS_LOWER_OFFSET_MARGIN</a></li>
                                                        </ul></details></li>
                                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#upper-offset">Upper Offset</a></summary>
                                                        <ul>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER">RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER">RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER</a></li>
                                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-ACP-Attributes#RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_MARGIN">RFMXBT_ATTR_ACP_RESULTS_UPPER_OFFSET_MARGIN</a></li>
                                                        </ul></details></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes">Twenty Db Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_MEASUREMENT_ENABLED">RFMXBT_ATTR_20DB_BANDWIDTH_MEASUREMENT_ENABLED</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#twenty-db-averaging">Averaging</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_ENABLED">RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_ENABLED</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_COUNT">RFMXBT_ATTR_20DB_BANDWIDTH_AVERAGING_COUNT</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_ALL_TRACES_ENABLED">RFMXBT_ATTR_20DB_BANDWIDTH_ALL_TRACES_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_NUMBER_OF_ANALYSIS_THREADS">RFMXBT_ATTR_20DB_BANDWIDTH_NUMBER_OF_ANALYSIS_THREADS</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#twenty-db-results">Results</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_PEAK_POWER">RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_PEAK_POWER</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_BANDWIDTH">RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_BANDWIDTH</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_HIGH_FREQUENCY">RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_HIGH_FREQUENCY</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Twenty-Db-Attributes#RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_LOW_FREQUENCY">RFMXBT_ATTR_20DB_BANDWIDTH_RESULTS_LOW_FREQUENCY</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes">Frequency Range Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_MEASUREMENT_ENABLED">RFMXBT_ATTR_FREQUENCY_RANGE_MEASUREMENT_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_SPAN">RFMXBT_ATTR_FREQUENCY_RANGE_SPAN</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#frequency-range-averaging">Averaging</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_ENABLED">RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_ENABLED</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_COUNT">RFMXBT_ATTR_FREQUENCY_RANGE_AVERAGING_COUNT</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_ALL_TRACES_ENABLED">RFMXBT_ATTR_FREQUENCY_RANGE_ALL_TRACES_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_NUMBER_OF_ANALYSIS_THREADS">RFMXBT_ATTR_FREQUENCY_RANGE_NUMBER_OF_ANALYSIS_THREADS</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#frequency-range-results">Results</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_HIGH_FREQUENCY">RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_HIGH_FREQUENCY</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Frequency-Range-Attributes#RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_LOW_FREQUENCY">RFMXBT_ATTR_FREQUENCY_RANGE_RESULTS_LOW_FREQUENCY</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes">TXP Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_MEASUREMENT_ENABLED">RFMXBT_ATTR_TXP_MEASUREMENT_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_BURST_SYNCHRONIZATION_TYPE">RFMXBT_ATTR_TXP_BURST_SYNCHRONIZATION_TYPE</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#txp-averaging">Averaging</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_AVERAGING_ENABLED">RFMXBT_ATTR_TXP_AVERAGING_ENABLED</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_AVERAGING_COUNT">RFMXBT_ATTR_TXP_AVERAGING_COUNT</a></li>
                                                </ul></details></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_ALL_TRACES_ENABLED">RFMXBT_ATTR_TXP_ALL_TRACES_ENABLED</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS">RFMXBT_ATTR_TXP_NUMBER_OF_ANALYSIS_THREADS</a></li>
                                                <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#txp-results">Results</a></summary>
                                                <ul>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MEAN">RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MAXIMUM">RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MAXIMUM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MINIMUM">RFMXBT_ATTR_TXP_RESULTS_AVERAGE_POWER_MINIMUM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_PEAK_POWER_MAXIMUM">RFMXBT_ATTR_TXP_RESULTS_PEAK_POWER_MAXIMUM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_PEAK_TO_AVERAGE_POWER_RATIO_MAXIMUM">RFMXBT_ATTR_TXP_RESULTS_PEAK_TO_AVERAGE_POWER_RATIO_MAXIMUM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_EDR_GFSK_AVERAGE_POWER_MEAN">RFMXBT_ATTR_TXP_RESULTS_EDR_GFSK_AVERAGE_POWER_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_AVERAGE_POWER_MEAN">RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_AVERAGE_POWER_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_GFSK_AVERAGE_POWER_RATIO_MEAN">RFMXBT_ATTR_TXP_RESULTS_EDR_DPSK_GFSK_AVERAGE_POWER_RATIO_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_AVERAGE_POWER_MEAN">RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_AVERAGE_POWER_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM">RFMXBT_ATTR_TXP_RESULTS_LE_CTE_REFERENCE_PERIOD_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_AVERAGE_POWER_MEAN">RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_AVERAGE_POWER_MEAN</a></li>
                                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-TXP-Attributes#RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM">RFMXBT_ATTR_TXP_RESULTS_LE_CTE_TRANSMIT_SLOT_PEAK_ABSOLUTE_POWER_DEVIATION_MAXIMUM</a></li>
                                                </ul></details></li>
                                        </ul>
                                </details>
                                <details>
                                        <summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Attributes">Advanced Attributes</a></summary>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Attributes#RFMXBT_ATTR_LIMITED_CONFIGURATION_CHANGE">RFMXBT_ATTR_LIMITED_CONFIGURATION_CHANGE</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Advanced-Attributes#RFMXBT_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL">RFMXBT_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL</a></li>
                                        </ul>
                                </details>
                        </blockquote>
                </details>
                <!--  --------------NI-RFSA details block------------------- -->
                <details>
                        <summary><a href="NI-RFSA-C-Function-Reference">NI-RFSA</a></summary>
                        <blockquote>
                                <details>
                                <summary>Functions</summary>
                                <ul>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-General-Functions">General Functions</a></summary>
                                        <blockquote>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-General-Functions#niRFSA_init">niRFSA_init</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-General-Functions#niRFSA_InitWithOptions">niRFSA_InitWithOptions</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-General-Functions#niRFSA_close">niRFSA_close</a></li>
                                        </ul>
                                        </blockquote>
                                        </details></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Configuration-Functions">Configuration Functions</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Acquisition-Functions">Acquisition Functions</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Utility-Functions">Utility Functions</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Calibration-Functions">Calibration Functions</a></li>
                                </ul>
                        </blockquote>
                        <blockquote>
                                <details>
                                <summary>Attributes</summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-General-Attributes">General Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Vertical-Attributes">Vertical Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Signal-Path-Attributes">Signal Path Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Acquisition-Attributes">Acquisition Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Acquisition-Attributes">Acquisition Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Triggers-Attributes">Triggers Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Events-Attributes">Events Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Device-Characteristics-Attributes">Device Characteristics Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Peer-To-Peer-Streaming-Attributes">Peer To Peer Streaming Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Configuration-List-Attributes">Configuration List Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Inherent-IVI-Properties-Attributes">Inherent IVI Properties Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-De-Embedding-Attributes">De-embedding Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Self-Calibration-Attributes">Self Calibration Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Factory-Calibration-Attributes">Factory Calibration Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-External-Alignment-Attributes">External Alignment Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSA-Device-Specific-Attributes">Device Specific Attributes</a></li>
                                </ul>
                        </blockquote>
                </details>
                <!--  --------------NI-RFSG details block------------------- -->
                <details>
                        <summary><a href="NI-RFSG-C-Function-Reference">NI-RFSG</a></summary>
                        <blockquote>
                                <details>
                                <summary>Functions</summary>
                                <ul>
                                        <li><details><summary><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions">General Functions</a></summary>
                                        <blockquote>
                                        <ul>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_init">niRFSG_init</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_ConfigureRF">niRFSG_ConfigureRF</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_Initiate">niRFSG_Initiate</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_CheckGenerationStatus">niRFSG_CheckGenerationStatus</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_Abort">niRFSG_Abort</a></li>
                                                <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-General-Functions#niRFSG_close">niRFSG_close</a></li>
                                        </ul>
                                        </blockquote>
                                        </details></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Generation-Configuration">Generation Configuration</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Utility-Functions">Utility Functions</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Calibration-Functions">Calibration Functions</a></li>
                                </ul>
                        </blockquote>
                        <blockquote>
                                <details>
                                <summary>Attributes</summary>
                                <ul>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Arb-Attributes">Arb Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Clock-Attributes">Clock Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Configuration-List-Attributes">Configuration List Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-De-Embedding-Attributes">De-embedding Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Device-Characteristics-Attributes">Device Characteristics Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Device-Specific-Attributes">Device Specific Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Events-Attributes">Events Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-External-Calibration-Attributes">External Calibration Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Inherent-IVI-Attributes-Attributes">Inherent IVI Attributes Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-IQ-Impairment-Attributes">IQ Impairment Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Load-Configurations-Attributes">Load Configurations Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Modulation-Attributes">Modulation Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Obsolete-Attributes">Obsolete Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Peer-To-Peer-Attributes">Peer To Peer Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-RF-Attributes">RF Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Self-Calibration-Attributes">Self Calibration Attributes</a></li>
                                        <li><a href="https://github.com/ni/grpc-device/wiki/NI-RFSG-Triggers-Attributes">Triggers Attributes</a></li>
                                </ul>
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
