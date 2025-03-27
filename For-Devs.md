.# Installing QStorage
Inside your `build.gralde`, insert the following into the proper places:
```groovy
// Insert this into the repositories block
    maven {
        name = "InsertMyMavenNameHere"
        url = 'InsertMavenURLHere'
    }

// Insert this inside the dependencies block
implementation "dev.wolfieboy09.qstorage:qstorage:$minecraft_version-$qstorage_version"

// Or, you can do this for blah blah blah
compileOnly "dev.wolfieboy09.qstorage:qstorage:$minecraft_version-$qstorage_version"
runtimeOnly "dev.wolfieboy09.qstorage:qstorage:$minecraft_version-$qstorage_version"
```


# Registering a plugin
How would I make a plugin system.... fill out later