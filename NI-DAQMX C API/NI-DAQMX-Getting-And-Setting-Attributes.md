# Getting and Setting Attributes

Unlike in the C API, the gRPC API only supports generic functions for getting and setting attributes. You can see a sample of getting an attribute in [this Python example](https://github.com/ni/grpc-device/blob/main/examples/nidaqmx/analog-input.py#L78) that uses `GetTaskAttributeUInt32()`, and a sample of setting an attribute in [this Python example](https://github.com/ni/grpc-device/blob/main/examples/nidaqmx/dsa-shared-timebase-and-trig-analog-input-and-output.py#L220) that uses `SetTimingAttributeString()`.
