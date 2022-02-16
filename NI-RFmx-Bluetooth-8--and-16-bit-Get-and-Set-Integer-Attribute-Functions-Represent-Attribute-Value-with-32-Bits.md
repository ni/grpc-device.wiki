# 8- and 16-bit Get and Set Integer Attribute Functions Represent Attribute Value with 32 Bits

In the gRPC API for NI-RFmx Bluetooth, most integer attributes are represented with 32 bits, and there are no integer attributes represented with only 8 or 16 bits. Although the Get and Set Attribute functions are available in 8- and 16- bit versions (just like in the C API), the `attrVal` parameters are represented as 32-bit values rather than 8- or 16-bit values. If these functions are called, the gRPC layer expands or coerces the provided value as needed.

For example, the function header for `RFmxBT_SetAttributeI8` is:

> int32 __stdcall RFmxBT_SetAttributeI8 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int8 attrVal);

In the gRPC version of the function, `attrVal` is an int32 value, and the gRPC layer coerces the value to an int8 when passing the value to the NI-RFmx driver. The same is true for array attributes, where for example, the gRPC API would expect an array of int32 values when the C API would expect an array of int8 values.

The following is a list of functions that this API difference applies to:

> RFmxBT_SetAttributeI8  
> RFmxBT_SetAttributeU8  
> RFmxBT_SetAttributeI16  
> RFmxBT_SetAttributeU16  
> RFmxBT_SetAttributeI8Array  
> RFmxBT_GetAttributeI8  
> RFmxBT_GetAttributeU8  
> RFmxBT_GetAttributeI16  
> RFmxBT_GetAttributeU16  
> RFmxBT_GetAttributeI8Array  