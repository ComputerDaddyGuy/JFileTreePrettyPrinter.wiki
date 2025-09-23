# PathPredicates
`PathPredicates` is helper class, helping you build advanced `Predicate<Path>` used in various options ([filtering](Options-‐-Filtering), [dynamic child limit](Options-‐-Child-limit#dynamic-child-limit), etc.):
- `public static Predicate<Path> hasName(String name)`
- `public static Predicate<Path> hasNameIgnoreCase(String name)`
- `public static Predicate<Path> isDirectory()`
- etc.