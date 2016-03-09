*Adapted from [By Tech](http://www.by.com.es/) internal development wiki. Thank God we have pandoc so translating from mediawiki was not a pain in the ass...*

## CMake scripting language syntax

Check [this tutorial](https://cmake.org/Wiki/CMake/Language_Syntax "wikilink")

Key concepts:

 - CMake processes strings/variables first splitting them using space as delimiter, performing variable substitution, and finally storing the result expressions as a list. So **always quote strings if you want to pass/evaluate/write/whatever one value only**. For example:

``` cmake
set(var a b c) # sets var to string "a;b;c" (List "a","b","c")
set(var "a b c") # Sets var to string "a b c"
set(param "Lorem ipsum dolor sit amet") # Sets param to string "Lorem ipsum dolor sit amet"
command(${param})   # INVOKES command WITH 5 ARGUMENTS "Lorem" "ipsum" "dolor" "sit" "amet"
command("${param}") # INVOKES command WITH 1 ARGUMENT "Lorem ipsum dolor sit amet"
```

 - Lists are just strings separated with semicolons. Tip: That fact helps when dealing with parsing, passing a list of arguments to a command line command, etc. For example:

``` cmake
set(command_args --verbose --input=input --hello)
list(APPEND command_args --one-more-arg other) # Play with your args using CMake API
...
# Replaces ";" with " ", so command_args is no longer a cmake list but a space-separated string
string(REGEX REPLACE ";" " " command_args "${command_args}")
```

## Targets

CMake buildsystem could be seen as a high-level tool to generate compilation targets for platform-specific buildsystems. On linux, it generates makefile targets using the `Unix Makefiles` generator.

There are three kinds of targets you can configure:

- **executable target**: Defines an executable to be built with the given sources. See [`add_executable()` command](https://cmake.org/cmake/help/v3.0/command/add_executable.html)
- **library target**: Defines a library (STATIC or DYNAMIC) to be built with the given sources. See [`add_library()` command](https://cmake.org/cmake/help/v3.0/command/add_library.html)
- **custom target**: Defines a target to run a custom specific task, for example running a shell command. See [`add_custom_target()` command](https://cmake.org/cmake/help/v3.0/command/add_custom_target.html)

CMake works by generating a dependency graph between the targets your project defines, so dependency transitivity is mostly solved automatically. Consider an example: Your project defines a cli application MyApp that depends in your library MyLib. At the same time, MyLib depends on another library 3rdPartyLib.

``` cmake
add_library(3rdPartyLib sources.cpp...)
target_include_directories(3rdPartyLib ${CMAKE_CURRENT_SOURCE_DIR}/3rdPartyLib/include)

add_library(MyLib sources.cpp...)
target_include_directories(MyLib ${CMAKE_CURRENT_SOURCE_DIR}/MyLib/include)

target_link_libraries(MyLib PUBLIC 3rdPartyLib)

add_executable(MyApp main.cpp)
target_link_libraries(MyApp MyLib)
```

The key point is that commands like [`target_link_libraries()`](https://cmake.org/cmake/help/v3.0/command/target_link_libraries.html) handle all target dependencies as well (target\_link\_libraries() not only sets that 3rdPartyLib should be linked against MyLib but also sets that **MyLib depends on 3rdPartyLib**), so all properties of a target (include directories, other dependencies, etc) are inherited by the dependents (More on this bellow).

### Dependency visibility

All CMake commands dealing with targets have an extra parameter PUBLIC|INTERFACE|PRIVATE that sets **the visibility of the dependency you are declaring** with that command, so ypu can control the transitivity of that dependency.

- **`PRIVATE`**: The dependency should not be propagated across dependent targets, since it belongs to this target only. Examples: compile options, or a library used for the implementation only.
- **`PUBLIC`**: The dependency should be propagated since it's being used by both the implementation and the API of the target. This is the most common use case.
- **`INTERFACE`**: The dependency belongs to the API only. An example of such a case is a header-only library.

### siplasplas targets macros

The siplasplas project contains a `cmake/deftargets.cmake` file that defines macros for easy target configuration for our project:

 - **`add_siplasplas_library`**`(<name> [STATIC|DYNAMIC] SOURCES <list of sources> INCLUDE_DIRS <list of include dirs> DEPENDS <list of dependencies> BOOST_COMPONENTS <list of Boost components being used> LINK_LIBS <list of extra libs to link with>)`: Defines a library target named `<name>` given a set of `SOURCES`, `INCLUDE_DIRS`, Boost components (coroutine, log, etc), dependencies (Other project libs). Boost version is 1.60.0 by default.

 - **`add_siplasplas_executable`**`(<name> [STATIC|DYNAMIC] SOURCES <list of sources> INCLUDE_DIRS <list of include dirs> DEPENDS <list of dependencies> BOOST_COMPONENTS <list of Boost components being used> LINK_LIBS <list of extra libs to link with>)`: Same as `add_siplasplas_library()`, but defines an executable.

 - **`add_siplasplas_test`**`(<name> [STATIC|DYNAMIC] SOURCES <list of sources> INCLUDE_DIRS <list of include dirs> DEPENDS <list of dependencies> BOOST_COMPONENTS <list of Boost components being used> LINK_LIBS <list of extra libs to link with>)`: Defines a unit test executable target. gmock and gtest dependencies are added automatically to this targets. Also there's an extra option `DEFAULT_TEST_MAIN` to use the default gmock main if no custom main is needed. Unit test targets also define a target `run_[name of target]` to run the test automatically, also a global `run-all-tests` target to run all siplasplas tests.

**Tip:** `add_siplasplas_xxx()` macros log a "-- SIPLASPLAS <TARGET TYPE> 'TARGET NAME'" line when configuring the project by default. You can run project configuration with the `SIPLASPLAS_VERBOSE_CONFIG` option enabled so additional information (sources, dependencies, etc) per target is prompted.

## Examples

### Library targets

Here's an example of a CMakeLists.txt file of the usual siplasplas library:

``` cmake
add_siplasplas_library(please-lets-go-back-to-qmake
SOURCES
    qmakerulz.cpp
DEPENDS
    siplasplas-utility
BOOST_COMPONENTS
    coroutine
)
```

In the example above the library has one source file qmakerulz.cpp. It depends on the Boost.Coroutine library and the base siplasplas utility library. **No invocations to find_package(Boost <component>) are needed** (See note about boost bellow), these are handled internally by the macro.

Note that **no header files are added to the target as sources**. The macro implicitly adds the current include directory to the interface include directories of the target. This is usually well handled by most IDEs, your headers will be still shown in the IDE GUI. For consistency, **please do not add headers to the targets**.

siplasplas libraries, applications, tests, etc are not considered projects, so **no other CMakeLists.txt file than the root one should define a project and CMake minimum supported version**. The whole siplasplas project is set as a unique CMake project.

***About Boost:*** *Boost setup is nothing but trivial. siplaplas depends on a set of cmake scripts [I wrote for biicode](https://isocpp.org/blog/2015/02/boost-libraries-are-now-supported-in-biicode) (Actually [my own fork](https://github.com/Manu343726/boost)) that handle the download, bootstrap, and build of the required boost components. My fork also adds support for automatic binary component dependency management, so you don't have to remember the dependencies and order of the different binary components, the script handles it automatically. The script also defines a set of `Boost_[component]_TARGET` targets that you can simply link against to do all the setup.*

### Executable targets

This is an executable target, such as a library example:

``` cmake
add_siplasplas_executable(siplasplas-executable
SOURCES
    foo.cpp
    bar.cpp
    quux.cpp
DEPENDS
    PUBLIC siplasplas-allocator
    PRIVATE siplasplas-utility
BOOST_COMPONENTS
    log
    coroutine
)
```

siplasplas-executable target depends on multiple Boost components (See note bellow) and also depends on another siplasplas libraries. Note you can set the scope of that dependencies (See "Dependency visibility" above). PUBLIC is used by default.

### Unit tests

A unit tests target for the please-lets-go-back-to-qmake library above:

``` cmake
add_siplasplas_unit_test(please-lets-go-back-to-qmake-tests
SOURCES
    qmakerulz_test.cpp
DEPENDS
    please-lets-go-back-to-qmake
DEFAULT_TEST_MAIN
)
```

Unit tests targets are named as <library-to-test>-tests, and implicitly have a GMock framework dependency. When the default gmock main is enough, you can set the DEFAULT_TEST_MAIN option accordingly. Else put your own main.cpp file as part of SOURCES. Unit tests targets are just a special case of executable targets, with testing dependencies in mind.

Unit tests targets are implicitly added to a run-all-tests target, so all project tests can be run by invoking one command only. Set the EXCLUDE_FROM_RUN_ALL macro option if you don't want your test to be added there.