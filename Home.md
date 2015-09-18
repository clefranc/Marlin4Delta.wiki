Still a work in progress...
# Welcome to the Marlin4Delta wiki!

### Introduction
This fork is intended (humbly) to help delta 3D printer users to achieve better performance and quality during their prints.

### Goals
* Give the users a way to calibrate their delta for more dimensional accuracy prints.
* Be able to increase the DELTA_SEGMENTS_PER_SECOND to near 200 (or above). This settings is very important to print smooth curves. Every moves in a delta is converted to small segments, caused by the kinematics of the printer. The higher the number of segments in your prints, the better it's looks.
* Have hotends offset properly implemented after homing.

#### Calibrating your delta
The M665 command have been updated/upgraded using the following parameters:
```
M665 - Set delta configurations: A|B|C<diagonal rod tower a|b|c> D|E|F<radius tower a|b|c> G<tower a angle> H<tower b angle> S<segments per second>
A = diagonal rod tower A
B = diagonal rod tower B
C = diagonal rod tower C
D = radius tower A
E = radius tower B
F = radius tower C
G = tower A angle
H = tower B angle
S = segments per second
```
The new M665 parameters can be used to calibrate your delta. Don't forget to home your printer after each modification.

I'm not going to give you in depth details in delta calibration. Your printer should be in an operational state before using these guidelines. The following should already been defined with accuracy:
* Functional endstops 
* Steps/mm for XYZ motors calibrated
* `MANUAL_Z_HOME_POS`, `DELTA_DIAGONAL_ROD` and `DELTA_RADIUS` adjusted

The logical steps for fine tuning dimensions of your print can then be followed as:
* Calibrate the endstops (**VERY IMPORTANT**)
* Level the bed manually (don't use G29 yet)
* Print this [calibration object](http://www.thingiverse.com/thing:776346)
* Write down the printed dimension
* Calculate new delta parameters
* Re-print the calibration tool and validate

There is already very good web resources for calibrating the endstops.

...to be completed...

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