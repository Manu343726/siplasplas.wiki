[The second signature of `add_custom_command()`](https://cmake.org/cmake/help/v3.2/command/add_custom_command.html#build-events) provides a simple way to run tasks interleaved between different compilation phases. For example, you can define a post-build command to place together all your dll dependencies, so these are found at runtime (Check [`deftargets.cmake`](https://github.com/GueimUCM/siplasplas/blob/master/cmake/deftargets.cmake) file, it already has a function to do that automatically for a given target).

But as the documentation says, `PRE_BUILD` build events are only supported by Visual Studio generators, else are considered as `PRE_LINK`. Hopefully there's a workaround:

### The workaround

It's simple: Create a dummy custom target, make your target depend on it (so *it should be run before your target**), and then attach a POST_BUILD custom command with your pre-build task to the dummy target. Like this:

``` cmake
add_custom_target(dummy_prebuild_target)         # Create dummy target that does nothing
add_dependencies(MyTarget dummy_prebuild_target) # Make your target depend on it
add_custom_command(TARGET dummy_prebuild_target POST_BUILD # Add your command
    COMMAND ...
)
```