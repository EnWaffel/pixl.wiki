Welcome to the pixl wiki!

## Pages

[Getting Started](https://github.com/EnWaffel/pixl/wiki/Getting-started)  
[Documentation](https://github.com/EnWaffel/pixl/wiki/Documentation)

## Common Problems / Questions (probably)

### How to load JSON from a package?

> Make sure you have actually added your package to the AssetManager (px::AssetManager::AddPackage())  
> This example is using nlohmann's json library: https://github.com/nlohmann/json  
> NOTE: This also works without packages. The GetStream function looks for a file stream or package stream.

```c++
#include <nlohmann/json.hpp>

using namespace nlohmann;

int main()
{
  if (!px::Init()) return -1;

  px::APKG package = px::AssetPackage::OpenPackage("my package.apkg");
  px::AssetManager::AddPackage(package);

  // px::AssetManager::GetStream returns a std::unique_ptr<px::istream>, so just encase it inside the macro or do *stream.get()
  json data = json::parse(PX_ASTREAM_REF(px::AssetManager::GetStream("my json.json")));

  px::End();
}
```