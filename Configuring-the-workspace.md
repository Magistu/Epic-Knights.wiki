To create a project with the Epic Knights mod as a dependency do these two steps:
1. Create a new Architectury project. Highly recommended to do it via [plugin](https://plugins.jetbrains.com/plugin/16210-architectury) for Intellij.
2. Insert the following lines into the repositories and dependencies section of the build.gradle files located in forge and fabric directories:

Forge:
```
repositories {
    maven {
        name = "EpicKnights"
        url = "https://s01.oss.sonatype.org/content/groups/public/"
    }
}

dependencies {
    implementation "io.github.magistu:1.18.2-epic-knights-forge:8.2"
}
```

Fabric:
```
repositories {
    maven {
        name = "EpicKnights"
        url = "https://s01.oss.sonatype.org/content/groups/public/"
    }
}

dependencies {
    implementation "io.github.magistu:1.18.2-epic-knights-fabric:8.2"
}
```