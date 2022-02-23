# NI-RFmx WLAN API Differences

- See also [NI-RFmx API Differences](NI-RFmx-API-Differences).

## N Waveform Functions

Three functions in the NI-RFmx WLAN C API take N Waveform inputs. In gRPC while arraySize does not need to be provided, the size array of the waveform does still need to be provided:

> AnalyzeNWaveformsIQ  
> AnalyzeNWaveformsSpectrum  
> OFDMModAccCfgNReferenceWaveforms

