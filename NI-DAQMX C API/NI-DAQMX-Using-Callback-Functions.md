# Using Callback Functions

The C API has a few functions that take callback functions. These are:

  - [DAQmxRegisterDoneEvent](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterDoneEvent)
  - [DAQmxRegisterEveryNSamplesEvent](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterEveryNSamplesEvent)
  - [DAQmxRegisterSignalEvent](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Task-Configuration-And-Control#DAQmxRegisterSignalEvent)

The gRPC API implements these by making these functions [server-streaming functions](https://grpc.io/docs/what-is-grpc/core-concepts/#server-streaming-rpc). For a sample of using these, see usages of `DAQmxRegisterEveryNSamplesEvent` and `DAQmxRegisterDoneEvent` in the [`analog-input-every-n-samples.py` example](https://github.com/ni/grpc-device/blob/main/examples/nidaqmx/analog-input-every-n-samples.py#L85).