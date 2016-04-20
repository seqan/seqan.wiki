| SEQAN MACRO      | SYSTEM MACRO
|------------------|------------------------------------
|PLATFORM_VS       | `_msc_ver`
|PLATFORM_UNIX     | `__unix`
|                  |
|COMPILER_MSVC     | `_msc_ver && ! __ICC && ! __clang__`
|COMPILER_GCC      | `__gcc__ && ! __ICC && ! __clang__`
|COMPILER_INTEL    | `__ICC`
|COMPILER_CLANG    | `__clang__`


  * PLATFORM_MACROS are mutually exclusive
  * COMPILER_MACROS are mutually exclusive