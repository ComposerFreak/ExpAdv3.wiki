# Expression Three
## Syntax
### Work in progress
The compiler for Expression 3 is a huge work in progress and there for the syntax of this language is likly to change over the course of its development.
### Similarities
Expression 3 uses a language based on expression advanced 2 but is closer to c#, it is often described as a lua and c# mash up.
#### Comments
Expression 3 support 2 styles of comments.
Single line

    //Example of a single line comment

Multi line

    /* Example
    of a multi line
    comment */

#### Blocks
In expression 3 a block of code is wrapped in curly brackets.

    {
        // Example
    }

These brackets can be omitted causing only the first line to be used as the block.

### Statements

#### If Statement
An if statement is a conditional statement that will execute a block of code only under certain conditions.

    if (condition) block
    elseif (condition) block
    else block`

#### Server and Client Statement
These statements will only execute a block of code based on if the code is running server side or client side.

    server block

    client block

#### Assignments

##### Definition statement

##### Global definition statement

##### Assignment statment