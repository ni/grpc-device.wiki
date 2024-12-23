This page will guide you through the process of setting up the client to use streaming functionality with the DAQmx or FPGA APIs. It covers the necessary steps to configure your project, implement client-side code for different types of streaming, and handle the streaming process effectively.

Follow the steps outlined below to prepare your environment and start implementing client-side streaming APIs.

## Linking the Sideband Repository

To enable streaming functionality in your project, the first step is to link the Sideband repository. There are two ways to accomplish this:

### Option 1: Dynamic linking

To use this method, follow these steps:

* **Build the Sideband Repository:** You can find the repository and build instructions [here](https://github.com/ni/grpc-sideband/blob/main/docs/building.md).

* **Locate the DLL:** Once the build is complete, locate the generated nisideband.dll file.

* **Copy the DLL:** Place the nisideband.dll file in the directory where your client application is located.

This allows the application to dynamically load the library at runtime.

### Option 2: Static Linking

For static linking, configure your project using the following CMake option:

`SIDEBAND_STATIC `

This option is ON by default, which means the gRPC Sideband library will be statically linked to your application. Static linking embeds the library directly into the application binary, which can simplify deployment but increases the binary size.

## Adding Client Code for Different Types of Streaming

For this example, we will use the `BeginReadDigitalScalarU32` API, which is a "StreamRead" type of API.

This API uses gRPC streaming to function. To see an example that uses sideband streaming, refer to the [Setup a Client for Sideband Streaming](https://github.com/ni/grpc-device/wiki/Setup-a-client-for-streaming/_edit#link-to-sideband-streaming-page).

Below is the client code for initiating a read stream using this API:

    auto session = std::make_unique<nidevice_grpc::Session>();

    grpc::ClientContext context;
    BeginReadDigitalScalarU32Request request;
    request.mutable_task()->CopyFrom(*session);
    request.set_timeout(0);

    BeginReadDigitalScalarU32Response response;
    stub()->BeginReadDigitalScalarU32(&context, request, &response);

    auto begin_read_u32_response = response;

    ni::data_monikers::Moniker* read_moniker_u32 = new ni::data_monikers::Moniker(begin_read_u32_response.moniker());

    grpc::ClientContext moniker_context;
    ni::data_monikers::MonikerList read_requests;
    read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);

    auto stream = moniker_stub().get()->StreamRead(&moniker_context, read_requests);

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

**a. Initialize the Session**

`auto session = std::make_unique<nidevice_grpc::Session>();`

* This line creates a new session object, which is essential for initiating and managing 
  interactions with the hardware, such as reading and writing data.

**b. Prepare the Request for the gRPC Call**

    grpc::ClientContext context;
    BeginReadDigitalScalarU32Request request;
    request.mutable_task()->CopyFrom(*session);
    request.set_timeout(0);


* `grpc::ClientContext context;`: This creates the context for the gRPC call. It holds metadata about the call, like timeouts, cancellation signals, etc.

* `BeginReadDigitalScalarU32Request request;`: The `BeginReadDigitalScalarU32Request `message is defined in the `grpc.pb.h` file (generated from the `.proto` file). This message will be used to make the `BeginReadDigitalScalarU32` gRPC call.

* `request.mutable_task()->CopyFrom(*session);`: The session object is copied into the request to specify which task will be used for the read operation.

* `request.set_timeout(0);`: This sets a timeout of 0, meaning the operation has no time limit. You can adjust this value depending on your needs.

**c. Call the BeginReadDigitalScalarU32 API**

    BeginReadDigitalScalarU32Response response;
    stub()->BeginReadDigitalScalarU32(&context, request, &response);

This is the gRPC call to begin the reading process:

* `BeginReadDigitalScalarU32Response response;`: This is where the response from the server will be stored after the gRPC call is completed.

* `stub()->BeginReadDigitalScalarU32(&context, request, &response);`: This calls the `BeginReadDigitalScalarU32 `method on the stub, passing the context and request, and receiving the response. The stub is the client-side representation of the service that connects to the server.


**d. Extract the Moniker**

    auto begin_read_u32_response = response;

The response from the `BeginReadDigitalScalarU32 `API contains a `moniker`. The moniker is a reference to the ongoing task that we will use in the streaming request. Here, we store the response in a variable for easy reference.

**e. Create the Moniker for the StreamRead Request**

    ni::data_monikers::Moniker* read_moniker_u32 = new 
    ni::data_monikers::Moniker(begin_read_u32_response.moniker());


This line creates a new `Moniker `object using the moniker returned from the `BeginReadDigitalScalarU32Response`. This moniker will be used in the subsequent `StreamRead `request to identify the specific data stream.

**f. Set Up the StreamRead Request**

    grpc::ClientContext moniker_context;
    ni::data_monikers::MonikerList read_requests;
    read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);

* `grpc::ClientContext moniker_context;`: This creates a new context for the streaming request. It allows us to manage the stream, including cancellation and metadata.

* `ni::data_monikers::MonikerList read_requests;`: This prepares the request message for the streaming API. It will contain a list of monikers (eg: read_moniker, write_moniker. In this case, just one moniker).

* `read_requests.mutable_read_monikers()->AddAllocated(read_moniker_u32);`: This adds the previously created moniker to the read_requests list, signaling which data stream we want to read from.

**g. Start the Stream Using StreamReadt**

    auto stream = moniker_stub().get()->StreamRead(&moniker_context, read_requests);

Here, we call the `StreamRead `method on the `moniker_stub `object to begin streaming data:

* `moniker_stub():` This is the client-side stub for the Data Moniker service.

* `StreamRead(&moniker_context, read_requests):` This method starts the streaming process, using the moniker context and the request with the moniker list to specify which stream to read.

**h. Streaming in a Loop**

    for (int i = 0; i < 5; i++) {
        nidaqmx_grpc::MonikerReadDigitalScalarU32Response read_value_u32;
        ni::data_monikers::MonikerReadResponse read_result;
        stream->Read(&read_result);
        read_result.data().values(0).UnpackTo(&read_value_u32);
    }

This loop continuously reads data from the stream:

* `stream->Read(&read_result);`: The Read() function fetches the next chunk of data from the stream.

* `read_result.data().values(0).UnpackTo(&read_value_u32);`: After reading the data, we unpack the scalar value into read_value_u32.

**i. Cancel the Stream and Clean Up**

    moniker_context.TryCancel();

Finally, the `TryCancel()` method is called to cancel the stream if it is still ongoing. This ensures that the connection to the server is closed and resources are freed properly.


***
