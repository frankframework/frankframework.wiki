# Examples

use:
```
 WildCardFilter filter = new WildCardFilter("*.java");
 File currDir = new File(".");
 String files[] = currDir.list(filter);
 ```

Examples:
- *.java
- in*.log
- data*.*