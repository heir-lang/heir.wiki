## What it does
The lexer's job is to convert Heir source code (a string) into a stream of tokens (TokenStream, which is basically a list of tokens).


## How it does it
The lexer achieves this by splitting the source code into a list of characters, and tracking consecutive characters.