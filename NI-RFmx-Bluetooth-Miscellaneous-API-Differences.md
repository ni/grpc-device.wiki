# Miscellaneous API Differences

The following is a list of miscellaneous differences between the NI-RFmx C API and the gRPC API provided by grpc-device.

- In the function `RFmxBT_Initialize`, the output parameter called `handleOut` in the C API is called `instrument` in the gRPC API.
- In the function `RFmxBT_ModAccFetchDemodulatedBitTrace`, the output parameter `demodulatedBits` is an array of int8 values in the C API, but is an array of int32 values in the gRPC API.
- The function `RFmxBT_ModAccFetchConstellationTraceSplit` is not present in the gRPC API.
- The function `RFmxBT_AnalyzeIQ1WaveformSplit` is not present in the gRPC API.