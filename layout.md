Traditionally, programming languages define whitespace and comment. Whitespaces and comments, also referred to as layout, can appear anywhere in a program, and in many programming languages, these parts of the program do not affect the program execution semantics, and therefore, insignificant. For example, in Java one can type:

    1 + 2 * 3 // equal to 7!
instead of ```1+2*3```.

In single-phase parsing, there is no separate lexing phase, and a parser has to explicitly deal with layout. For example, a nonterminal defining layout, say ```LAYOUT```, can be inserted between each two symbols in the grammar rules:

    E ::= E LAYOUT '*' LAYOUT E
        | E LAYOUT '+' LAYOUT E
        | Num

Such layout insertion can also be done automatically. Our library supports automatic layout insertion, which can be conveniently used for the most parts of a grammar, manual layout insertion, and no layout insertion.