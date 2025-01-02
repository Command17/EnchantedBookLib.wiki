```groovy
repositories {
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

    // Fabric
    modImplementation "com.github.command17:enchantedbooklib:${enchantedbooklib_version}+mc${project.minecraft_version}-fabric"
}
```