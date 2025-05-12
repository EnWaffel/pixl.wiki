# Getting started

## Basics

Although pixl supports mutliple windows, only one instance of the library can exist per shared library.
It only takes a few lines of code to get a window created:

```c++
#include <pixl/core/pixl.h>

int main()
{
  if (!px::Init()) return -1;

  px::WINDOW window = px::CreateWindow("my window", 800, 600);

  // TODO: Put your game loop here

  px::End();
}
```

## Objects

Objects that are always used as pointers have a typedef with uppercase letters. (example: px::Window* -> px::WINDOW)

## Error Handling

pixl provides the px::Error class for error handling. When an error occurrs it will be outputted to the console by default. This can be changed with the ```errorLogging``` variable in the ```InitOptions```. When this options is disabled, an error popup will be displayed instead.

```c++
px::Error::HasError() // returns true if an error has occurred (and not been cleared).
```