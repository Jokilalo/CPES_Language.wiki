Language definition
===================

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

