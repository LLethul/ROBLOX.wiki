# This section is about finding the roblox addresses.
This may not be true, so please make a pull request to update it.

Example dumper: https://github.com/LLethul/ExampleDumper

## **Print**
This is the easiest to get.
XRefs: "Video recording started", "Video recording stopped";

EyeStep example:
```cpp
int print_call = EyeStep::util::nextCall(EyeStep::scanner::scan_xrefs("Video recording stopped")[0], false, false);
uintptr_t print_address = base + EyeStep::util::raslr(print_call - 0x400000);
```

## **LuaVM::load**
This is a little more difficult.
XRefs: "oldResult, moduleRef  = ...";

EyeStep example:
```cpp
int lvm_call_maybe = EyeStep::util::nextCall(EyeStep::scanner::scan_xrefs("oldResult, moduleRef  = ...")[0], false, false);
uintptr_t lvm_addy = base + EyeStep::util::raslr(lvm_call_maybe - 0x400000);
```

## **task.defer**
This is difficult too.
XRefs: "Maximum re-entrancy depth (%i) exceeded calling task.defer"

EyeStep example:
```cpp
int tdefer_maybe = EyeStep::util::nextCall(EyeStep::scanner::scan_xrefs("Maximum re-entrancy depth (\%i) exceeded calling task.defer")[0], false, false);
uintptr_t tdefer_addy = base + EyeStep::util::raslr(tdefer_maybe - 0x400000);
```