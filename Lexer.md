AKA lexical analysis, tokenizer

## What it does
The lexer's job is to take raw Heir **source code** and group it into stream of meaningful **tokens**.

## Tokens
A **token** basically represents a string of characters and data about it (such as the span of the text or what syntax it represents), and holds a significance in the syntax of the language. You can look at the definition of the `Token` class [here](https://github.com/R-unic/heir/blob/master/Heir/Syntax/Token.cs).

## How it does it
The lexer achieves this by taking in an input string (the source code), splitting it into a list of characters, and looping through each character to group meaningful sets of characters into tokens. Here is a code snippet from the `Lexer.Lex()` method that parses operators beginning with `+`:
```cs
switch (current)
{
    case '+':
    {
        var syntaxKind = SyntaxKind.Plus;
        if (Match('+'))
            syntaxKind = SyntaxKind.PlusPlus;
        else if (Match('='))
            syntaxKind = SyntaxKind.PlusEquals;

       return TokenFactory.Operator(syntaxKind, _currentLexeme, startLocation, _currentLocation);
    }

    ...
}
```

## Example
In the source code `let x: int = 1;`, we can extract 7 tokens. `let`, `x`, `:`, `int`, `=`, `1`, and `;`. If we took a look at one of these tokens, for example `:`, we would see a structure like this:
| Type       | Name          | Value             |
|------------|---------------|-------------------|
| SyntaxKind | Kind          | SyntaxKind.Colon  |
| string     | Text          | :                 |
| object?    | Value         | null              |
| Location   | StartLocation | line 1 position 4 |
| Location   | EndLocation   | line 1 position 5 |