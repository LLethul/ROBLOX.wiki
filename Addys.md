# This section is about finding the roblox addresses.

## **Print**
This is the easiest to get.
XRefs: "Video recording started", "Video recording stopped"

EyeStep example:
```cpp
int print_call = EyeStep::util::nextCall(EyeStep::scanner::scan_xrefs("Video recording stopped")[0], false, false);
uintptr_t print_address = base + EyeStep::util::raslr(print_call - 0x400000);
```