OLD:

| SEQAN MACRO        | SYSTEM MACRO
|--------------------|------------------------------------
|PLATFORM_WINDOWS    | 
|PLATFORM_WINDOWS_VS | `_msc_ver`
|PLATFORM_GCC        | `__gcc__` (also set by icc and clang on unix)
|PLATFORM_GNU        | `__gcc__ && ! __ICC && ! __clang__`
|PLATFORM_INTEL      | `__ICC` (not sed on windows because PLATFORM_WINDOWS_VS was checked before)
|PLATFORM_CLANG      | `__clang__`  (not sed on windows because PLATFORM_WINDOWS_VS was checked before)

NEW:

Before checking include `<cstddef>` and `<ciso646>`

| SEQAN MACRO      | SYSTEM MACRO
|------------------|------------------------------------
|STDLIB_VS            | `_msc_ver`
|STDLIB_GNU           | `__GLIBCXX__`
|STDLIB_LLVM          | `_LIBCPP_VERSION`
|                  |
|COMPILER_MSVC     | `_msc_ver && ! __ICC && ! __clang__`
|COMPILER_GCC      | `__gcc__ && ! __ICC && ! __clang__`
|COMPILER_INTEL    | `__ICC`
|COMPILER_CLANG    | `__clang__`


  * STDLIB_MACROS are mutually exclusive
  * COMPILER_MACROS are mutually exclusive