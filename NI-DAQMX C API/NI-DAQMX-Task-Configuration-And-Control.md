# Task Configuration And Control
  - [**DAQmxAddGlobalChansToTask**](#DAQmxAddGlobalChansToTask)
  - [**DAQmxClearTask**](#DAQmxClearTask)
  - [**DAQmxConfigureLogging**](#DAQmxConfigureLogging)
  - [**DAQmxCreateTask**](#DAQmxCreateTask)
  - [**DAQmxIsTaskDone**](#DAQmxIsTaskDone)
  - [**DAQmxStartTask**](#DAQmxStartTask)
  - [**DAQmxStartNewFile**](#DAQmxStartNewFile)
  - [**DAQmxStopTask**](#DAQmxStopTask)
  - [**DAQmxWaitUntilTaskDone**](#DAQmxWaitUntilTaskDone)
  - [**Events**](#events)
    - [**DAQmxRegisterDoneEvent**](#DAQmxRegisterDoneEvent)
    - [**DAQmxRegisterEveryNSamplesEvent**](#DAQmxRegisterEveryNSamplesEvent)
    - [**DAQmxRegisterSignalEvent**](#DAQmxRegisterSignalEvent)
  - [**Advanced**](#advanced)
    - [**DAQmxGetNthTaskChannel**](#DAQmxGetNthTaskChannel)
    - [**DAQmxGetNthTaskDevice**](#DAQmxGetNthTaskDevice)
    - [**DAQmxTaskControl**](#DAQmxTaskControl)
# **DAQmxAddGlobalChansToTask**
int32 DAQmxAddGlobalChansToTask (TaskHandle taskHandle, const char channelNames[]);
## **Purpose**
Adds global virtual channels from MAX to the given task.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task to which to add the channels from MAX. |
|**channelNames**|const char []|The channels to add to the task. You can specify a list or range of channels. These channels must be valid channels available from MAX. If you pass an invalid channel, NI-DAQmx returns an error. This value is ignored if it is empty.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxClearTask**
int32 DAQmxClearTask (TaskHandle taskHandle);
## **Purpose**
Clears the task. Before clearing, this function aborts the task, if necessary, and releases any resources reserved by the task. You cannot use a task once you clear the task without recreating or reloading the task.

If you use the DAQmxCreateTask function or any of the NI-DAQmx Create Channel functions within a loop, use this function within the loop after you finish with the task to avoid allocating unnecessary memory.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task to clear.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxConfigureLogging**
int32 DAQmxConfigureLogging (TaskHandle taskHandle, const char filePath[], int32 loggingMode, const char groupName[], int32 operation);
## **Purpose**
Configures TDMS file logging for the task.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**filePath**|const char []|The path to the TDMS file to which you want to log data. |
|**loggingMode**|int32|Specifies whether to enable logging and whether to allow reading data while logging. **Log** mode allows for the best performance. However, you cannot read data while logging if you specify this mode. If you want to read data while logging, specify **Log and Read** mode. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Off||Disable logging for the task.|
|DAQmx\_Val\_Log||Enable logging for the task. You cannot read data using DAQmx Read when using this mode. If you require access to the data, read from the TDMS file. |
|DAQmx\_Val\_LogAndRead||Enable both logging and reading data for the task. You must use DAQmx Read to read samples for NI-DAQmx to stream them to disk. |

||||
| :- | :- | :- |
|**groupName**|const char []|<p>The name of the group to create within the TDMS file for data from this task. If you append data to an existing file and the specified group already exists, NI-DAQmx appends a number symbol and a number to the group name, incrementing that number until finding a group name that does not exist. For example, if you specify a group name of Voltage Task, and that group already exists, NI-DAQmx assigns the group name Voltage Task #1, then Voltage Task #2. If you do not specify a group name, NI-DAQmx uses the name of the task.</p><p>For digital input tasks, NI-DAQmx creates a group for each virtual channel in the task. For each created group, NI-DAQmx appends a hyphen and the virtual channel name to the group name.</p>|
|**operation**|int32|Specifies how to open the TDMS file. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Open||Open an existing TDMS file, and append data to that file. If the file does not exist, NI-DAQmx returns an error. |
|DAQmx\_Val\_OpenOrCreate||Open an existing TDMS file, and append data to that file. If the file does not exist, NI-DAQmx creates a new TDMS file.|
|DAQmx\_Val\_CreateOrReplace||Create a new TDMS file, or replace an existing TDMS file. |
|DAQmx\_Val\_Create||Create a new TDMS file. If the file already exists, NI-DAQmx returns an error. |

||||
| :- | :- | :- |
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxCreateTask**
int32 DAQmxCreateTask (const char taskName[], TaskHandle \*taskHandle);
## **Purpose**
Creates a task . If you use this function to create a task, you must use DAQmxClearTask to destroy it.

If you use this function within a loop, NI-DAQmx creates a new task in each iteration of the loop. Use the DAQmxClearTask function within the loop after you finish with the task to avoid allocating unnecessary memory. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskName**|const char []|Name assigned to the task.|


|![](Aspose.Words.b341b37f-54ab-4ba0-8714-9965cd874ec4.001.png)|**Note** This name may be changed internally. If you are using the C API, call DAQmxGetTaskName to verify whether the name was changed during creation. If you are using the CVI API, call DAQmxGetTaskAttribute with attribute ID DAQmx\_Task\_Name to verify the name change.|
| :- | :- |


|*Output*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle \*|A reference to the task created in this function.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxIsTaskDone**
int32 DAQmxIsTaskDone (TaskHandle taskHandle, bool32 \*isTaskDone);
## **Purpose**
Queries the status of the task and indicates if it completed execution. Use this function to ensure that the specified operation is complete before you stop the task.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|*Output*|||
|**Name**|**Type**|**Description**|
|**isTaskDone**|bool32 \*|Indicates whether the measurement or generation completed.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxStartTask**
int32 DAQmxStartTask (TaskHandle taskHandle);
## **Purpose**
Transitions the task from the committed state to the running state, which begins measurement or generation. Using this function is required for some applications and optional for others.

If you do not use this function, a measurement task starts automatically when a read operation begins. The **autoStart** parameter of the NI-DAQmx Write functions determines if a generation task starts automatically when you use an NI-DAQmx Write function.

If you do not call DAQmxStartTask and DAQmxStopTask when you call NI-DAQmx Read functions or NI-DAQmx Write functions multiple times, such as in a loop, the task starts and stops repeatedly. Starting and stopping a task repeatedly reduces the performance of the application.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task to start.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxStartNewFile**
DAQmxStartNewFile(TaskHandle taskHandle, const char filePath[]);
## **Purpose**
Starts a new TDMS file the next time data is written to disk.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**filePath**|const char []|The path to the TDMS file to which you want to log data. |
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxStopTask**
int32 DAQmxStopTask (TaskHandle taskHandle);
## **Purpose**
Stops the task and returns it to the state it was in before you called DAQmxStartTask or called an NI-DAQmx Write function with **autoStart** set to TRUE.

If you do not call DAQmxStartTask and DAQmxStopTask when you call NI-DAQmx Read functions or NI-DAQmx Write functions multiple times, such as in a loop, the task starts and stops repeatedly. Starting and stopping a task repeatedly reduces the performance of the application.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task to stop.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxWaitUntilTaskDone**
int32 DAQmxWaitUntilTaskDone (TaskHandle taskHandle, float64 timeToWait);
## **Purpose**
Waits for the measurement or generation to complete. Use this function to ensure that the specified operation is complete before you stop the task.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**timeToWait**|float64|The maximum amount of time, in seconds, to wait for the measurement or generation to complete. The function returns an error if the time elapses before the measurement or generation is complete.<br>A value of -1 (DAQmx\_Val\_WaitInfinitely) means to wait indefinitely.<br>If you set **timeToWait** to 0, the function checks once and returns an error if the measurement or generation is not done.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# Events

# **DAQmxRegisterDoneEvent**
> Note: see [Using Callback Functions](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Using-Callback-Functions) for an example of how to use this through gRPC.

int32 DAQmxRegisterDoneEvent (TaskHandle taskHandle, uInt32 options, DAQmxDoneEventCallbackPtr callbackFunction, void \*callbackData);
## **Purpose**
Registers a callback function to receive an event when a task stops due to an error or when a finite acquisition task or finite generation task completes execution. A Done event does not occur when a task is stopped explicitly, such as by calling [DAQmxStopTask](#chmtopic9).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**options**|uInt32|Use this parameter to set certain options. You can combine flags with the bitwise-OR operator ('|') to set multiple options. Pass a value of zero if no options need to be set. |

|**Value**||**Description**|
| :- | :-: | :- |
|0||The callback function is called in a DAQmx thread. This is the default value.|
|DAQmx\_Val\_SynchronousEventCallbacks||<p>The callback function is called in the thread which registered the event. In order for the callback to occur, you must be processing messages.</p><p>**Windows** This option is supported only on Windows.</p>|

||||
| :- | :- | :- |

|![](Aspose.Words.b341b37f-54ab-4ba0-8714-9965cd874ec4.001.png)|**Note** If you are receiving synchronous events faster than you are processing them, then the user interface of your application might become unresponsive.|
| :- | :- |

||||
| :- | :- | :- |
|**callbackFunction**|DAQmxDoneEventCallbackPtr|The function that you want DAQmx to call when the event occurs. The function you pass in this parameter must have the following prototype:<br>int32 CVICALLBACK Callback (TaskHandle taskHandle, int32 status, void \*callbackData);<br>Upon entry to the callback, the **taskHandle** parameter contains the handle to the task on which the event occurred. The status parameter contains the status of the task when the event occurred. If the status value is negative, it indicates an error. If the status value is zero, it indicates no error. If the status value is positive, it indicates a warning. The **callbackData** parameter contains the value you passed in the **callbackData** parameter of this function.<br>Passing NULL for this parameter unregisters the event callback function. |
|**callbackData**|void \*|A value that you want DAQmx to pass to the callback function as the function data parameter. Callback functions may be called even after a task is cleared. Do not pass the address of a local variable, a variable associated with a cleared task, or any other variable that might not be valid when the function is executed.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxRegisterEveryNSamplesEvent**
> Note: see [Using Callback Functions](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Using-Callback-Functions) for an example of how to use this through gRPC.

int32 DAQmxRegisterEveryNSamplesEvent (TaskHandle taskHandle, int32 everyNsamplesEventType, uInt32 nSamples, uInt32 options, DAQmxEveryNSamplesEventCallbackPtr callbackFunction, void \*callbackData);
## **Purpose**
Registers a callback function to receive an event when the specified number of samples is written from the device to the buffer or from the buffer to the device. This function only works with devices that support buffered tasks.
When you stop a task explicitly any pending events are discarded. For example, if you call [DAQmxStopTask](#chmtopic9) then you do not receive any pending events. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**everyNsamplesEventType**|int32|The type of event you want to receive. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Acquired\_Into\_Buffer||This event type is only supported for input tasks. Events occur when the specified number of samples are acquired into the buffer from the device.|
|DAQmx\_Val\_Transferred\_From\_Buffer||This event type is only supported for output tasks. Events occur when the specified number of samples are transferred from the buffer to the device.|

||||
| :- | :- | :- |
|**nSamples**|uInt32|The number of samples after which each event should occur.|
|**options**|uInt32|Use this parameter to set certain options. You can combine flags with the bitwise-OR operator ('|') to set multiple options. Pass a value of zero if no options need to be set. |

|**Value**||**Description**|
| :- | :-: | :- |
|0||The callback function is called in a DAQmx thread. This is the default value.|
|DAQmx\_Val\_SynchronousEventCallbacks||<p>The callback function is called in the thread which registered the event. In order for the callback to occur, you must be processing messages.</p><p>**Windows** This option is supported only on Windows.</p>|

||||
| :- | :- | :- |

|![](Aspose.Words.b341b37f-54ab-4ba0-8714-9965cd874ec4.001.png)|**Note** If you are receiving synchronous events faster than you are processing them, then the user interface of your application might become unresponsive.|
| :- | :- |

||||
| :- | :- | :- |
|**callbackFunction**|DAQmxEveryNSamplesEventCallbackPtr|The function that you want DAQmx to call when the event occurs. The function you pass in this parameter must have the following prototype:<br>int32 CVICALLBACK Callback (TaskHandle taskHandle, int32 everyNsamplesEventType, uInt32 nSamples, void \*callbackData);<br>Upon entry to the callback, the **taskHandle** parameter contains the handle to the task on which the event occurred. The **everyNSamplesEventType** parameter contains the value you passed in the **everyNSamplesEventType** parameter of this function. The **nSamples** parameter contains the value you passed in the **nSamples** parameter of this function. The **callbackData** parameter contains the value you passed in the **callbackData** parameter of this function.<br>Passing NULL for this parameter unregisters the event callback function. |
|**callbackData**|void \*|A value that you want DAQmx to pass to the callback function as the function data parameter. Callback functions may be called even after a task is cleared. Do not pass the address of a local variable, a variable associated with a cleared task, or any other variable that might not be valid when the function is executed.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxRegisterSignalEvent**
> Note: see [Using Callback Functions](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Using-Callback-Functions) for an example of how to use this through gRPC.

int32 DAQmxRegisterSignalEvent (TaskHandle taskHandle, int32 signalID, uInt32 options, DAQmxSignalEventCallbackPtr callbackFunction, void \*callbackData);
## **Purpose**
Registers a callback function to receive an event when the specified hardware event occurs.
When you stop a task explicitly any pending events are discarded. For example, if you call [DAQmxStopTask](#chmtopic9) then you do not receive any pending events.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**signalID**|int32|The signal for which you want to receive results. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_SampleClock||Sample clock|
|DAQmx\_Val\_SampleCompleteEvent||Sample complete event|
|DAQmx\_Val\_ChangeDetectionEvent||Change detection event|
|DAQmx\_Val\_CounterOutputEvent||Counter output event|

||||
| :- | :- | :- |
|**options**|uInt32|Use this parameter to set certain options. You can combine flags with the bitwise-OR operator ('|') to set multiple options. Pass a value of zero if no options need to be set. |

|**Value**||**Description**|
| :- | :-: | :- |
|0||The callback function is called in a DAQmx thread. This is the default value.|
|DAQmx\_Val\_SynchronousEventCallbacks||<p>The callback function is called in the thread which registered the event. In order for the callback to occur, you must be processing messages.</p><p>**Windows** This option is supported only on Windows.</p>|

||||
| :- | :- | :- |

|![](Aspose.Words.b341b37f-54ab-4ba0-8714-9965cd874ec4.001.png)|**Note** If you are receiving synchronous events faster than you are processing them, then the user interface of your application might become unresponsive.|
| :- | :- |

||||
| :- | :- | :- |
|**callbackFunction**|DAQmxSignalEventCallbackPtr|The function that you want DAQmx to call when the event occurs. The function you pass in this parameter must have the following prototype:<br>int32 CVICALLBACK Callback (TaskHandle taskHandle, int32 signalID, void \*callbackData);<br>Upon entry to the callback, the **taskHandle** parameter contains the handle to the task on which the event occurred. The **signalID** parameter contains the value you passed in the **signalID** parameter of this function. The **callbackData** parameter contains the value you passed in the **callbackData** parameter of this function.<br>Passing NULL for this parameter unregisters the event callback function. |
|**callbackData**|void \*|A value that you want DAQmx to pass to the callback function as the function data parameter. Callback functions may be called even after a task is cleared. Do not pass the address of a local variable, a variable associated with a cleared task, or any other variable that might not be valid when the function is executed.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# Advanced

# **DAQmxGetNthTaskChannel**
int32 DAQmxGetNthTaskChannel (TaskHandle taskHandle, uInt32 index, char buffer[], int32 bufferSize);
## **Purpose**
Returns the *N*th channel. This function takes the **taskHandle**, **index**, and **bufferSize** you specify and returns the *N*th channel.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**index**|uInt32|The *N*th channel to return. The **index** starts at 1.|
|**bufferSize**|int32|The size, in bytes, of **buffer**. If you pass 0, this function returns the number of bytes needed to allocate.|
|*Output*|||
|**buffer**|char []|The *N*th channel in the index. If you pass NULL, this function returns the number of bytes needed to allocate. |
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A negative value indicates an error.<br>For this function, if you pass NULL for the buffer or 0 for the buffer size, this function returns the number of bytes needed to allocate.|

# **DAQmxGetNthTaskDevice**
int32 DAQmxGetNthTaskDevice (TaskHandle taskHandle, uInt32 index, char buffer[], int32 bufferSize);
## **Purpose**
Returns the *N*th device. This function takes the **taskHandle**, **index**, and **bufferSize** you specify and returns the *N*th device.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**index**|uInt32|The *N*th device you want to return. The **index** starts at 1.|
|**bufferSize**|int32|The size, in bytes, of **buffer**. If you pass 0, this function returns the number of bytes needed to allocate.|
|*Output*|||
|**buffer**|char []|The *N*th device in the index. If you pass NULL, this function returns the number of bytes needed to allocate. |
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A negative value indicates an error.<br>For this function, if you pass NULL for the buffer or 0 for the buffer size, this function returns the number of bytes needed to allocate.|

# **DAQmxTaskControl**
int32 DAQmxTaskControl (TaskHandle taskHandle, int32 action);
## **Purpose**
Alters the state of a task according to the **action** you specify. To minimize the time required to start a task, for example, DAQmxTaskControl can commit the task prior to starting.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**taskHandle**|TaskHandle|The task used in this function.|
|**action**|int32|Specifies how to alter the task state. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Task\_Start||Starts execution of the task.|
|DAQmx\_Val\_Task\_Stop||Stops execution of the task.|
|DAQmx\_Val\_Task\_Verify||Verifies that all task parameters are valid for the hardware.|
|DAQmx\_Val\_Task\_Commit||Programs the hardware as much as possible according to the task configuration.|
|DAQmx\_Val\_Task\_Reserve||Reserves the hardware resources needed for the task. No other tasks can reserve these same resources.|
|DAQmx\_Val\_Task\_Unreserve||Releases all previously reserved resources.|
|DAQmx\_Val\_Task\_Abort||Abort is used to stop an operation, such as Read or Write, that is currently active. Abort puts the task into an unstable but recoverable state. To recover the task, call Start to restart the task or call Stop to reset the task without starting it.|

||||
| :- | :- | :- |
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

