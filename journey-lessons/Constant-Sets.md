
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](Home)

# A Frustration, An Inspiration: Constant Sets

As I was initially working on the tokenizer for step 1 or the project, I quickly encountered a situation that I believe occurs frequently enough to potentially deserve support at the language level: *A way to define non-trivial compile-time constants*.

This is, admitedly, a feature already technically available in C++ through the `constexpr` keyword, but since the STL does not provide a `constexpr` constructor for `std::unordered_set`, I found myself unable to trivially add something like this:

```cpp
// Does not compile!
constexpr std::unordered_set<std::string_view> KEYWORD_TOKENS{
    "if"sv, "else"sv, "while"sv, "for"sv, "return"sv, "function"sv, "var"sv, "const"sv,
    "class"sv, "import"sv, "export"sv
};
```

After looking at numerous resources on the Internet, I found [this](https://github.com/serge-sans-paille/frozen) link in a StackOverflow answer demonstrating how to make compile time constant versions of sets and maps. While it isn't the most difficult to understand, it seems very tricky to do *correctly* and in a way that properly leverages what can be optimized.

This may factor into a later decision to add better support for defining non-trivial compile time constants, or at least to include standard library versions of common data structures that may reasonably used to hold compile time constants.

[Source in the Journey](Step-1:-A-Tokenizer)

## Edit: It was a skill issue, but I still want to make this more intuitive to do.
