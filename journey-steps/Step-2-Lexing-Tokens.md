
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](Home)

# Step 2: Lexing Tokens

Now that I have a basic tokenizer, the next step is assembling the tokens from the tokenizer into basic language constructs according to the grammar. This will catch any malformed statements, but not all errors will be caught here. First, I am going to modify the step 1 tokenizer to differentiate reserved words from other character sequences.

> [!NOTE]
> This will not include operators as operators will require context-sensitive parsing. Operators will be parsed later in this step.
<!-- Finite State Machine that iterates over tokens -->
<!-- ParseTreeFactory -->
