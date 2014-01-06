Gradle has amazing dependency support, here is how you can use it for your mod.

It is recommended that you also read the [Gradle Dependency Management](http://www.gradle.org/docs/current/userguide/dependency_management.html) guide.

## dependencies block
Gradle has a specific section where you declare your dependencies.

For example, the following block declares that your mod depends on a maven artifact.

```groovy
dependencies {
    compile "group:artifact:version"
}
```

NOTICE: The dependencies block in the buildscript {} section are only to be used for Gradle Plugins, use the root block dependencies {} for declaring mod dependencies.

## Adding a Dependency

### Maven Dependency

To add a maven dependency, add the following to your dependencies block in your build.gradle:

```groovy
compile "group:artifact:version"
```

### Jar Dependency

Suppose you keep a jar in your mod development directory, that you use at runtime.

To compile with this jar on classpath, add the following to your dependencies block in build.gradle:

```groovy
compile files("path/to/file.jar")
```

## Packaging Dependencies with Mod File

WARNING: It is not recommended that Forge Mods include dependencies in the mod file due to possible class conflicts with other mods.

To package dependencies in your jar, simple add the following to your build.gradle:

```groovy
jar {
    from configurations.compile.collect { it.isDirectory() ? it : zipTree(it) }
}
```