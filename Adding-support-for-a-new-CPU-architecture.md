To get Printipi running on another platform besides the Raspberry Pi, there are only 2 things you need to do:

1. Add a folder under src/platforms for your platform (e.g. `src/platforms/arduino` if you aim to add Arduino support).
2. Implement `src/platforms/<platform>/primitiveiopin.h`. This interface is documented in `src/platforms/generic/primitiveiopin.h` and an example implementation can be found in `src/platforms/rpi/primitiveiopin.h`.

That's all you need. Now you can create a new machine in `src/machines/<platform>` (make sure `<platform>` matches the same folder name you added to `src/platforms/`) and compile it with `make MACHINE=<platform>/<machinename>.h`.
The Printipi build system will automatically detect the files you added to `src/platforms/<platform>` and will use those in place of the generic implementations, so there's no need to edit any other files.

If you're looking to extract some platform-specific performance boosts, there are a variety of other interfaces you can implement under your `src/platforms/<platform>`. These include `hardwarescheduler.h`, which you can implement to use (e.g.) interrupts instead of cpu busy-waiting for I/O servicing routines. You may also implement `chronoclock.h` to read a system clock without context-switching into a Linux kernel (only relevant on Linux systems or if your compiler doesn't support `std::chrono::*` for your platform).