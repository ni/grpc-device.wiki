This page will guide you through the process of setting up the client to use streaming functionality with the DAQmx or FPGA APIs. It covers the necessary steps to configure your project, implement client-side code for different types of streaming, and handle the streaming process effectively.

Follow the steps outlined below to prepare your environment and start implementing client-side streaming APIs.

## Linking the Sideband Repository

To enable streaming functionality in your project, the first step is to link the Sideband repository. There are two ways to accomplish this:

### Option 1: Copy nisideband.dll

You can manually copy the `nisideband.dll` file into your build/debug folder. This method allows the application to dynamically load the library at runtime.

### Option 2: Static Linking

For static linking, configure your project using the following CMake option:

`SIDEBAND_STATIC `

This option is ON by default, which means the gRPC Sideband library will be statically linked to your application. Static linking embeds the library directly into the application binary, which can simplify deployment but increases the binary size.

## Adding Client Code for Different Types of Streaming

For this example, we will use the `BeginReadAnalogF64` API, which is a "StreamRead" type of API. Below is the client code for initiating a read stream using this API:

    BeginReadAnalogF64Response
    begin_read_analog_f64(const StubPtr& stub, const nidevice_grpc::Session& task, const pb::int32& num_samps_per_chan, const double& timeout, const 
    simple_variant<GroupBy, pb::int32>& fill_mode, const pb::uint32& array_size_in_samps)
    {
      ::grpc::ClientContext context;

      auto request = BeginReadAnalogF64Request{};
      request.mutable_task()->CopyFrom(task);
      request.set_num_samps_per_chan(num_samps_per_chan);
      request.set_timeout(timeout);
      const auto fill_mode_ptr = fill_mode.get_if<GroupBy>();
      const auto fill_mode_raw_ptr = fill_mode.get_if<pb::int32>();
      if (fill_mode_ptr) {
        request.set_fill_mode(*fill_mode_ptr);
      }
      else if (fill_mode_raw_ptr) {
        request.set_fill_mode_raw(*fill_mode_raw_ptr);
      }
      request.set_array_size_in_samps(array_size_in_samps);

      auto response = BeginReadAnalogF64Response{};

      raise_if_error(
          stub->BeginReadAnalogF64(&context, request, &response),
          context);

      return response;
    }


In this client code:

•	We are using the `BeginReadAnalogF64Request `proto message to set up the request parameters, including task, number of samples per channel, timeout, fill mode, and array size in samples.

•	We use the `BeginReadAnalogF64Response `to capture the server's response.

### Code Explanation

We will now break down the client code into smaller parts, explaining each component:

**a. Client Context**

`::grpc::ClientContext context;`

•	This context object holds metadata for the RPC, such as headers and timeout settings. It is passed to the server when invoking the BeginReadAnalogF64 API.

**b. Setting Up the Request (`BeginReadAnalogF64Request`)**

    auto request = BeginReadAnalogF64Request{};
    request.mutable_task()->CopyFrom(task);
    request.set_num_samps_per_chan(num_samps_per_chan);
    request.set_timeout(timeout);

•	`BeginReadAnalogF64Request`: The request message is populated using the BeginReadAnalogF64Request proto.

•	`task`: A session object representing the DAQ task, populated with the provided task session.

•	`num_samps_per_chan`: The number of samples to read per channel.

•	`timeout`: The timeout for the read operation.

•	`fill_mode`: This is a oneof field that allows two options:

•	`GroupBy`: If the field is set to GroupBy, it will use a specific mode for filling the buffer.

•	`fill_mode_raw`: If the field is set to raw, it specifies an integer value for the fill mode.

•	`array_size_in_samps`: The number of samples to request for reading.



**c. Fill Mode Configuration**

    const auto fill_mode_ptr = fill_mode.get_if<GroupBy>();
    const auto fill_mode_raw_ptr = fill_mode.get_if<pb::int32>();
    if (fill_mode_ptr) {
       request.set_fill_mode(*fill_mode_ptr);
    }
    else if (fill_mode_raw_ptr) {
      request.set_fill_mode_raw(*fill_mode_raw_ptr);
    }

•	Here, we check whether the fill_mode is set to GroupBy or raw int32, and then set the appropriate field in the request.


**d. Response Object (`BeginReadAnalogF64Response`)**



•	The `BeginReadAnalogF64Response `message will be populated with the server’s response. This message contains:

•	`status`: The status of the request (e.g., success or error).

•	`moniker`: A moniker object that identifies the stream.


**e. Making the gRPC Call**

`raise_if_error(`
    `stub->BeginReadAnalogF64(&context, request, &response),`
    `context);`

•	This line sends the request to the server and waits for the response. The gRPC call will return the response, and any error is handled by raise_if_error.

**f. Returning the Response**

`return response;`

•	Once the call is successful, the response is returned to the caller.

### 3. Explaining the Code Blocks

•	`Context Setup:` 

     ::grpc::ClientContext context;
 It is used to create a context for the RPC call. This context is necessary for managing the lifecycle of the request.

•	`Request Setup:` The BeginReadAnalogF64Request is populated with parameters that specify the details of the analog read operation, such as task information, number of samples per channel, and timeout.

•	`Fill Mode Configuration:` The fill mode determines how data is filled in case the buffer is not full. This is configured using a conditional structure that sets either a GroupBy or raw fill mode.

•	`Array Size:` The array size for the number of samples to be read is set directly in the request message.

•	`gRPC Call:` The BeginReadAnalogF64 method is called on the stub, which communicates with the server to initiate the read operation. The server will process the request and return a response.

•	`Error Handling:` Any errors during the gRPC call are raised via the raise_if_error function, which helps in debugging and providing meaningful feedback.

•	`Response Handling:` The response contains the results of the read operation. It is returned to the client after the server processes the request.


### 4. Streaming in a Loop

In a typical streaming scenario, you may want to continuously read data from the device in a loop. Here’s how you could implement streaming in a loop with this API:

    while (keep_streaming) {
        auto response = begin_read_analog_f64(stub, task, num_samps_per_chan, timeout, fill_mode, array_size_in_samps);
    
        // Process the data from response
        const auto& data = response.read_array();
        process_data(data);  // Process or store the data
    
        std::this_thread::sleep_for(std::chrono::milliseconds(100));  // Simulate delay between reads
    }

•	`Continuous Read:` The loop repeatedly calls begin_read_analog_f64 to request more data from the device. The response contains the read_array (a repeated field) with the data.

•	`Data Processing:` The data from response.read_array() can be processed or stored.

•	`Delay`: A sleep_for is used to simulate a delay between read operations, controlling the rate of streaming.





***
