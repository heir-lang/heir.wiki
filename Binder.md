# What it does
The binder **binds** types to AST nodes, creating **bound AST nodes**. A `Literal` (like `69`) would become a `BoundLiteral`, and the type bound to it would be a `LiteralType`. The binder also defines **symbols**, which represent the association between a name and a type. Symbols are created when defining variables or functions. The reason we create a bound AST is to perform more static analysis using the `TypeChecker`.

# How it does it
The binder walks through the AST, and for each regular AST node it creates a bound AST node. Most node's types depend on other node's types. For example in `let x = 1;` the type of the `BoundVariableDeclaration` is just the type of the variable's initializer, in this case `LiteralType(1)`. For explicit type annotations like in `let y: int = 1;`, it binds the explicit type to the `BoundVariableDeclaration`, in this case `PrimitiveType.Int`. When referencing a variable (say we have `let z = "abc";`, and then we do `z`), we look for the symbol that was created when binding the `VariableDeclaration`. `let z = "abc";` created a symbol with the name `z` and the type `string`, and referencing `z` just looks up that symbol and uses it's type.

# Example
Given the following AST:
```
BinaryOp(
    Left: Literal(IntLiteral, 1),
    Operator: +,
    Right: Literal(IntLiteral, 2)
)
```

The bound AST would look something like:
```
BoundBinaryOp(
    Type: float,
    Left: BoundLiteral(1, int),
    Operator: +,
    Right: BoundLiteral(2, int)
)
```