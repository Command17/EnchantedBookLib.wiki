```groovy
repositories {
    mavenCentral() // Only for configs

    maven {
        url = uri("https://repo.repsy.io/mvn/command17/modrepo")
    }
}
```

```groovy
dependencies {
    // Replace ${enchantedbooklib_version} with your wanted version and ${project.minecraft_version} with your minecraft version
    // Common
    modImplementation "com.github.command17:enchantedbooklib:${enchantedbooklib_version}+mc${project.minecraft_version}-common"

    // NeoForge
    modImplementation "com.github.command17:enchantedbooklib:${enchantedbooklib_version}+mc${project.minecraft_version}-neoforge"
    forgeDependencies "blue.endless:jankson:1.2.3" // this needs to be added for your mod not to crash when using configs

    // Fabric
    modImplementation "com.github.command17:enchantedbooklib:${enchantedbooklib_version}+mc${project.minecraft_version}-fabric"
}
```