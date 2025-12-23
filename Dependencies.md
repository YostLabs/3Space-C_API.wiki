The C API for Yost Labs V3 sensors has minimal dependencies to operate. However, it does utilize some standard library functions, rely on [communication classes](https://github.com/YostLabs/3Space-C_API/wiki/Communication-Class) that are platform specific, and platform specific timing functionality as well.

# Standard Library
Required standard library functionality is included via the [stdinc.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/sys/stdinc.h) header file. As long as `TSS_STDC_AVAILABLE` in [config.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/sys/config.h) is set to `1` the project will attempt to build using the standard library available functions. 

If building without the standard library, set `TSS_STDC_AVAILABLE=0` in the config file. Upon doing so, you may need to supply some of your own definitions for the missing functions standard library functions. [stdinc.c](https://github.com/YostLabs/3Space-C_API/blob/main/api/sys/stdinc.c) contains some of the required functions already generically defined.

**Note:** We plan to add more generic definitions so simply setting the config flag is all that is needed.

# Time
The API requires access to high performance timing functions that are not generic between operating systems/devices. The file [time.c](https://github.com/YostLabs/3Space-C_API/blob/main/api/sys/time.c) contains default definitions for Windows timing functions. If working on a separate OS, or an embedded device, function pointers will need to be provided for getting the time and setting the time.

**Note:** Default timing functions for other operating systems are planned.

Timing information/control is located in [sys/time.h](https://github.com/YostLabs/3Space-C_API/blob/main/include/tss/sys/time.h).

There is a typedef used for timing called `tss_time_t` which is the return type of `tssTimeGet` and the input parameter type of `tssTimeDiff`. By default, this is a `uint64_t`, but it can be changed to whatever type is desired as long as the `tssTimeGet` and `tssTimeDiff` functions are properly implemented.

Required Functions:
| Name | Signature | Description |
|------|-----------|-------------|
| tssTimeGet | `tss_time_t tssTimeGet(void)` | Returns a time object representing the time at which the function was called. The implementer is free to change the typedef of `tss_time_t` to whatever type is desired |
| tssTimeDiff | `uint32_t tssTimeDiff(tss_time_t start_time)` | Takes a time object and returns the difference between the current time and the supplied time in milliseconds. As long as this function returns the time difference in milliseconds, the actual type and format of `tss_time_t` is irrelevant |

Once the functions are defined, to set the function pointers, include `sys/time.h` and call `tssTimeSetFunctions(get_func, diff_func);`. This should be done before calling any other API functions to ensure operation of anything that requires access to the timing functions.
