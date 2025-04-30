
[Repo Home](https://github.com/jthorp07/lang-design)<br>
[Wiki Home](Home)

# Step 2: Lexing Tokens

Now that I have a basic tokenizer, the next step is assembling the tokens from the tokenizer into basic language constructs according to the grammar. This will catch any malformed statements, but not all errors will be caught here. First, I am going to modify the step 1 tokenizer to differentiate reserved words from other character sequences. To accomplish this, I've added a [trie](https://www.bing.com/ck/a?!&&p=696196280df9edc5a5912b64d5a290a79b1045144a27b52c0200f7b2b8ac7772JmltdHM9MTc0MjM0MjQwMA&ptn=3&ver=2&hsh=4&fclid=2f26811a-097c-691b-096e-95810830687f&psq=trie+data+structure&u=a1aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvVHJpZQ&ntb=1) based predicate to differentiate unidentifiable character sequences from reserved words.

```cpp
namespace {
    constexpr std::size_t ALPHABET_SIZE = 128; // ASCII character set
    constexpr std::size_t MAX_NODES = 256; // Maximum number of nodes in the trie. Increase if needed.

    struct TrieNode {
        bool isEnd;
        std::array<std::size_t, ALPHABET_SIZE> children;
    };

    struct Trie {
        std::array<TrieNode, MAX_NODES> nodes;
        std::size_t nodeCount;
    };

    /**
     * @brief Builds a trie at compile time
     * 
     * @param[in] words The words to add to the trie
     */
    constexpr Trie buildTrie(const auto& words) {

        Trie trie{};
        trie.nodes[0].isEnd = false;
        for (std::size_t i = 0; i < ALPHABET_SIZE; ++i)
            trie.nodes[0].children[i] = 0;
        trie.nodeCount = 1;
        for (const auto& word : words) {
            std::size_t current = 0;
            for (char c : word) {
                std::size_t index = static_cast<std::size_t>(c);
                if (trie.nodes[current].children[index] == 0) {
                    std::size_t newNode = trie.nodeCount;
                    trie.nodes[current].children[index] = newNode;
                    trie.nodes[newNode].isEnd = false;
                    for (std::size_t j = 0; j < ALPHABET_SIZE; ++j)
                        trie.nodes[newNode].children[j] = 0;
                    ++trie.nodeCount;
                }
                current = trie.nodes[current].children[index];
            }
            trie.nodes[current].isEnd = true;
        }
        return trie;
    }

    constexpr Trie reservedWordTrie = buildTrie(RESERVED_WORDS);
}

/**
 * @brief Checks if a given character sequence is a reserved word
 * 
 * @param[in] charSequence The character sequence to check
 */
constexpr bool isReservedWord(const std::string_view& charSequence) {
    std::size_t current = 0;
    for (char c : charSequence) {
        std::size_t index = static_cast<std::size_t>(c);
        if (reservedWordTrie.nodes[current].children[index] == 0)
            return false;
        current = reservedWordTrie.nodes[current].children[index];
    }
    return reservedWordTrie.nodes[current].isEnd;
}
```

> [!NOTE]
> This will not include operators as operators will require context-sensitive parsing. Operators will be parsed later in this step.

Now that reserved words have been identified in the first stage of tokenization, the next stage will accept the initial list of tokens and assemble them into more complicated tokens that are dependent on the context of the tokens around them. I'm thinking the following logical units would make the most sense for this stage:

- String, integer, and floating point literals
- Operators
- Token blocks based on delimiters

<!-- Finite State Machine that iterates over tokens -->
<!-- ParseTreeFactory -->
