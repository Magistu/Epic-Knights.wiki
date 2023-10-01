To add the mod as a dependency, you must insert the following lines into the repositories and dependencies section in your build.gradle file:

Forge:
```
repositories {
    maven {
        name = "EpicKnights"
        url = "https://s01.oss.sonatype.org/content/groups/public/"
    }
    maven {
        name = "ClothConfig"
        url 'https://maven.shedaniel.me/' 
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
    maven {
        name = "ClothConfig"
        url 'https://maven.shedaniel.me/' 
    }
}

dependencies {
    implementation "io.github.magistu:1.18.2-epic-knights-fabric:8.2"
}
```