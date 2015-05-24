Using gdb/Valgrind
======

All Printipi machines can be built to target any gcc or clang-supported platform (without electrical I/O) via `make [...] PLATFORM=generic`. This is extremely useful for testing, as it lets you run the Printipi binary on your PC and debug any issues using standard tools like `gdb` or `valgrind`.

**Example:**
```sh
printipi/src$ make PLATFORM=generic
printipi/src$ cd ../build
printipi/build$ gdb ./printipi
```

Automated testsuite
======

Additionally, Printipi ships with an automated testsuite that verifies and diagnoses the behavior of the motion algorithms, gcode parsing, etc. This can be useful when programming support for a new motion system. To use the testsuite, compile with `make ENABLE_TESTS=1` and then run the binary with `./printip --do-tests`. You will likely wish to compile with the `PLATFORM=generic` flag in order to run the tests on your development PC instead of the printer hardware, and unless you build for release, the tests will take a *long* time to run.

**Example:**
```sh
printipi/src$ make release ENABLE_TESTS=1 PLATFORM=generic
printipi/src$ cd ../build
printipi/build$ ./printipi --do-tests
```