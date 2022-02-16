# Array Size Parameters

Many functions in the C API that take in arrays also take in the array size. For example, the C prototype of [`RFmxBT_ModAccFetchDf1maxTrace`](https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Fetch-Results-Functions#RFmxBT_ModAccFetchDf1maxTrace) is :

> int32 __stdcall RFmxBT_ModAccFetchDf1maxTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 time[], float32 df1max[], int32 arraySize, int32* actualArraySize);

Here, `arraySize` is just the size of the `time` and `df1max` parameters.

In the gRPC API, the `arraySize` parameter is not present; the gRPC layer automatically determines the correct value to pass in.

Additionally, some functions behave similarly for character arrays. For example, `RFmxBT_GetError`'s parameter `errorDescriptionBufferSize` is present in the C API but absent in the gRPC API, because the gRPC layer automatically determines the necessary buffer size.

The following is a list of functions that this API difference applies to:

> RFmxBT_GetError  
> RFmxBT_GetErrorString  
> RFmxBT_SetAttributeI8Array  
> RFmxBT_SetAttributeI32Array  
> RFmxBT_SetAttributeI64Array  
> RFmxBT_SetAttributeU8Array  
> RFmxBT_SetAttributeU32Array  
> RFmxBT_SetAttributeU64Array  
> RFmxBT_SetAttributeF32Array  
> RFmxBT_SetAttributeF64Array
> RFmxBT_SetAttributeNIComplexSingleArray  
> RFmxBT_SetAttributeNIComplexDoubleArray  
> RFmxBT_GetAttributeString  
> RFmxBT_GetAttributeI8Array  
> RFmxBT_GetAttributeI32Array  
> RFmxBT_GetAttributeI64Array  
> RFmxBT_GetAttributeU8Array  
> RFmxBT_GetAttributeU32Array  
> RFmxBT_GetAttributeU64Array  
> RFmxBT_GetAttributeF32Array  
> RFmxBT_GetAttributeF64Array  
> RFmxBT_GetAttributeNIComplexSingleArray  
> RFmxBT_GetAttributeNIComplexDoubleArray  
> RFmxBT_ModAccFetchDf1maxTrace  
> RFmxBT_ModAccFetchFrequencyTrace  
> RFmxBT_ModAccFetchDf2maxTrace  
> RFmxBT_ModAccFetchFrequencyErrorTraceBR  
> RFmxBT_ModAccFetchFrequencyErrorWiPlusW0TraceEDR  
> RFmxBT_ModAccFetchFrequencyErrorTraceLE  
> RFmxBT_ModAccFetchRMSDEVMTrace  
> RFmxBT_ModAccFetchDEVMPerSymbolTrace  
> RFmxBT_ModAccFetchDemodulatedBitTrace  
> RFmxBT_ModAccFetchConstellationTrace  
> RFmxBT_ACPFetchOffsetMeasurementArray  
> RFmxBT_ACPFetchSpectrum  
> RFmxBT_ACPFetchAbsolutePowerTrace  
> RFmxBT_ACPFetchMaskTrace  
> RFmxBT_20dBBandwidthFetchSpectrum  
> RFmxBT_TXPFetchPowerTrace  
> RFmxBT_TXPFetchLECTETransmitSlotPowersArray  
> RFmxBT_FrequencyRangeFetchSpectrum  
> RFmxBT_AnalyzeIQ1Waveform  
> RFmxBT_BuildSignalString  
> RFmxBT_BuildOffsetString  
> RFmxBT_BuildSlotString  
> RFmxBT_GetAllNamedResultNames  