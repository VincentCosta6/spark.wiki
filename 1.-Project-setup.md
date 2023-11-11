In your `build.gradle`: 
1. add the following to your `repositories`:
```gradle
repositories { 
    ...
    maven {
        name = 'GitHubPackages'
        url = uri("https://maven.pkg.github.com/VincentCosta6/spark")
        credentials {
            username = <your github username>
            password = <your github pat> // make sure you do not commit these values directly
        }
    }
    ...
}
```
2. add the following to your `dependencies`:
```gradle
dependencies {
    implementation 'com.github:spark:0.2.0-SNAPSHOT' // replace `0.2.0-SNAPSHOT` with the version you want to use
}
```

3. Refresh your gradle
4. Spark is now a part of your project!