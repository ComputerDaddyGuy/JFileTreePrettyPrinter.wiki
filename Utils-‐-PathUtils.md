# PathUtils
`PathUtils` is a helper class, containing only static methods for testing and manipulating paths:
- `public static boolean hasName(Path path, String name)`
- `public static boolean hasNameIgnoreCase(Path path, String name)`
- `public static boolean isDirectory(Path path)`
- etc.

Useful for writing custom `Comparator<Path>` for [sorting](Options-‐-Sorting) option.
