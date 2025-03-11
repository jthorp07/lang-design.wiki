
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](Home)

# Step 1: A Tokenizer

The first item I will be tackling for this project is a simple tokenizer to read in source code files and output a collection of tokens that can eventually be used to construct an intermediate representation of the language. Before getting into the code for this I need to give a massive shoutout to one of my professors- Dr. Michael Collard- for largely inspiring me to embark on this project through a project I worked on in one of his classes.

## Getting Started

The main idea here will be to stream text into a large buffer and to use the lightweight `std::string_view` to read and extract tokens from the buffer. Since the tokenizer will be the only component available in this step, I will just have it parse and return a list of tokens from a single input file. However, as more systems get added I am aware it may become beneficial to convert to a more stream-like flow for tokenizing. The public interface will be something simple along the lines of:

```cpp
enum TokenType {
    KEYWORD,
    LITERAL,
    DELIMITER,
    // etc...
}

struct Token {
    TokenType type;
    std::string value;
};

class Tokenizer {
public:
    // Constructor
    Tokenizer(const std::string& filePath);
    // Only method consuming code needs to be concerned with
    int tokenize(std::vector<Token> tokens);
};
```

For the tokenize method, I've started with the following pseudo-algorithm:

1. Stream content from source file to buffer
2. Enter primary parse loop:
    1. Parse token from start of unprocessed content view
    2. Append token to out list, remove now processed content
    3. If buffer is near empty AND the tokenizer is not done reading, refill the buffer
    4. If reading content into the buffer indicates that the tokenizer is done reading, exclude substep 3. in future iterations
    5. Repeat 1-4 unless otherwise noted and until there is no content left to tokenize *(note: the last token should always be an end of file token)*

And the following method stub:

```cpp
Tokenizer::tokenize(std::vector<Token>& tokens) {
    tokens.clear();

    /** @todo Open stream to source file */

    /** @todo Initialize buffer with start of source data */

    /** @todo Finish main parse loop */
    bool doneReading = false;
    while (true) {
        /** @todo Parse tokens from start of content */

        /** @todo If buffer near empty and not done reading, refill buffer */

        /** @todo If end of file is reached, finish tokenizing */
        break;
    }

    return 0;
}
```

## Changing Direction

As I am working on the tokenizer, I am also working on establishing the grammar of the language. While doing this, I am realizing that my initial strategy for tokenizing is likely trying to do too much. Looking at a specific example, encountering the character '<' seems especially problematic with the initial strategy: That character could be an opening angle bracket delimiter or a boolean operator depending on the context. Such a decision is not something that I believe the tokenizer should be making, so I am going to refactor the token types to a more generic form and worry about establishing better types from context in a later stage.

My first thoughts are to use similar types as the grammar primitives for the token types:
```cpp
enum TokenType {
    CharSequence, // Contiguous alphanumeric characters & symbols
    Whitespace, // Contiguous whitespace
    Delimiter, // Any of <>(){}[],.;:" unless escaped with \ 
    Number, // Contiguous digits 0-9
    Comment, // Any of line, block, or doxygen comment
}
```
Using a scheme like this, tokens can still be quickly extracted and more complicated logic can be deferred to a later phase such as the assembly of the AST or a new lexing phase.
