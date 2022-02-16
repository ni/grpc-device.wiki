# NI-RFmx Bluetooth Miscellaneous API Differences

The following is a list of general differences between the NI-RFmx C API and the gRPC API provided by grpc-device. These differences all affect multiple functions in the API.

- In all function and attribute names, the acronym `BT` (as used in the C API) is spelled out as `Bluetooth` in the gRPC API.
- In attribute names, the abbreviation `ATTR` (as used in the C API) is spelled out as `ATTRIBUTE` in the gRPC API.
- In the gRPC API, parameter names are always snake case (e.g. `example_parameter_name`) rather than camel case (e.g. `exampleParameterName`), as used in the C API.
- Inputs called `instrumentHandle` in the C API are called `instrument` in the gRPC API.
- In several functions, the return value called `statusOrRequiredSize` in the C API is just called `status` in the gRPC API. For more information on this, refer to [Array Size Parameters](https://github.com/ni/grpc-device/wiki/NI-RFmx-Bluetooth-Array-Size-Parameters).
- Some functions in the C API use int32 parameters to represent booleans, whereas the corresponding functions in the gRPC API use booleans for those parameters.