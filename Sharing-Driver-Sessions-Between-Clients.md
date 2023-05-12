## Overview

The NI gRPC Device Server allows sharing driver sessions between multiple gRPC clients. This enables test architects to build applications, services, and systems that share driver sessions between multiple OS processes, network hosts, and/or programming languages.

## Session Naming

Session names are user-specified names that identify driver sessions on the NI gRPC Device Server. Specifying a name for a session enables sharing the session between multiple gRPC clients. To specify a session name, set the `session_name` field in the initialize request.

If you do not specify a session name, or you specify an empty string, the NI gRPC Device Server automatically chooses a unique name.

For example, [`niscope.proto`](https://github.com/ni/grpc-device/blob/main/generated/niscope/niscope.proto) defines `InitWithOptionsRequest`:
```proto
message InitWithOptionsRequest {
  string session_name = 1;
  string resource_name = 2;
  bool id_query = 3;
  bool reset_device = 4;
  string option_string = 5;
  nidevice_grpc.SessionInitializationBehavior initialization_behavior = 6;
}
```

This code from one of the Python example programs initializes an NI-SCOPE session, setting its session name to "demo":
```python
init_result = niscope_client.InitWithOptions(
    niscope_types.InitWithOptionsRequest(
        session_name="demo",
        resource_name=RESOURCE,
        id_query=False,
        option_string=OPTIONS,
    )
)
```

When multiple clients execute this code:
- The first initialize call creates a session named "demo" on the server, with the specified resource name and option string.
- Subsequent initialize calls returns the same session as the first call, without creating a new session.

> **Note**
> 
> The NI gRPC Device Server only uses the session name to identify sessions. If a session with the specified name already exists, the NI gRPC Device Server ignores the specified resource name, channel string, option string, etc.

## Session Initialization Behavior

The `initialization_behavior` setting in the initialize request tells NI gRPC Device Server whether to create a new driver session or attach to an existing driver session.

The `SessionInitializationBehavior` enum is defined in [`session.proto`](https://github.com/ni/grpc-device/blob/main/imports/protobuf/session.proto):
```proto
enum SessionInitializationBehavior {
  SESSION_INITIALIZATION_BEHAVIOR_UNSPECIFIED = 0;
  SESSION_INITIALIZATION_BEHAVIOR_INITIALIZE_NEW = 1;
  SESSION_INITIALIZATION_BEHAVIOR_ATTACH_TO_EXISTING = 2;
}
```

Possible settings:
- `UNSPECIFIED` (default): The NI gRPC Device Server will attach to an existing session with the specified name if it exists, otherwise the server will initialize a new session.
- `INITIALIZE_NEW`: Require the NI gRPC Device Server to initialize a new session with the specified name. If a session with the specified name already exists, the initialize call fails with gRPC status code `ALREADY_EXISTS`.
- `ATTACH_TO_EXISTING`: Require the NI gRPC Device Server to attach to an existing session with the specified name. If a session with the specified name does not exist, the initialize call fails with gRPC status code `FAILED_PRECONDITION`.

## Driver APIs

### NI Modular Instruments

For documentation on gRPC session naming/initialization in NI Modular Instruments LabVIEW APIs, see the appropriate [Initialize for gRPC Session](https://www.ni.com/docs/en-US/bundle/ni-dcpower-labview-api-ref/page/nidcpowerviref/nidcpower_initialize_with_independent_channels_for_grpc_session.html), [Attach gRPC Session](https://www.ni.com/docs/en-US/bundle/ni-dcpower-labview-api-ref/page/nidcpowerviref/nidcpower_attach_grpc_session.html), and [Detach gRPC Session](https://www.ni.com/docs/en-US/bundle/ni-dcpower-labview-api-ref/page/nidcpowerviref/nidcpower_detach_grpc_session.html) VIs for the API you are using.

For documentation on gRPC session naming/initialization in NI Modular Instruments Python APIs, see the [gRPC Support](https://nimi-python.readthedocs.io/en/master/nidcpower/grpc_session_options.html) page for the API you are using.

### NI-DAQmx

For NI gRPC Device Server, a NI-DAQmx task is considered to be a type of driver session. [`nidaqmx.proto`](https://github.com/ni/grpc-device/blob/main/generated/nidaqmx/nidaqmx.proto)'s equivalent of the session initialize request is `CreateTaskRequest`:
```proto
message CreateTaskRequest {
  string session_name = 1;
  nidevice_grpc.SessionInitializationBehavior initialization_behavior = 2;
}
```

NI-DAQmx tasks have names (independent of NI gRPC Device Server), which are used to refer to saved tasks in NI MAX and LabVIEW projects. The NI gRPC Device Server uses the session name as the NI-DAQmx task name. If a saved task with the same name exists in NI MAX, `CreateTaskRequest` will return an error, but you can use the `LoadTaskRequest` to load the saved task.

For documentation on gRPC session naming/initialization in the NI-DAQmx Python API, see the [`nidaqmx.grpc_session_options`](https://nidaqmx-python.readthedocs.io/en/latest/grpc_session_options.html) page.