# Setup

First you need add curveGDX in you project

## Gradle

Add it in your root build.gradle at the end of repositories:

```groovy
allprojects {
    repositories {
        //...
        maven { url 'https://jitpack.io' }
    }
    ext {
        //...
        curvegdx = 'com.github.JVMFrog.curve-gdx'
        curvegdxVersion = 'VERSION'
    }
}
```

Add the dependency to modules:

```groovy
//...
project(":core") {
    dependencies {
        //...
        implementation "$curvegdx:core:$curvegdxVersion"
    }
}
//...
project(":android") {
    dependencies {
        //...
        implementation "$curvegdx:core:$curvegdxVersion"
        implementation "$curvegdx:androidBackend:$curvegdxVersion"
    }
}
//...
project(":desktop") {
    dependencies {
        //...
        implementation "$curvegdx:core:$curvegdxVersion"
        implementation "$curvegdx:desktopBackend:$curvegdxVersion"
    }
}
```