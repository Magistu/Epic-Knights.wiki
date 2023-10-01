Welcome to the Epic-Knights wiki!

to add the mod as a dependency

in build.gradle add the following lines to repositories and dependencies section:


`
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
`

