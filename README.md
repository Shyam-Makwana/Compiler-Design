# Compiler Design

Programs for the main ideas in the front end of a compiler: breaking code into tokens and parsing grammars. Each folder has the code, sample output screenshots and a short PDF write up.

Want to try these ideas without installing anything? The [All In One Compiler](https://compiler.shyammakwana.com) site runs FIRST and FOLLOW, LL(1) parsing, a tokenizer and more in your browser.

## What is inside

| Folder | What it does | Language |
|---|---|---|
| `C program to generate Tokens` | Reads a line of code and labels each token as a keyword, identifier, operator, number and so on | C |
| `Lexical Phase` | The same tokenizer written as a Flex lexer | Flex |
| `First and Follow` | Computes the FIRST and FOLLOW sets for a grammar | Python |
| `Recursive descent parser` | Checks whether a string matches the grammar `E -> TE'`, `E' -> +TE' \| ε`, `T -> FT'`, `T' -> *FT' \| ε`, `F -> (E) \| a` | Python |
| `Removing left factoring` | Rewrites a grammar to remove left factoring | Python |
| `Removing left recursion` | Rewrites a grammar to remove left recursion | Python |

## How to run it

Python programs:

```bash
python3 "First and Follow/FirstAndFollow.py"
```

C tokenizer:

```bash
gcc "C program to generate Tokens/Lexical.c" -o lexical
./lexical
```

Flex lexer:

```bash
flex "Lexical Phase/Lexical.l"
gcc lex.yy.c -o lexer
./lexer
```

## Tech used

C, Flex, Python
