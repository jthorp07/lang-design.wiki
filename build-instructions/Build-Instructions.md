
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](Home)

# Build Instructions

The CMake files in this repository are set up to build and run any combination of the "steps" of the project. Each completed step has its own executable to demonstrate the functionality of the compiler at that step on the command line. Once you have built the CMake build directory, to toggle which steps are built, add a flag `-DSTEP_{step number spelled out}=ON/OFF`.

For example, to build steps one and three when you had previously built step 2, you would pass to your cmake command `-DSTEP_ONE=ON -DSTEP_THREE=ON  -DSTEP_TWO=OFF`.

For each step built, there is a corresponding custom target `run-{step number spelled out}`.
