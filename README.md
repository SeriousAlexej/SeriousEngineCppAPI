# Serious Engine C++ API

This repository contains C++ wrappers for [C bindings](https://github.com/SeriousAlexej/SeriousEngineCAPI) over the `Engine.dll` of the **Serious Sam - The Second Encounter** game.

It is intended to ease the usage of `C API` and offer smoother and more native usage of the orignal APIs.

Usage example
-------------

Minimal program that initializes the engine inside stream handling, prints a greeting to the console and exits:

```cpp
#include <windows.h>

#include "Engine.h"

static void HelloWorld()
{
  SE_InitEngine(CTString("SeriousEngineCppAPI"));

  CPrintF("Hello %s!\n", "SeriousEngineCppAPI");

  SE_EndEngine();
}

int main()
{
  CTStream::ExecuteWithStreamHandling(HelloWorld);
  return 0;
}
```
