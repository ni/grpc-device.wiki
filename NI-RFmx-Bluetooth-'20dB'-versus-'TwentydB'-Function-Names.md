# '20dB' versus 'TwentydB' Function Names

Three functions in the NI-RFmx Bluetooth C API begin with the prefix `20dB`:

> RFmxBT_20dBBandwidthCfgAveraging  
> RFmxBT_20dBBandwidthFetchMeasurement  
> RFmxBT_20dBBandwidthFetchSpectrum  

In the gRPC API, the word `Twenty` is spelled out in the function names, so that the names take this form instead:

> TwentydBBandwidthCfgAveraging  
> TwentydBBandwidthFetchMeasurement  
> TwentydBBandwidthFetchSpectrum  