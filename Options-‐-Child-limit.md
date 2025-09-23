# Child limit

## Static child limit
You can set a fixed limit to the number of children displayed for each directory.

```java
// Example: ChildLimitStatic.java
var prettyPrinter = FileTreePrettyPrinter.builder()
    .customizeOptions(options -> options.withChildLimit(3))
    .build();
```

```
child_limit_static/
├─ file_0_1
├─ folder_1/
│  ├─ file_1_1
│  ├─ file_1_2
│  ├─ file_1_3
│  └─ ... (2 files skipped)
├─ folder_2/
│  ├─ file_2_1
│  ├─ file_2_2
│  ├─ file_2_3
│  └─ ... (2 files skipped)
└─ ... (3 directories skipped)

```

## Dynamic child limit
You can set a limitation _function_, to dynamically choose the number of children displayed in each directory.
It avoids cluttering the whole console with known large folders (e.g. `node_modules`) but continue to pretty print normally other folders.

Use the `ChildLimitBuilder` and `PathPredicates` classes to help you build the limit function that fits your needs..

```java
// Example: ChildLimitDynamic.java
var childLimit = ChildLimitBuilder.builder()
	.defaultLimit(ChildLimitBuilder.UNLIMITED)
	.limit(PathPredicates.hasName("node_modules"), 0)
	.build();
var prettyPrinter = FileTreePrettyPrinter.builder()
    .customizeOptions(options -> options.withChildLimit(childLimit)) 
    .build();
```
```
child_limit_dynamic/
├─ file_0_1
├─ folder_1/
│  ├─ file_1_1
│  ├─ file_1_2
│  ├─ file_1_3
│  ├─ file_1_4
│  └─ file_1_5
└─ node_modules/
   └─ ... (9 files skipped)
```
