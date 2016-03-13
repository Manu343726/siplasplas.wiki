[The second signature of `add_custom_command()`](https://cmake.org/cmake/help/v3.2/command/add_custom_command.html#build-events) provides a simple way to run tasks interleaved between different compilation phases. For example, you can define a post-build command to place together all your dll dependencies, so these are found at runtime (Check [`deftargets.cmake`](https://github.com/GueimUCM/siplasplas/blob/master/cmake/deftargets.cmake) file, it already has a function to do that automatically for a given target).

But as the documentation says, `PRE_BUILD` build events are only supported by Visual Studio generators, else are considered as `PRE_LINK`. Hopefully there's a workaround:

### The workaround

It's simple: Create a dummy custom target, make your target depend on it (so **it should be run before your target**), and then attach a POST_BUILD custom command with your pre-build task to the dummy target. Like this:

``` cmake
# Create dummy target that does nothing
add_custom_target(dummy_prebuild_target)
# Make your target depend on it
add_dependencies(MyTarget dummy_prebuild_target)

# Add your command
add_custom_command(
    TARGET dummy_prebuild_target POST_BUILD
    COMMAND ...
)
```

This trick is used by several scripts along the library. For example, the reflection engine uses a pre-build command to run the reflection parser before compiling targets using the engine.

Could it be generalized into a function? Let's see:

``` cmake
function(add_prebuild_command)
    cmake_parse_arguments(PREBUILD_COMMAND
        ""
        "TARGET"
        ""
        ${ARGN}
    )

    if(NOT PREBUILD_COMMAND_TARGET)
        message(FATAL_ERROR "No target given")
    endif()
    
    add_custom_target(${PREBUILD_COMMAND_TARGET}_prebuild)
    add_dependencies(
        ${PREBUILD_COMMAND_TARGET} 
        ${PREBUILD_COMMAND_TARGET}_prebuild
    )
    add_custom_command(
        TARGET ${PREBUILD_COMMAND_TARGET}_prebuild POST_BUILD
        ${PREBUILD_COMMAND_UNPARSED_ARGUMENTS}
    )
endfunction()
```

Use it as follows (Note it has the same interface as `add_cuistom_command()`:

``` cmake
add_prebuild_command(TARGET MyTarget
    COMMAND ...
    COMMENT "Running my custom pre-build command"
)
```