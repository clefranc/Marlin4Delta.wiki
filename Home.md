# Welcome to the Marlin4Delta wiki!

### Introduction
This fork is intended (humbly) to help delta 3D printer users to achieve better performance during their prints.



### Goals
* Give the users a way to calibrate their delta for more dimensional accuracy prints.
* Be able to increase the DELTA SEGMENTS PER SECOND to near 200 (or above). This settings is very important to print smooth curves. Every moves in a delta is converted to small segments, caused by the kinematics of the printer. The higher the number of segments in your prints, the better it's looks.

### First recommendation
Without any optimization, the compiler's goal (in our case Arduino IDE) is to reduce the cost of compilation and to make debugging produce the expected results. The default level optimization flag is set to -Os: optimized for space usage (code and data) of resulting program. Fortunately, this isn't a problem for modern controllers, so we can boost the optimization to its maximum.

In your Arduino IDE folder, look for the `platform.txt` file, usually located in `C:\Program Files (x86)\Arduino\hardware\arduino\avr`. Modify these line for full optimization. Decrease to `-O2` or less if you experiencing problem.

```cpp
compiler.c.flags=-c -g -O3 {compiler.warning_flags} -std=gnu11 -ffunction-sections -fdata-sections -MMD
compiler.c.elf.flags={compiler.warning_flags} -O3 -Wl,--gc-sections
compiler.cpp.flags=-c -g -O3 {compiler.warning_flags} -std=gnu++11 -fno-exceptions -ffunction-sections -fdata-sections -fno-threadsafe-statics -MMD
```
Updating to the latest Arduino IDE is not a luxury.