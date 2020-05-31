## Line ends
We prefer Unix style line ends and will eventually convert all existing source files to Unix line ends.

## Indentation
Use two spaces for indentation.

## Line Length
Each line of text in your code should be at most 80 characters long

A line may exceed 80 characters if it is:
* a comment line which is not feasible to split without harming readability
* a raw-string literal
* a header guard
* a using-declaration

## Function syntax
* the beginning curly brace goes on the next line
* the name of the function (if composed of several words) uses lower case first word and Capital case for other words.
* the parameters and other variables follow the same syntax as function names.
* start the functions on one module with the same keyword if it makes sense. For example all functions dealing with sd card start with `sd` - e.g. `sdOpen()`, `sdClose()`

Example:
```c
int someFunction(const char * firstParameter, uin32_t secondParameter)
{
  // one liner comment, use space before the comment char and first word
  return 4;
}
```

## Function calls
Either write the call all on a single line, wrap the arguments at the parenthesis, 
```c
bool result = someFunction(longlonglonglonglongaFirstParameter,
                          secondParameter, thirdParameter);
```
or start the arguments on a new line indented by four spaces and continue at that 4 space indent.
```c
bool result = someFunction(
    firstParameter, secondParameter,
    thirdParameter);
```
## Conditionals
The if and else keywords belong on separate lines. There should be a space between the if and the open parenthesis, and between the close parenthesis and the curly brace (if any), but no space between the parentheses and the condition.
```c
if (condition) {  // no spaces inside parentheses
  ...  // 2 space indent.
} else if (...) {  // The else goes on the same line as the closing brace.
  ...
} else {
  ...
}
```

In general, curly braces are not required for single-line statements, but they are allowed
```c
if (condition)
  DoSomething();  // 2 space indent.
```

## Loops and Switch Statements
Switch statements may use braces for blocks. 

Blocks case in switch statements can have curly braces.
If included, curly braces should be placed as in example:

```c
switch (var) {
  case 0: {  // 2 space indent
    ...      // 4 space indent
    break;
  }
  case 1: {
    ...
    break;
  }
}
```

Braces are optional for single-statement loops. 
```c
for (int i = 0; i < n; ++i)
  DoSomething();
```
Empty loop bodies should use either empty braces or contains continue.
```c
while (condition) {
}
```

### Class style
* use Camel Case for class names (all words with first letter capitalized)
* methods follow the same syntax as normal functions
* try to use the `const` function attribute where possible

Example:
```c++
class SomeClass {
  public:
    SomeClass();

  private:
    int classVariable;
    int classPrivateInlineFunction(int someParam) const
    {
      return someParam * 2;
    }
};
```

### Block statements
* block statements begin with an opening curly brace on the same line 

Example:
```c
  if (foo == bar) {
    // some code (usually multiple lines)
  }
  else if (foo >= bar || bar <= 6) {
    // some code (usually multiple lines)
  }
  else {
    // some code (usually multiple lines)
  }
```

### Enumerator Names

Enumerators (for both scoped and unscoped enums) should be named like constants: ENUM_NAME.

Example:
```c
enum Analogs {
  STICK,
  TX_VOLTAGE,
};  
```

### Macro Names

They should be named with all capitals and underscores.

Example:
```c
#define ROUND(x) ...
#define PI_ROUNDED 3.0
```
### Namespace Formatting

The contents of namespaces are not indented.
```c
namespace {

void foo() {  // Correct.  No extra indentation within namespace.
  ...
}

}  // namespace
```