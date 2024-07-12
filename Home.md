This is a cross-platform, C++23 reflection library that relies fully on modern C++ features, without using any pre/post build steps.
Under the hood, it achieves that using a naming convention for specifying type traits, like:
```c++
struct MyType {
   // A custom type name trait
   public: static constexpr ::std::string_view CTTI_Name = "MyType";
   // Usually, these are hidden behind a convenience macro, like:
   LANGULUS_NAME() "MyType";
};
```
These can be read back at compile-time upon reflection, using concepts and SFINAE to populate a global type-info instance (i.e. `MetaData`), and registering it in a centralized location. This type-info can later be used to compare type-erased containers, perform serialization/deserialization, construction/destruction, and so on. See the full catalogue of reflection options [here](https://github.com/Langulus/RTTI/wiki/Reflection).

Langulus::RTTI also supports reflecting the same type from multiple libraries, elegantly checking versions and keeping track of conflicts at runtime. See [reflecting from shared libraries](https://github.com/Langulus/RTTI/wiki/Reflecting-from-shared-libraries).
