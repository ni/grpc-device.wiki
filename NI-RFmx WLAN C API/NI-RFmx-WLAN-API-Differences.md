# NI-RFmx WLAN API Differences

- See also [NI-RFmx API Differences](NI-RFmx-API-Differences).

## N Waveform Functions

Three functions in the NI-RFmx WLAN gRPC API have inputs that are an array of multiple (`N`) waveforms passed in the same style as the C API. 
The data for the `N` waveforms is a single array (`iq` or `waveform`). `x0`, `dx`, and `iq_sizes` or `wavefroms_sizes` are arrays with one entry for each of the `N` waveforms and must all have the same `N` number of elements.
THe size of `iq` or `waveform` must be equal to teh sum of the elements in `iq_sizes` or `wavefroms_sizes`. See [Array Size Parameters](https://github.com/ni/grpc-device/wiki/General-API-Differences#array-size-parameters) for more information on normal array passing.

> [AnalyzeNWaveformsIQ](https://github.com/ni/grpc-device/wiki/NI-RFmx-WLAN-Advanced-Functions#RFmxWLAN_AnalyzeNWaveformsIQ)  
> [AnalyzeNWaveformsSpectrum](https://github.com/ni/grpc-device/wiki/NI-RFmx-WLAN-Advanced-Functions#RFmxWLAN_AnalyzeNWaveformsSpectrum)  
> [OFDMModAccCfgNReferenceWaveforms](https://github.com/ni/grpc-device/wiki/NI-RFmx-WLAN-Configuration-Functions#RFmxWLAN_OFDMModAccCfgNReferenceWaveforms)

