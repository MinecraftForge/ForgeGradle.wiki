##About
ForgeGradle has the ability to publish your mod to [CurseForge](http://minecraft.curseforge.com/) automatically on a build.

##Required Information
The following information will be needed in order to publish to CurseForge:

1. Your CurseForge project's ID. This is the numerical part of the URL to your project. For example: For Railcraft (`http://minecraft.curseforge.com/mc-mods/51195-railcraft`) the ID would be `51195`.
2. Your CurseForge API key. This is a key that is tied to your account, rather than the project. You can generate an API key by going to <http://minecraft.curseforge.com/account> and clicking on `API Tokens`.

##Setting up your build.gradle
* Apply the curseforge plugin to your build.gradle by adding `apply plugin: 'curseforge'`
The best place for this is right underneath the `apply plugin: 'forge'` line:
```java
apply plugin: 'forge'
apply plugin: 'curseforge'
```

* Add the following block somewhere underneath.
```groovy
curse {
    projectId = '<Your CurseForge ID>'
    apiKey = project.curseForgeApiKey
    changelog = 'Put your changelog here if desired'
    releaseType = '<alpha|beta|release>'
}
```

The above properties are required, the following ones are optional.
```groovy
curse {
    artifact = file('some/other/file.jar')
    addGameVersion '1.7.10', '1.7.2'
    additionalArtifact devJar
    additionalArtifact "$project.buildDir/libs/A-Custom-File.txt"
}
```

Let's talk about what each of these does.

* `projectId` This is your CurseForge ID that we got from the URL above. <br>
* `apiKey` We do not put the actual API Key here because it is private and should not be shared with anyone. If this build.gradle is published online somewhere, we need to make sure people can't see your API Key. Check the next section to see how to accomplish this.
* `changelog` You can put a list of changes in this field if you wish, however leaving it as an empty string is just fine. Check [here](https://gist.github.com/matthewprenger/e13d1a4e47ccb5c920a9) for a useful changelog script on Jenkins servers.
* `releaseType` This must be set to one of the following: `alpha`, `beta`, or `release`. This is used to tell end users how stable this file may be.
* `artifact` This allows you to change what is published to curseforge. By default the main obfuscated jar is used.
* `addGameVersion` This allows you to add extra compatible Minecraft versions. The one specified in your minecraft {} block is used by default.
* `additionalArtifact` This allows you to publish additional files to CurseForge in the same build. Examples are: deobfuscated jars, source jars, changelog files, etc.

##Setting up a gradle.properties
In order to keep some things private, like your `apiKey`, we can create a `gradle.properties` file in a couple of places:

1. Creating a `gradle.properties` in the same directory as your `build.gradle` will cause all properties defined in it to apply __Only__ to that project.

2. Creating a `gradle.properties` in the `.gradle` folder of your user home directory will cause all properties defined in it to apply to __All__ projects executed under your user account. On Linux/Mac this file is `~/.gradle/gradle.properties`. On Windows this file is `C:\Users\<USERNAME>\.gradle\gradle.properties`.

It should be noted that the `gradle.properties` in your user home takes precedence over the one in the project directory. 


Once you get that file setup, we need to add one line to it. 
```ini
curseForgeApiKey=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Replace the X's with your actual CurseForge API Key. <br>
Also make sure that if you created this file in your project directory, that you add it to your `.gitignore` file to make sure it stay's out of the Git repo.

##Publishing
To actually publish your build to CurseForge, all you need to do is run the gradle `curse` task:

`gradlew(.bat) build curse`

##Aditional Links
[Jenkins Changelog Script](https://gist.github.com/matthewprenger/e13d1a4e47ccb5c920a9)