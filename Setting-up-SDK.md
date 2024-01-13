# Running C Code on the Raspberry Pi Pico

To run C code on the Raspberry Pi Pico, you'll need to set up the Raspberry Pi Pico SDK and configure your development environment correctly. Follow these steps:

## Install the Raspberry Pi Pico SDK (WSL/Linux only)

- Ensure the Raspberry Pi Pico SDK is installed on your development machine.
- SDK installation instructions and downloads can be found on the [Raspberry Pi Pico SDK GitHub page](https://github.com/raspberrypi/pico-sdk).

### Steps

1. Install CMake (at least version 3.13), and GCC cross compiler
    ```sudo apt install cmake gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib```

2. Set up your project to point to use the Raspberry Pi Pico SDK (**with automatic download from GitHub**)

> NB: This has been done. `CMakeLists.txt` and `pico_sdk_import.cmake` have already been created in our repo. Continue from step 3.

    1. Copy [pico_sdk_import.cmake](https://github.com/raspberrypi/pico-sdk/blob/master/external/pico_sdk_import.cmake) from the SDK into your project directory
    2. Setup a CMakeLists.txt like:
    ```
    cmake_minimum_required(VERSION 3.13)

    # initialize pico-sdk from GIT
    # (note this can come from environment, CMake cache etc)
    set(PICO_SDK_FETCH_FROM_GIT on)

    # pico_sdk_import.cmake is a single file copied from this SDK
    # note: this must happen before project()
    include(pico_sdk_import.cmake)

    project(my_project)

    # initialize the Raspberry Pi Pico SDK
    pico_sdk_init()

    # rest of your project
    ````

3. Write your code then add the following to your `CMakeLists.txt`:
    ```
    # rest of your project
    add_executable(your_project_name
        source_file.c
        # Add more source files here if needed
    )

    # Add pico_stdlib library which aggregates commonly used features
    target_link_libraries(your_project_name pico_stdlib) # add any dependencies here

    # create map/bin/hex/uf2 file in addition to ELF.
    pico_add_extra_outputs(your_project_name)
    ```

4. Setup a CMake build directory. For example, if not using an IDE

    ```
    $ mkdir build
    $ cd build
    $ cmake ..
    ```
    When building for a board other than the Raspberry Pi Pico, you should pass -DPICO_BOARD=board_name to the cmake command above, e.g. cmake -DPICO_BOARD=pico_w .. to configure the SDK and build options accordingly for that particular board.

5. Make your target from the build directory you created
    ```make your_project_name```

6. `hello_world.elf` can be loaded via a debugger. `hello_world.uf2` can be run via drag and drop.


## Build Your Project

For the first time only:
```
mkdir build
cd build
cmake ..
```

Then
```
make 
```
or 
```
make your_project_name
```
