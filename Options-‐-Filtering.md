## Filtering
Files and directories can be selectively included or excluded using a custom `Predicate<Path>`.

Filtering is **recursive by default**: directory's contents will always be traversed.
However, if a directory does not match and none of its children match, the directory itself will not be displayed.

The `PathPredicates` class provides several ready-to-use `Predicate<Path>` implementations for common cases, as well as a builder for creating more advanced predicates.

```java
// Example: Filtering.java
var filter = PathPredicates.hasExtension("java");
var tree = FileTreePrettyPrinter.createDefault()
	.prettyPrint("src/example/resources/filtering", filter);
```
```
filtering/
├─ dir_with_java_files/
│  ├─ file_B.java
│  └─ file_E.java
├─ dir_with_nested_java_files/
│  └─ nested_dir_with_java_files/
│     ├─ file_G.java
│     └─ file_J.java
└─ file_A.java
```