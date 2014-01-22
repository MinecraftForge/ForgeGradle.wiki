## Download Forge Source
To get started, you should download the latest build of the Forge Source Package.

[Latest Forge Source](http://files.minecraftforge.net/)

Unzip the Forge Source Package to an empty directory

## Setting up a Development Environment

### IntelliJ Users
To build an IntelliJ Project for the Mod, execute the following command:

```bash
./gradlew setupDecompWorkspace idea
```
### Eclipse Users
To build a Eclipse Workspace for the Mod, execute the following command:

```bash
./gradlew setupDecompWorkspace eclipse
```
## Building the Mod
To build the mod, run the following command in a terminal:
```bash
./gradlew build
```

After the build is complete, the reobfuscated mod will be available in the build/libs/ directory.