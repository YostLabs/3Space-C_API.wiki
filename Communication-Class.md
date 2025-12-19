**Communication Classes (Com Classes)** are structures that define the standardized interface that allow the Sensor API to work across various different transport protocols (serial, USB, I2C, SPI, ...) and hardware. Before you can start using the Sensor API, there must first be a `TSS_Com_Class` that can be used to connect and communicate with a sensor. The main repository contains some already implemented **Com Classes** in the [communication folder](https://github.com/YostLabs/3Space-C_API/tree/main/communication).

**Note:** At the time of writing, most default com classes for desktop platforms are still in the work. If you are working on a desktop platform and there is not currently a com class available, and you do not want to implement your own, contact us at techsupport@yostlabs.com to see if we can accelerate a specific platforms com class creation. Alternatively, check out the cross platform [Python API](https://github.com/YostLabs/3SpacePythonPackage) for desktop use.

# Com Class Structure
A com class is an instance of a `struct TSS_Com_Class` as defined in [com_class.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/com/com_class.h). This is primarily a set of function pointers as defined in a `struct TSS_Com_Class_API` object, and some additional information for the com class, such as if it _reenumerates_ when resetting. The functions for a `TSS_Com_Class` all take a pointer to the com class object itself. It is expected that a new com class type is a struct with the `struct TSS_Com_Class` as the first member to allow casting the `struct TSS_Com_Class*` to your type to access properties specific to that com class type.

Here are all the functions for a com class that are available.

**Connection Management:**
| Name | Conditions | Description |
|------|------------|-------------|
| open | Required | Initializes the communication port. |
| close | Required | De-initializes the communication port. |
| auto_detect | optional | Enumerate over available ports passing them to a callback to handle. |
| reenumerate | *optional | Similar to auto_detect, but re-initializes the com object in-place.<br>* If your device reenumerates (such as a serial connection when switching between bootloader and firmware mode) this must be implemented to allow proper reconnect behavior. |

**Output Stream:**
| Name | Conditions | Description |
|------|------------|-------------|
| write | Required | Outputs data |
| begin_write | TSS_BUFFERED_WRITES (default) | Do any initialization to prepare for buffering data with **write** instead of immediately outputting. |
| end_write | TSS_BUFFERED_WRITES (default) | Finalize the current buffered write. Send the buffered data out over the communication interface. |

**Input Stream:**
| Name | Conditions | Description |
|------|------------|-------------|
| read | Required | Reads up to specified number of bytes. Returns number of bytes read. |
| read_until | Required | Reads up to (and including) a specified value. Returns number of bytes read. |
| set_timeout | Required | Sets a timeout in milliseconds that any input stream function will return after.<br>**Note:** A timeout of 0 is considered not blocking rather than an indefinite block. |
| get_timeout | Required | Returns the currently set timeout. |
| clear_immediate | Required | Clear all data from the input stream. |
| clear_timeout | Required | Continuously clear all data from the input_stream until either the specified timeout is exceeded between individual clears, or the total time has elapsed the com classes currently set timeout. |
| peek | !TSS_MINIMAL_SENSOR (default) | Reads out, but does not remove from the com classes buffer, a specified number of bytes. Returns the number of bytes peeked. |
| peek_until | !TSS_MINIMAL_SENSOR (default) | Reads up to (and including) a specified value, but does not remove from the com classes buffer. Returns number of bytes peeked. |
| peek_capacity | !TSS_MINIMAL_SENSOR (default) | Returns the maximum peek length (input buffer size) of the com class. |
| length | !TSS_MINIMAL_SENSOR (default) | Returns the current number of bytes available to be read out. |

# Creating A Com Class
There are two main ways to create a com class. One is to implement all of the functions yourself, and the other is to take advantage of the **Managed Com Class** provided by the API. While a full custom implementation can be fully optimized for your use case, the **Managed Com Class** is significantly less work to implement and will work for the majority of cases.

## Managed Com Class
The `struct TSS_Managed_Com_Class` located in [managed_com.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/com/managed_com.h) and [managed_com.c](https://github.com/YostLabs/3Space-C_API/blob/main/api/com/managed_com.c) can be utilized to decrease the work required to create a custom com class. This structure has multiple default function definitions that can be used generically for most interfaces, as well as a struct that acts as a decorator/wrapper around any given com class to add TSS_BUFFERED_WRITES and !TSS_MINIMAL_SENSOR support. With that considered, the only fully required custom implemented functions are:
* open
* close
* set_timeout
* get_timeout
* read
* write

**Note:** reenumerate also may be required if you want to programmatically restart the sensor and you are using an interface that requires it.

The following is pseudocode for implementing a com class using the `TSS_Managed_Com_class`. For a full functional example, check out our [serial_com_class.c](https://github.com/YostLabs/3Space-C_API/blob/main/communication/serial/serial_com_class.c) and [serial.h](https://github.com/YostLabs/3Space-C_API/blob/main/communication/include/tss/com/serial.h).