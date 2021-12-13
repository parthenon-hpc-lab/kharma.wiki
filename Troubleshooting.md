Some errors and how to fix them.  Please add yours.

### Variant won't compile under IBM XLC
Error looks like
```
kharma/external/parthenon/src/../../variant/include/mpark/variant.hpp(1613): error: parameter pack "Ts" was referenced but not expanded
```

This is because of a bug detailed [here](https://github.com/mpark/variant/issues/77) but fixed only for the Intel compiler.  You can monkey-patch a similar change by making the following edit to `external/variant/include/mpark/config.hpp`:

```diff
-#if __has_builtin(__type_pack_element) && !(defined(__ICC))
+//#if __has_builtin(__type_pack_element) && !(defined(__ICC))
+#if 0
 #define MPARK_TYPE_PACK_ELEMENT
 #endif
```