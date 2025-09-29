To set up a project dependent on the Epic Knights mod, follow these two steps:
1. Create a new Architectury project. It is highly recommended doing it via [plugin](https://plugins.jetbrains.com/plugin/16210-architectury) for Intellij.
2. Insert the following lines into the repositories and dependencies section of the build.gradle files located in common, forge and fabric folders:

Root:
```
allprojects {
    repositories {
        maven { url "https://maven.terraformersmc.com/releases/" }
        maven { url "https://maven.shedaniel.me/" }
        maven {
            url = "https://api.modrinth.com/maven"
            content { includeGroup "maven.modrinth" }
        }
    }
}
```

Common:
```
dependencies {
    modApi "dev.architectury:architectury:13.0.8"
    modApi "me.shedaniel.cloth:cloth-config:15.0.128"
    modCompileOnlyApi "maven.modrinth:epic-knights-shields-armor-and-weapons:9.26"
}
```

NeoForge:
```
dependencies {
    modApi "dev.architectury:architectury-neoforge:13.0.8"
    modImplementation "me.shedaniel.cloth:cloth-config-neoforge:15.0.128"
    implementation "maven.modrinth:epic-knights-shields-armor-and-weapons:9.26-neoforge"
}
```

Fabric:
```
dependencies {
    modApi "dev.architectury:architectury-fabric:13.0.8"
    modImplementation "me.shedaniel.cloth:cloth-config-fabric:15.0.128"
    modImplementation "maven.modrinth:epic-knights-shields-armor-and-weapons:9.26-fabric"
}
```