## First: Add project name to `CMakeLists.txt`

Write your code, then add the following to your `CMakeLists.txt` (Change `your_project_name`, `source_file.c`, etc. as required):
    
```
    # rest of your commands here..

    add_executable(your_project_name
        source_file.c
        # Add more source files here if needed
    )

    # Add pico_stdlib library which aggregates commonly used features
    target_link_libraries(your_project_name pico_stdlib) # add any dependencies here

    # create map/bin/hex/uf2 file in addition to ELF.
    pico_add_extra_outputs(your_project_name)
```


## Second: Build Your Project

For the first time only:
```
mkdir build
cd build
cmake ..
```

> When building for a board other than the Raspberry Pi Pico, you should pass -DPICO_BOARD=board_name to the cmake command above, e.g. cmake -DPICO_BOARD=pico_w .. to configure the SDK and build options accordingly for that particular board.

Then
```
make 
```
or 
```
make your_project_name
```
