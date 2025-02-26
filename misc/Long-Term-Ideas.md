
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](../Home)

# Long Term Ideas

This page contains a list of ideas and thoughts that are beyond the scope of this project, but may be implemented in a future extension of the project.

* [Forking and modifying g++ (GNU Compiler Collection)](#forking-g)
* [Pipelining compilation to reduce allocations and speed up builds](#pipelining-compilation)

## Forking G++

The end goal of this project will be far from a fully complete language and compiler. In fact, running the compiler will require an independent installation of g++ reachable on the `PATH` environment variable if you want to compile binaries.

A step forward in that regard could be made by forking the g++ compiler from GCC and either writing an adapter between it and the Imperium compiler (easier, but less performant) or modifying the source code of both g++ and the Imperium compiler to remap code generation in such a way that C++ is taken entirely out of the process (way more difficult and requires taking ownership of the fork, but also more performant and rewarding).

## Pipelining Compilation

The compiler's use of `std::string_view` should already provide a significant boost when parsing and tokenizing source code. However, the lack of ownership of data and streaming of data through the tokenizer's buffer means that copies and allocations will still have to be performed to preserve the values of tokens whose values are not gauranteed to exist for the lifetime of the compiler's execution. This will not be addressed by the end of the project, but one way to minimize allocations and copies could be refactoring each of the steps in the compilation process to work concurrently in a pipeline in order to shorten the required lifespan of tokens.

As a side effect, such a solution might even open the door to further potential improvements with multithreading (though I dare not explore that possibility when even the pipeline is not gauranteed to be implemented).

***A fair warning should be attached to this idea:*** *Even though a pipeline may improve runtime performance, it would be incredibly difficult if posible at all to implement such a feature without introducing strong coupling between the individual components of the compiler. My first thoughts are that it should be possible to mitigate coupling by having each component stream its output to the next.*

[Back to Wiki Home](../Home)