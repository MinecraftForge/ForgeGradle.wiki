## Download Base Mod
To get started, you should download the latest build of the Forge Base Mod.

[Latest Base Mod](wget http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.7.2-10.12.0.993/forge-1.7.2-10.12.0.993-src.zip)

Unzip the Base Mod to an empty directory.

## Setting up a Development Environment

### IntelliJ Users

To build a IntelliJ Project, run the following command in Command Prompt:

```bash
gradlew setupDevWorkspace idea
```
### Eclipse Users
To build a Eclipse Workspace, run the following command in Command Prompt:

```bash
gradlew setupDevWorkspace eclipse
```
## Building the Mod
To build the mod, run the following command in Command Prompt:

```bash
gradlew build
```

After the build is complete, the reobfuscated mod will be available in the build\libs\ directory.