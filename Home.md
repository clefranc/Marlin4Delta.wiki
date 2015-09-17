Still a work in progress...
# Welcome to the Marlin4Delta wiki!

### Introduction
This fork is intended (humbly) to help delta 3D printer users to achieve better performance and quality during their prints.

### Goals
* Give the users a way to calibrate their delta for more dimensional accuracy prints.
* Be able to increase the DELTA_SEGMENTS_PER_SECOND to near 200 (or above). This settings is very important to print smooth curves. Every moves in a delta is converted to small segments, caused by the kinematics of the printer. The higher the number of segments in your prints, the better it's looks.
* Have hotends offset properly implemented after homing.

#### Calibrating your delta
I'm not going to give you in depth details in calibrating your delta. The guildelines are:

* Calibrate steps/mm for XYZ motor
* Calibrate the endstops
* ...


There is already very good web resources for that:

http://minow.blogspot.ro/

...more to come.

#### Increase segments per second
##### Arduino IDE
Without any optimization, the compiler's goal (in our case Arduino IDE) is to reduce the cost of compilation and to make debugging produce the expected results. The default level optimization flag is set to -Os: optimized for space usage (code and data) of resulting program. Fortunately, this isn't a problem for modern controllers board, so we can boost the optimization to its maximum.

In your Arduino IDE folder, look for the `platform.txt` file, usually located in `C:\Program Files (x86)\Arduino\hardware\arduino\avr`. Modify these line for full optimization. Decrease to `-O2` or less if you're experiencing problem.

```cpp
compiler.c.flags=-c -g -O3 {compiler.warning_flags} -std=gnu11 -ffunction-sections -fdata-sections -MMD
compiler.c.elf.flags={compiler.warning_flags} -O3 -Wl,--gc-sections
compiler.cpp.flags=-c -g -O3 {compiler.warning_flags} -std=gnu++11 -fno-exceptions -ffunction-sections -fdata-sections -fno-threadsafe-statics -MMD
```
Updating to the latest Arduino IDE is not a luxury either.
##### LCD updates
This one is really insidious. It affects mostly any graphic LCD (can still apply to character based LCD). Each time the status screen is updated with info, it takes too much resources and make the board processor stall, creating stuttering.

The most effective solution is to deactivate the LCD completely, but it leaves printing with host only.

I've added a new `#define`in `Configuration_adv.cfg`, namely `LCD_NO_RETURN_TO_STATUS`. What it does is not return to the status screen automatically. You can go to the menu system, and leave it there, there will be no more LCD updates.

You can also increase the value of `LCD_UPDATE_INTERVAL`, located in `ultralcd.h`, for diminishing the number of update.
#### Hotend offsetting