## Download forge-src
To get started, you should download the latest build of forge-src.

[Latest forge-src package](http://files.minecraftforge.net/)

Unzip the forge-src to an empty directory.

## Setting up a Development Environment

### IntelliJ Users

To build a IntelliJ Project, run the following command in Command Prompt:

```bash
gradlew setupDecompWorkspace idea
```
### Eclipse Users
To build a Eclipse Workspace, run the following command in Command Prompt:

```bash
gradlew setupDecompWorkspace eclipse
```
## Building the Mod
To build the mod, run the following command in Command Prompt:

```bash
gradlew build
```

After the build is complete, the reobfuscated mod will be available in the build\libs\ directory.