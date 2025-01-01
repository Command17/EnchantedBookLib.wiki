```groovy
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/Command17/EnchantedBookLib")
        credentials {
            username = "YourGithubUsernameHere"
            password = System.getenv("GITHUB_PKG_TOKEN") // Make sure to create an env variable with your GitHub (Packages) token
        }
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