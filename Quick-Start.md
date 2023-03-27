## Prerequisites
* An installation of the [Java Development Kit](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip)

## 1. Downloading the MDK
The easiest way to get started is to download a copy of the MinecraftForge MDK [HERE](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip). Extract that file to an empty directory.

## 2. Decompiling Minecraft
Next you need to decompile Minecraft so it can be imported into your IDE. To do this, open a terminal and run the following command:
```bash
gradlew setupDecompWorkspace
```

## 3. Choosing and Setting up your IDE
The two common IDEs are [Eclipse](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) and [IntelliJ Idea](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip).

### Setting up Eclipse
In the same terminal from above, run the following command:
```bash
gradlew eclipse
```
This will create an Eclipse project that can be imported to a workspace. If you already have a workspace you can use that. If not, choose an empty directory for the workspace.

Next choose `File > Import > General > Existing Projects into Workspace`. From the `Root Directory` box, browse to the location where you extracted the MDK to and click Finish.

Congratulations, you now have an Eclipse workspace setup.

### Setting up IntelliJ Idea
From the Idea splash screen select `Import Project`. Navigate to the location where you extracted the MDK and select the `build.gradle` file and click OK. Leave the defaults on the next screen and click OK again.

To get run configurations, go back to the terminal and run the following command:
```bash
gradlew genIntellijRuns
```
Move back to the Idea window and it should inform you that the project has changed and ask you  if you want to reload it, select yes.

Congratulations, you now have an IntelliJ Idea workspace setup.
