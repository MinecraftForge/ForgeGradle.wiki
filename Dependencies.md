Before continuing, it is recommended that you read the [Gradle Dependency Management](https://www.gradle.org/docs/current/userguide/dependency_management.html) guide.

## Mod dependencies
In a dev environment, Minecraft is deobfuscated. And as mod jars are reobfuscated for production, mods added in the `mods` folder or using a normal `implementation 'x:y:1.0'` won't work. In order to add a mod dependency to your workspace, ForgeGradle needs to deobfuscate it. That is done using `fg.deobf`:
```gradle
dependencies {
  // Assuming com.example:example are the maven coordinates of a mod:
  implementation fg.deobf('com.example:example:1.0')
}
```
### Local mods
If the mod you're trying to depend on is not on a maven<span id="acursemaven">[¹](#cursemaven)</span>, another way of adding dependencies is through a [flatDir](https://docs.gradle.org/current/userguide/declaring_repositories.html#sub:flat_dir_resolver):
```gradle
repositories {
  // Adds the libs folder as a flatDir repo
  flatDir {
    dir 'libs'
  }
}
dependencies {
  // The example below will query the `coolmod-1.0.jar` file
  implementation fg.deobf('blank:coolmod:1.0')
  // The group can be anything, for flatDir repositories it doesn't matter
}
```

## Non-Minecraft dependencies
Note: this guide only applies for Forge 1.17.1 (37.0.13) or higher.

To configure your Java libraries to be loaded by Forge, you must first add a configuration to hold them. We will name this configuration library. We also want to make sure that libraries we put into library are detected by IDEs as normal dependencies. Finally, we want to tell ForgeGradle to apply our libraries to the game.
All this can be done adding the following blocks in the `build.gradle`:
```gradle
configurations {
    library // Create a new special configuration for your Java libraries
    implementation.extendsFrom library
}

minecraft.runs.all {
  // Tell forge to include your libraries in the classpath
  lazyToken('minecraft_classpath') {
    configurations.library.copyRecursive().resolve().collect { it.absolutePath }.join(File.pathSeparator)
  }
}
```
After having done the steps above, make sure to re-generate your runs! Now, a normal Java library can be added like so:
```gradle
dependencies {
  // We need to make sure that non-Minecraft libraries are added to the `library` configuration
  library 'com.example:dummy-lib:1.0'
}
```
When using regular Java libraries not provided by Minecraft Forge, it is important to keep in mind that these libraries will disappear when you build your mod jar by default. This means the libraries will no longer exist when we try to use them from a normal Minecraft Forge installation. To fix this, you must set up shading. This can be done by using the `JarInJar` FG feature. See the guide [below](#Shading).
## Shading
Sometimes, you may want to include an external dependency in your mod. This can be achieved using [the Gradle Shadow plugin](https://imperceptiblethoughts.com/shadow/getting-started/) or, if you're on a modern Forge version (1.19+), using the JarInJar feature, as explained [below](#JarInJar).
## JarInJar  
Jar-In-Jar is first and foremost a way to load dependencies for mods, from the jars of the mods. To achieve this it looks for a file called: `META-INF/jarjar/metadata.json`. If you are interested in the format of this file, see the following section of the JarJar library which we expose: [JarJar Library - Metadata Source](https://github.com/MinecraftForge/JarJar/tree/main/src/main/java/net/minecraftforge/jarjar/metadata).  
Jar-In-Jar is a completely optional system. To enable it, you need to call `jarJar.enable()` anywhere in your buildscript. By default, this will include all the dependencies in the `jarjar` configuration into the task output of the `jarJar` task. Note: The task jarJar is not accessible via the `jarJar` statement, since this references the project extension to manage Jar-In-Jar. If you need to modify the task use: `tasks.jarJar.configure { ... }`.
### Using the runtime dependencies
To include the runtime dependencies of your mod, you can invoke `jarJar.fromRuntimeConfiguration()` which will include the dependencies thatare found at the runtime. If you use this, it is highly suggested to include a dependency filter, otherwise, single dependency, including Minecraft, Forge, and their dependencies are included as well.
Using dependency filters
While you can filter the dependencies by including them in the `jarJar` configuration or not, this is not always as flexible as you need it to be. To achieve fine grain filtering the dependency configuration endpoint has been added to the `jarJar` extension as well as to the `jarJar` task. Using this endpoint you can configure dependency patterns (including using regular expressions) which you can include and exclude from the configuration:
```gradle
dependencies {
  // exclude any dependency which has `com.google.gson.` as a prefix of the artifcat's group name
  exclude(dependency('com.google.gson.*'))
}
```
### Include filters with runtime configuration usage
It is generally recommended to set at least one `include` filter when using the `fromRuntimeConfiguration` option.

<details>
<summary><h3>Dependency version pinning</h3></summary>

Since Jar-In-Jar is first and foremost a negotiation system it is required that you supply a supported range, by default this is done via the version property of your dependency:
```gradle
dependencies {
  jarJar(group: 'com.google.code.gson', name: 'gson', version: '[2.0,3.0)')
}
````
However, this might not produce the required result or even the required artifact you wish to include (by default the highest supported version is included based on Gradle dependency resolution rules). Using dependency version pinning you can specify which version of the dependency Jar-In-Jar should include when the jar is made. To achieve this configure the dependency and invoke: `jarJar.pin(<dependency instance>, 'version_string')` as follows:
```gradle
dependencies {
  implementation(group: 'com.google.code.gson', name: 'gson', version: '[2.0,3.0)') {
    jarJar.pin(it, '2.8.0')
  }
}
```
The example above will include version 2.8.0 of the GSON library into the Jar-In-Jar jar built by the `jarJar` task.
</details>

<details>
<summary><h3>Dependency range pinning</h3></summary>

Besides dependency version pinning Jar-In-Jar also supports pinning the version range which your mod supports, outside of the compile dependency range that you specify in the dependency statement:
```gradle
dependencies {
  implementation(group: 'com.google.code.gson', name: 'gson', version: '2.8.0') {
    jarJar.ranged(it, '[2.0,3.0)')
  }
}
```
As you can see this function is very useful when you combine it with runtime configuration-based dependency selection since it allows you to use a single statement to add the dependency to your project, as well as include it with a properly supported version range within your artifact.
</details>

### Publishing a Jar-in-Jar jar to maven
Although in practice this is not really useful to do (or recommended), for archival reasons FG supports publishing Jar-In-Jar artifacts to a maven of choice. The setup is similar to how the [Shadow plugin](https://imperceptiblethoughts.com/shadow/getting-started/) handles this:
```gradle
publications {
  mavenJava(MavenPublication) {
    from components.java
    jarJar.component(it)
 
    // Other statements related to configuring the POM go here
  }
}
```
---
<span id="cursemaven">¹</span> If a mod is on CurseForge but not on a maven, using [CurseMaven](https://cursemaven.com) is recommended instead of the flatDir approach.[⏎](#cursemaven)<br>