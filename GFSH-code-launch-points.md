#### Code launch points for `gfsh`

The methods that handle the `gfsh` commands are annotated with `@CliCommand`. Searching geode codebase for `@CliCommand` should give the methods handling `gfsh` commands.  

* Launching of `gfsh` starts from [org.apache.geode.management.internal.cli.Launcher](https://github.com/apache/geode/blob/develop/geode-core/src/main/java/org/apache/geode/management/internal/cli/Launcher.java)

* The classes handling `gfsh` commands can be found in [this package](https://github.com/apache/geode/tree/develop/geode-core/src/main/java/org/apache/geode/management/internal/cli/commands) `geode/geode-core/src/main/java/org/apache/geode/management/internal/cli/commands`

* If you are looking for the method handling a specific command (Ex: `gfsh>start server...`), it might be faster to search the class [org.apache.geode.management.internal.cli.i18n.CliStrings](https://github.com/apache/geode/blob/develop/geode-core/src/main/java/org/apache/geode/management/internal/cli/i18n/CliStrings.java) for the command (Ex: `start server`), as this file should contain the string constants which will be referred by the method implementing the command.


#### `gfsh start server`
org.apache.geode.management.internal.cli.commands.StartServerCommand 