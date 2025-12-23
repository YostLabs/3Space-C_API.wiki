**Communication Classes (Com Classes)** are structures that define the standardized interface that allow the Sensor API to work across various different transport protocols (serial, USB, I2C, SPI, ...) and hardware. Before you can start using the Sensor API, there must first be a `TSS_Com_Class` that can be used to connect and communicate with a sensor. The main repository contains some already implemented **Com Classes** in the [communication folder](https://github.com/YostLabs/3Space-C_API/tree/main/communication).

**Note:** At the time of writing, most default com classes for desktop platforms are still in the works. If you are working on a desktop platform and there is not currently a com class available, and you do not want to implement your own, contact us at techsupport@yostlabs.com to see if we can accelerate a specific platform's com class creation. Alternatively, check out the cross platform [Python API](https://github.com/YostLabs/3SpacePythonPackage) for desktop use.

# Com Class Structure
A com class is an instance of a `struct TSS_Com_Class` as defined in [com_class.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/com/com_class.h). This is primarily a set of function pointers as defined in a `struct TSS_Com_Class_API` object, and some additional information for the com class, such as if it _reenumerates_ when resetting. The functions for a `TSS_Com_Class` all take a pointer to the com class object itself. It is expected that a new com class type is a struct with the `struct TSS_Com_Class` as the first member to allow casting the `struct TSS_Com_Class*` to your type to access properties specific to that com class type.

Here are all the functions for a com class that are available.

**Connection Management:**
| Name | Conditions | Description |
|------|------------|-------------|
| open | Required | Initializes the communication port. |
| close | Required | Deinitializes the communication port. |
| auto_detect | optional | Enumerate over available ports passing them to a callback to handle. |
| reenumerate | *optional | Similar to auto_detect, but re-initializes the com object in-place.<br>* If your device reenumerates (such as a serial connection when switching between bootloader and firmware mode) this must be implemented to allow proper reconnect behavior. |

**Output Stream:**
| Name | Conditions | Description |
|------|------------|-------------|
| write | Required | Outputs data |
| begin_write | TSS_BUFFERED_WRITES=1<br>(default=1) | Do any initialization to prepare for buffering data with **write** instead of immediately outputting. |
| end_write | TSS_BUFFERED_WRITES=1<br>(default=1) | Finalize the current buffered write. Send the buffered data out over the communication interface. |

**Input Stream:**
| Name | Conditions | Description |
|------|------------|-------------|
| read | Required | Reads up to specified number of bytes. Returns number of bytes read. |
| read_until | Required | Reads up to (and including) a specified value. Returns number of bytes read. |
| set_timeout | Required | Sets a timeout in milliseconds that any input stream function will return after.<br>**Note:** A timeout of 0 is considered not blocking rather than an indefinite block. |
| get_timeout | Required | Returns the currently set timeout. |
| clear_immediate | Required | Clear all data from the input stream. |
| clear_timeout | Required | Continuously clear all data from the input_stream until either the specified timeout is exceeded between individual clears, or the total time has elapsed the com classes currently set timeout. |
| peek | TSS_MINIMAL_SENSOR=0<br>(default=0) | Reads out, but does not remove from the com classes buffer, a specified number of bytes. Returns the number of bytes peeked. |
| peek_until | TSS_MINIMAL_SENSOR=0<br>(default=0) | Reads up to (and including) a specified value, but does not remove from the com classes buffer. Returns number of bytes peeked. |
| peek_capacity | TSS_MINIMAL_SENSOR=0<br>(default=0) | Returns the maximum peek length (input buffer size) of the com class. |
| length | TSS_MINIMAL_SENSOR=0<br>(default=0) | Returns the current number of bytes available to be read out. |

# Creating A Com Class
There are two main ways to create a com class. One is to implement all of the functions yourself, and the other is to take advantage of the **Managed Com Class** provided by the API. While a full custom implementation can be fully optimized for your use case, the **Managed Com Class** is significantly less work to implement and will work for the majority of cases.

To store the necessary information alongside your com class, create a struct for your custom com class with a `struct TSS_Com_Class` as the first element in the struct. This allows casting the `struct TSS_Com_Class *` that is passed with each function to your custom type to access its data.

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
```C
#include "tss/com/managed_com.h"
#include "tss/errors.h"
#include "tss/sys/time.h"


struct MyCustomComClass {
    //If including struct TSS_Managed_Com_Class it must be first
    struct TSS_Managed_Com_Class base;

    //This is the com class that we are wrapping with the managed com class
    struct TSS_Com_Class my_com;

    //Custom fields
    int port;
    uint32_t timeout_ms;

    //Required buffer for TSS_MINIMAL_SENSOR=0
    //Must have a size that is a power of 2
    uint8_t read_buffer[4096];

    //Required buffer for TSS_BUFFERED_WRITES=1
    uint8_t write_buffer[512];
};

//Prototypes for the custom defined com class functions
static int open(struct TSS_Com_Class *com);
static int close(struct TSS_Com_Class *com);

static int read(struct TSS_Com_Class *com, size_t num_bytes, uint8_t *out);
static int write(struct TSS_Com_Class *com, const uint8_t *bytes, size_t len);

static void set_timeout(struct TSS_Com_Class *com, uint32_t timeout_ms);
static uint32_t get_timeout(struct TSS_Com_Class *com);

const static struct TSS_Com_Class_API k_custom_com_api = {
    .open = open,
    .close = close,

    .in = {
        .read = read,
        .read_until = tssManagedComBaseReadUntil,

        .set_timeout = set_timeout,
        .get_timeout = get_timeout,

        .clear_immediate = tssManagedComBaseClear,
        .clear_timeout = tssManagedComBaseClearTimeout
    },
    .out = {
        .write = write
    },
};

void create_my_custom_com_class(uint8_t port, struct MyCustomComClass *out)
{
    *out = (struct MyCustomComClass) {
        .port = port,
        .my_com = (struct TSS_Com_Class) {
            .api = &k_custom_com_api,
            .reenumerates = false,
        },
    };

    //Wrap it in the default functions
    tssCreateManagedCom(&out->my_com, (struct TSS_Com_Class*)out, out->read_buffer, 
        sizeof(out->read_buffer), out->write_buffer, sizeof(out->write_buffer), &out->base);
}

static int open(struct TSS_Com_Class *com)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    // TODO: Open the communication port with appropriate settings
    // Example: int result = com_open(self->port, 115200, &self->port);
    // Example: configBufferSize(self->port, 4096, 64);
    return 0;
}

static int close(struct TSS_Com_Class *com)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    // TODO: Close the communication port
    // Example: com_close(self->port);
    return 0;
}

static int read(struct TSS_Com_Class *com, size_t num_bytes, uint8_t *out)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    // TODO: Read bytes from the communication port
    int num_read = 0;
    // Example: num_read = com_read(self->port, (char*)out, num_bytes);
    return num_read;
}

static int write(struct TSS_Com_Class *com, const uint8_t *bytes, size_t len)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    // TODO: Send bytes to the communication port
    return 0;
}

static void set_timeout(struct TSS_Com_Class *com, uint32_t timeout_ms)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    self->timeout_ms = timeout_ms;
}

static uint32_t get_timeout(struct TSS_Com_Class *com)
{
    struct MyCustomComClass *self = (struct MyCustomComClass *)com;
    return self->timeout_ms;
}

int main() {
    struct MyCustomComClass my_custom_com;
    struct TSS_Com_Class *com_class;

    create_my_custom_com_class(1, &my_custom_com);
    
    // Need to frequently cast to the base class to use the API, easier to store
    //then to cast every time.
    com_class = (struct TSS_Com_Class *)&my_custom_com;
    
    // Use com_class to communicate with the device
    tss_com_open(com_class);
    tss_com_close(com_class);

    return 0;
}
```

Alternatively, if you do not wish to include the `struct TSS_Managed_Com_Class` in your custom com class, and would instead prefer to wrap it at run time, that can be done with small modifications like so:
```C
...
struct MyCustomComClass {
    //This must be first to allow casting
    struct TSS_Com_Class my_com;
    ...
};

...

void create_my_custom_com_class(uint8_t port, struct MyCustomComClass *out)
{
    *out = (struct MyCustomComClass) {
        .port = port,
        .my_com = (struct TSS_Com_Class) {
            .api = &k_custom_com_api,
            .reenumerates = false,
        },
    };

    //Note: The tssCreateManagedCom has been removed since it is no longer part of the com class directly.
}

...

int main() {
    struct MyCustomComClass my_custom_com;
    struct TSS_Managed_Com_Class managed_com;
    struct TSS_Com_Class *com_class;

    create_my_custom_com_class(1, &my_custom_com);
    
    //Note: This function call is different from the original that was in create_my_custom_com_class
    tssCreateManagedComDynamic((struct TSS_Com_Class*)&my_custom_com, 
        my_custom_com.read_buffer, sizeof(my_custom_com.read_buffer), 
        my_custom_com.write_buffer, sizeof(my_custom_com.write_buffer), 
        &managed_com);

    //Storing reference to the wrapping managed_com, not the original com class
    com_class = (struct TSS_Com_Class *)&managed_com;

    // Use com_class to communicate with the device
    tss_com_open(com_class);
    tss_com_close(com_class);

    return 0;
}
```
The main things to note are the removal of the `struct TSS_Managed_Com_Class` from `struct MyCustomComClass`, the removal of `tssCreateManagedCom` from `create_my_custom_com_class` and the addition of `managed_com` and `tssCreateManagedComDynamic` in `main`.

## Function Documentation
All functions take a pointer to the **com class** that can be cast to its custom type as long as the custom type has `struct TSS_Com_Class` as the first element in the struct. For example implementations of these functions, check out the existing com classes in the [communication folder](https://github.com/YostLabs/3Space-C_API/tree/main/communication). The information presented here is also present in the doc strings located in [com_class.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/com/com_class.h).

### open
**Signature:** `int open(struct TSS_Com_Class *com)`\
**Description:** Opens/Initializes the communication object. If the communication object is already open, return success.\
**Returns:** 0 on success, non-zero on error.

### close
**Signature:** `int close(struct TSS_Com_Class *com)`\
**Description:** Closes/Deinitializes the communication object, freeing any used resources. If the communication object is already closed, return success.\
**Returns:** 0 on success, non-zero on error.

### auto_detect
**Signature:** `int auto_detect(struct TSS_Com_Class *out, TssComAutoDetectCallback cb, void *detect_data)`\
**Description:** Auto-detects devices and calls the provided callback for each detected device.

**Params:**
* **out** Where to store the detected com class when the TssComAutoDetectCallback reports success.
* **cb** A `TssComAutoDetectCallback` function to be called for each detected device. If NULL, return TSS_AUTO_DETECT_SUCCESS for the first detected device.
* **detect_data** User data to be passed to the callback function.

**Returns:**
* **TSS_AUTO_DETECT_SUCCESS** Device found and stopping enumeration.
* **TSS_AUTO_DETECT_STOP** Stopped enumeration without finding a device.
* **TSS_AUTO_DETECT_DONE** Enumerated through all devices without **cb** returning **TSS_AUTO_DETECT_SUCCESS** or **TSS_AUTO_DETECT_STOP.**

**Note:** This function is not required to be implemented, it is for convenience. If implementing reenumerate, this function can typically fill that role or help.

**Example:**
```C
int auto_detect(struct TSS_Com_Class *out, TssComAutoDetectCallback cb, void *detect_data)
{
    struct MyCustomComClass *storage = (struct MyCustomComClass*)out;
    int available_ports[10];
    int num_ports = get_ports(available_ports, 10);
    int result = TSS_AUTO_DETECT_CONTINUE;
    for(int i = 0; i < num_ports && result == TSS_AUTO_DETECT_CONTINUE; i++) {
        int port = available_ports[i];
        create_my_custom_com_class(port, storage);
        if(cb == NULL) {
            result = TSS_AUTO_DETECT_SUCCESS;
        }
        else {
            result = cb((struct TSS_Com_Class*)storage, detect_data);
        }
    }
    
    if(result == TSS_AUTO_DETECT_CONTINUE) {
        //Iterated through all of the ports without the cb indicating to stop.
        return TSS_AUTO_DETECT_DONE;
    }
    return result;
}
```

### reenumerate
**Signature:** `int reenumerate(struct TSS_Com_Class *com, TssComAutoDetectCallback cb, void *detect_data)`\
**Description:** Rediscovers the communication object based on the callback and detect_data provided.

**Params:**
* **com** The communication object to reenumerate.
* **cb** A TssComAutoDetectCallback function to be called for each detected device.
* **detect_data** User data to be passed to the callback function.

**Returns:**
* **TSS_AUTO_DETECT_SUCCESS** Device found and stopping enumeration.
* **TSS_AUTO_DETECT_STOP** Stopped enumeration without finding the device.
* **TSS_AUTO_DETECT_DONE** Enumerated through all devices without finding the device or stopping.

**Note:** This function is only required to be implemented if reenumerates in TSS_Com_Class is set to true.

This function is very similar to auto_detect, and can often be implemented by just calling auto_detect. It is not required for reenumerate to succeed if **cb** is NULL. This function may differ from auto_detect either due to optimization around the known intent to reenumerate, or being able to find the new device from the communication object information alone and being able to ignore the provided **cb**.

**Warning:** For both auto_detect and reenumerate, be careful if creating callbacks for Yost Labs provided implementations. To avoid dynamic memory allocation, we internally use the provided **com/out** pointer as the storage location for each com class created and then passed to the callback function. This means that actions such as saving off pointers passed to the callback function, or expecting no change to those pointers, will produce undesired results.

### write
**Signature:** `int write(struct TSS_Com_Class *com, const uint8_t *bytes, size_t len)`\
**Description:** Writes the supplied data out.

**Params:**
* **com** This com object.
* **bytes** Data to send.
* **len** Number of bytes located at **bytes** to send.

**Returns:** 0 on success, non-zero on error.

**Note:** If TSS_BUFFERED_WRITES=1, and the implementing object is not being/intended to be wrapped by a TSS_Managed_Com_Class, this should instead save off the supplied data in preparation of being sent out, rather then instantly sending.

### begin_write
**Signature:** `int begin_write(struct TSS_Com_Class *com)`\
**Description:** Perform any initialization required when preparing to send data. Such as resetting buffer indices.\
**Returns:** 0 on success, non-zero on error.\
**Note:** Only required if TSS_BUFFERED_WRITES=1

### end_write
**Signature:** `int end_write(struct TSS_Com_Class *com)`\
**Description:** Finalize a write by sending out any data written via write between begin_write and end_write.\
**Returns:** 0 on success, non-zero on error.\
**Note:** Only required if TSS_BUFFERED_WRITES=1

### read
**Signature:** `int read(struct TSS_Com_Class *com, size_t num_bytes, uint8_t *out)`\
**Description:** Reads up to the specified number of bytes.

**Params:**
* **com** This com object.
* **num_bytes** The number of bytes to read.
* **out** The location to store the read data.

**Returns:** The number of bytes read or negative error code.

**Note:** This is a blocking call. The timeout set via **set_timeout** determines how long to attempt to read.

### read_until
**Signature:** `int read_until(struct TSS_Com_Class *com, uint8_t value, uint8_t *out, size_t size)`\
**Description:** Reads up to, and including, the specified value.

**Params:**
* **com** This com object.
* **value** The value to read until.
* **out** The location to store the read data.
* **size** The maximum length of data to read into **out**

**Returns:** The number of bytes read or negative error code.

**Note:** This is a blocking call. The timeout set via **set_timeout** determines how long to attempt to read.

### set_timeout
**Signature:** `void set_timeout(struct TSS_Com_Class *com, uint32_t timeout)`\
**Description:** Sets the timeout used by the read, peek, and clear functions.

**Params:**
* **com** This com object.
* **timeout** The new timeout in milliseconds.

**Note:** A value of 0 indicates to not block for data, rather than an indefinite block.

### get_timeout
**Signature:** `uint32_t get_timeout(struct TSS_Com_Class *com)`\
**Description:** Retrieve the current timeout used by read, peek, and clear functions.\
**Returns:** The current timeout in milliseconds.

### clear_immediate
**Signature:** `void clear_immediate(struct TSS_Com_Class *com)`\
**Description:** Immediately clear all data available to read.

### clear_timeout
**Signature:** `void clear_timeout(struct TSS_Com_Class *com, uint32_t timeout)`\
**Description:** Clears data until either there is no available data for at least the supplied **timeout** or the total time spent clearing exceeds the timeout set via **set_timeout**.

**Params:**
* **com** This com object.
* **timeout** The amount of time, in milliseconds, the buffer must remain clear before returning.

**Warning:** This function will block for at least the supplied **timeout**, and may block up to the time set via **set_timeout**

### peek
**Signature:** `int peek(struct TSS_Com_Class *com, size_t start, size_t num_bytes, uint8_t *out)`\
**Description:** Peeks up to the specified number of bytes without modifying the buffer.

**Params:**
* **com** This com object.
* **start** Will start the peek this many bytes into the read buffer.
* **num_bytes** The number of bytes to peek.
* **out** The location to store the peek data.

**Returns:**
* On success, the number of bytes peeked.
* On error, a negative error code.
  * TSS_ERR_INSUFFICIENT_BUFFER if not enough internal buffer space to peek the requested amount.

**Note:** This is a blocking call. The timeout set via **set_timeout** determines how long to attempt to peek.

### peek_until
**Signature:** `int peek_until(struct TSS_Com_Class *com, size_t start, uint8_t value, uint8_t *out, size_t size)`\
**Description:** Peeks up to, and including, the specified value, without modifying the buffer.

**Params:**
* **com** This com object.
* **start** Will start the peek this many bytes into the read buffer.
* **value** The value to peek until.
* **out** The location to store the peek data.
* **size** The maximum length of data to peek into out

**Returns:**
* On success, the number of bytes peeked.
* On error, a negative error code.
  * TSS_ERR_INSUFFICIENT_BUFFER if not enough internal buffer space to peek the requested amount.

### peek_capacity
**Signature:** `size_t peek_capacity(struct TSS_Com_Class *com)`\
**Description:** Returns the buffer size/maximum amount of data that can be peeked\ 
**Returns:** Max peek length.

The max peek size is determined by the user and the available buffer space allocated. Peeking is used to validate command responses before consuming the actual response from the input stream. Therefore, to successfully process a command response, the entire response must fit into the peek buffer. Here are our suggested buffer sizes:
| Size (bytes) | Reason |
|--------------|--------|
| 64 | Any lower then this and it becomes common for commands to fail to process. This size may still fail for certain commands, especially when streaming multiple commands. |
| 256 | A good budget size that will work for most commands. |
| 1024 | Allows performing file streaming. |
| >=4096 | Guarantees the largest possible response can fit. The largest response is from the File IO ReadBytes command, and can return up to 4096 bytes. However, the actual amount returned is requested in that commands call, so it is still possible to use that command even with a smaller buffer, just not if requesting 4096 bytes. |

### length
**Signature:** `size_t length(struct TSS_Com_Class *com)`\
**Description:** Returns the current amount of available data to read.\
**Returns:** Current available data length.

**Note:** This must be able to update without other functions being called, as the API will frequently check the length of available data before deciding to do any processing. Therefore, it is a common pattern for the **length** function to first read as much data as it can into an internal buffer, and then return the amount of data available. This is not required if you are already asynchronously reading in data and have access to the amount available, such as if your communication stack runs in a separate thread, or via interrupts on an embedded processor.
