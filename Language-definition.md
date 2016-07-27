Language definition
===================

CPES_Language has a simple tokenizer (no flex/bison) and request some orders in the form of : 
```
func arg1 arg2 argn;
```
Space between each token is mandatory.
';' terminator is also mandatory.


Comments
------

The comments are part of the written code but in no way they are part of the generated PCode.
The comment will be valid up to the end of the line. 

Syntax : 
```
rem This is a comment
// This is another way to comment
var foo; // Store in the var what you want
```

Variables
------

The only variables in the language are 32bits (DWORD).
The variables has to be definied in the beginning of the code, that is, before any instruction has been written.
The definied variable scope is global (valid in the whole code).
The variable name is case sensitive.

Syntax : 
```
var bar;
var test;
```

Variables assignation
------

Assignation let you assign a fixed value or variable.

Syntax : 
```
foo = 128;
let foo = 128;
foo = 0x80;
foo = 0b10000000;
let a1 = 0b1101111010101101;
let a0 = a1;
```


