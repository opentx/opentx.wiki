## Line ends
We prefer Unix style line ends and will eventually convert all existing source files to Unix line ends.

## Indentation
Use two spaces for indentation.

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
    };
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
