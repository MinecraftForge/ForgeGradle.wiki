## Download Base Mod
To get started, you should download the latest build of the Forge Base Mod.

Execute the following commands to download and unzip the base mod.
```bash
wget http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.7.2-10.12.0.993/forge-1.7.2-10.12.0.993-src.zip
unzip -d BaseMod forge-1.7.2-10.12.0.993-src.zip
rm forge-1.7.2-10.12.0.993-src.zip
cd BaseMod
```

## Setting up a Development Environment

### IntelliJ Users

```bash
./gradlew setupDevWorkspace idea
```
### Eclipse Users

```bash
./gradlew setupDevWorkspace eclipse
```
## Building the Mod
To build the mod, run the following command in a terminal:
```bash
./gradlew jar
```

After the build is complete, the reobfuscated mod will be available in the build/libs/ directory.