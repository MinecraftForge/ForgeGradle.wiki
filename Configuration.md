ForgeGradle can be configured in the `minecraft` block.
## Access Transfomers
Access transformers can be configured using `minecraft.accessTransformers.from(<file>)`. Note that currently, only ATs located at `META-INF/accesstransfomer.cfg` will be loaded by Forge in production.
## Mappings
The mappings your project uses can be configured using `minecraft.mappings channel: mappingsChannel, version: mappingsVersion`. By default, FG adds the `official` channel and the `snapshot` and `stable` MCP channels.
## Run Configurations 
Run configurations can be created and modified in the `minecraft.runs` block. A run configuration needs a name and needs to be configured in order to properly work:
```gradle
minecraft.runs {
  client { // Creates a new run configuration with the name 'client'
    mods {
      mymod { source sourceSets.main } // Adds the sourceSet 'main' as the sources for the mod 'mymod'
    }
  }
}
```
Configurations can also be configured in bulk using`all` or `configureEach` in the runs block.
### Properties
A run configuration has multiple properties that can be configured:
```gradle
minecraft.runs.client {
  taskName 'runThing' // Sets the Gradle run task name. By default, this option defaults to `runX` where X is the configuration name capitalized
  environment 'anEnvProperty', 'someValue' // Adds an environment property to the run configuration
  main 'com.example.Main' // Sets the main class that will be launched by this configuration
  inheritArgs false // If true, or not configured, merging this configuration with another one will inherit the parent's args
  arg 'hello' // Adds an argument to the program
  jvmArg '-Xmx2G' // Adds a JVM argument
  singleInstance false // If this configuration should be a singleton (can only have one instance running)
  property 'myProperty', 'dummyValue' // Adds a system property to the configuration
  workingDirectory 'run' // Sets the configuration's working directory
  forceExit true // If true, Gradle will stop once the process finished. Defaults to true
  source sourceSets.api // Adds a sourceset to the classpath
  merge 'server', true // Merges this configuration with the 'server' one, overwriting configured properites
  mods.dummy { // Configures the 'dummy' mod
    classes sourceSets.api.output // Sets the location of the mod's classes
    resources files('./myResources') // Sets the location of the mod's resources
    source sourceSets.main // Adds a sourceset to a mod's sources
  }
}
```