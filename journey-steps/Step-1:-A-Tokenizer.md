
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](../Home)

# Step 1: A Tokenizer

The first item I will be tackling for this project is a simple tokenizer to read in source code files and output a collection of tokens that can eventually be used to construct an intermediate representation of the language. Before getting into the code for this I need to give a massive shoutout to one of my professors- Dr. Michael Collard- for largely inspiring me to embark on this project through a project I worked on in one of his classes.

The main idea here will be to stream text into a large buffer and to use the lightweight `std::string_view` to read and extract tokens from the buffer.
