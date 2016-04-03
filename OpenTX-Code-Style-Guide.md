## Line ends
We prefer Unix style line ends and will eventually convert all existing source files to Unix line ends.

## Indentation
Use two spaces for indentation. The only exception is the Makefile where the syntax itself requires use of tabs in certain cases.

## Function syntax

* The beginning curly brace goes on the next line
* The name of the function (if composed of several words) uses lower case first word and Capital case for other words.
* The parameters and other variables follow the same syntax as function names.
* Start the functions on one module with the same keyword if it makes sense. For example all functions dealing with sd card start with `sd` - e.g. `sdOpen()`, `sdClose()`

Example:
```c
int someFunction(const char * firstParameter, uin32_t secondParameter)
{
  // one liner comment, use space before the comment char and first word
  return 4;
}
```

### Class style
* use Camel Case for class names (all words with first letter capitalized)
* methods follow the same syntax as normal functions
* try to use the `const` function attribute where possible
* short functions can be inlined
* do not use `virtual` keyword in the radio code, while the use in Companion is not prohibited.

Example:
```c++
class SomeClass {
  public:
    SomeClass();

  private:
    int classVariable;
    int classPrivateInlineFunction(int someParam) const { return someParam * 2; };
};
```

### Block statements
* block statements begin with an opening curly brace on the same line 

Example:
```c
  if (foo == bar) {
    // some code (usually multiple lines)
  }
  else if ((foo >= bar) || (bar <= 6)) {
    // some code (usually multiple lines)
  }
  else {
    // some code (usually multiple lines)
  }
```