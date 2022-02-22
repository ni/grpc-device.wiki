# RFmx API Differences

The following is a list of general differences between the NI-RFmx C API and the gRPC API provided by grpc-device. These differences all affect all RFmx services.

- `nidevice_grpc.Session` inputs called `instrumentHandle` in the C API are called `instrument`
  in the gRPC API. `handleOut` outputs from `Initialize` methods are also called `instrument`.
- Unlike the C API, the RFmx gRPC API only supports generic functions for getting and setting attributes.
  You can see a sample of in [this Python example](../blob/main/examples/nirfmxspecan/acp-basic.py)
  that uses `SetAttributeString()`.
- All `Split` `Fetch` methods are not included in the grpc-device API.
- See also: [General API Differences](General-API-Differences)

# Session management

In the RFmx C API, multiple calls to `Initialize` with the same `resource_name` will return the same `niRFmxInstrHandle` and increase the ref count. In the the gRPC API, each call will return a different `nidevice_grpc.Session` that maps to the same underlying `niRFmxInstrHandle`. Otherwise the behavior is the same, and each `nidevice_grpc.Session` must be closed with the corresponding `Close` method or `ResetServer`.

# Cross-driver sessions

RFmx has several methods that access sessions from NI-RFSA. 

These methods accept `nidevice_grpc.Session`s from the gRPC RFSA service:

* [InitializeFromNIRFSASession](https://github.com/ni/grpc-device/wiki/NI-RFmx-Instruments-Functions#RFmxInstr_InitializeFromNIRFSASession)
* [InitializeFromNIRFSASessionArray](https://github.com/ni/grpc-device/wiki/NI-RFmx-Instruments-Functions#RFmxInstr_InitializeFromNIRFSASessionArray)

These methods return `nidevice_grpc.Session`s that can be used with the gRPC RFSA service:

* [GetNIRFSASession](https://github.com/ni/grpc-device/wiki/NI-RFmx-Instruments-Functions#rfmxinstr_getnirfsasession)
* [GetNIRFSASessionArray](https://github.com/ni/grpc-device/wiki/NI-RFmx-Instruments-Functions#rfmxinstr_getnirfsasessionarray)

The sessions returned by `GetNIRFSASession/Array` methods will be closed when the initiating RFmx session is closed. They *should not* be closed before closing the RFmx session.

A name can be provided for the NI RFSA sessions returned by `GetNIRFSASession/Array`, using the `session_name` or `session_names` field in the `Request`.