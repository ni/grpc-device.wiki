This page will guide you through the process of setting up the client to use streaming functionality with the DAQmx or FPGA APIs. It covers the necessary steps to configure your project, implement client-side code for different types of streaming, and handle the streaming process effectively.

Follow the steps outlined below to prepare your environment and start implementing client-side streaming APIs.

## Linking the Sideband Repository

To enable streaming functionality in your project, the first step is to link the Sideband repository. There are two ways to accomplish this:

### Option 1: Dynamic linking

To use this method, follow these steps:

* **Build the Sideband Repository:** You can find the repository and build instructions [here](https://github.com/ni/grpc-sideband/blob/main/docs/building.md).

* **Locate the DLL:** Once the build is complete, locate the generated `ni_grpc_sideband.dll` file.

* **Copy the DLL:** Place the `ni_grpc_sideband.dll` file in the directory where your client application is located.

This allows the application to dynamically load the library at runtime.

### Option 2: Static Linking

For static linking, configure your project using the following CMake option:

`SIDEBAND_STATIC `

This option is ON by default, which means the gRPC Sideband library will be statically linked to your application. Static linking embeds the library directly into the application binary, which can simplify deployment but increases the binary size.

## Feature Toggle for Moniker Streaming

For moniker based streaming, the `moniker_streaming` feature toggle must be set to true. Moniker streaming APIs are enabled only when this toggle is active.

Set it to true in your config file:

    moniker_streaming: true

## Adding Client Code for Different Types of Streaming

For this example, we will write a client code for Daqmx streaming. We will use the `BeginReadDigitalScalarU32` API, which is a "StreamRead" type of API.

This API uses gRPC streaming to function. To see an example that uses sideband streaming, refer to the [Sideband Streaming Example](https://github.com/ni/grpc-device/wiki/Sideband-Streaming-Example).

Below is the client code for initiating a read stream using this API:

    // Setup Daqmx task and request parameter
    BeginReadDigitalScalarU32Request request;

    BeginReadDigitalScalarU32Response response;
    StubPtr stub = std::make_unique<NiDAQmx::Stub>(grpc::CreateChannel(target_str, creds)); // Create a gRPC stub to access DAQmx API functions over gRPC.
    ni::data_monikers::DataMoniker::Stub moniker_service(grpc::CreateChannel(target_str, creds)); //Create a Data Moniker stub to interact with moniker API for streaming data

    stub->BeginReadDigitalScalarU32(&context, request, &response);

    auto begin_read_u32_response = response;

    ni::data_monikers::Moniker* read_moniker_u32 = new ni::data_monikers::Moniker(begin_read_u32_response.moniker());

    grpc::ClientContext moniker_context;
    ni::data_monikers::MonikerList read_requests;
    read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);

    auto stream = moniker_service.StreamRead(&moniker_context, read_requests);

    for (int i = 0; i < 5; i++) {
        nidaqmx_grpc::MonikerReadDigitalScalarU32Response read_value_u32;
        ni::data_monikers::MonikerReadResponse read_result;
        stream->Read(&read_result);
        read_result.data().values(0).UnpackTo(&read_value_u32);

        // Validate if required
    }

    moniker_context.TryCancel();


### Code Explanation

We will now break down the client code into smaller parts, explaining each component:

**Prepare the Request for the gRPC Call**

* `BeginReadDigitalScalarU32Request request;`: The `BeginReadDigitalScalarU32Request `message is defined in the `grpc.pb.h` file (generated from the `.proto` file). This message will be used to make the `BeginReadDigitalScalarU32` gRPC call.

**Call the BeginReadDigitalScalarU32 API**

    BeginReadDigitalScalarU32Response response;
    stub->BeginReadDigitalScalarU32(&context, request, &response);

This is the gRPC call to begin the reading process:

* `BeginReadDigitalScalarU32Response response;`: This is where the response from the server will be stored after the gRPC call is completed.

* `stub->BeginReadDigitalScalarU32(&context, request, &response);`: This calls the `BeginReadDigitalScalarU32 `method on the gRPC stub, passing the context and request, and receiving the response.


**Extract the Moniker**

    auto begin_read_u32_response = response;

The response from the `BeginReadDigitalScalarU32 `API contains a `moniker`. The moniker is a reference to the ongoing task that we will use in the streaming request. Here, we store the response in a variable for easy reference.

**Create the Moniker for the StreamRead Request**

    ni::data_monikers::Moniker* read_moniker_u32 = new 
    ni::data_monikers::Moniker(begin_read_u32_response.moniker());


This line creates a new `Moniker `object using the moniker returned from the `BeginReadDigitalScalarU32Response`. This moniker will be used in the subsequent `StreamRead `request to identify the specific data stream.

**Set Up the StreamRead Request**

    grpc::ClientContext moniker_context;
    ni::data_monikers::MonikerList read_requests;
    read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);

* `ni::data_monikers::MonikerList read_requests;`: This prepares the request message for the streaming API. It will contain a list of monikers (eg: read_moniker, write_moniker. In this case, just one moniker).

* `read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);`: This adds the previously created moniker to the read_requests list, signaling which data stream we want to read from.

**Start the Stream Using StreamRead**

    auto stream = moniker_service.StreamRead(&moniker_context, read_requests);

Here, we call the `StreamRead` method to begin streaming data:

* `StreamRead(&moniker_context, read_requests):` This method starts the streaming process, using the moniker context and the request with the moniker list to specify which stream to read.

**Streaming in a Loop**

    for (int i = 0; i < 5; i++) {
        nidaqmx_grpc::MonikerReadDigitalScalarU32Response read_value_u32;
        ni::data_monikers::MonikerReadResponse read_result;
        stream->Read(&read_result);
        read_result.data().values(0).UnpackTo(&read_value_u32);
    }

This loop continuously reads data from the stream:

* `stream->Read(&read_result);`: The Read() function fetches the next chunk of data from the stream.

* `read_result.data().values(0).UnpackTo(&read_value_u32);`: After reading the data, we unpack the scalar value into read_value_u32.

***
