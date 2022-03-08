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
        curvegdxVersion = 'replace_with_the_last_version'
    }
}
```
`replace_with_the_last_version`: [![](https://jitpack.io/v/JVMFrog/curve-gdx.svg)](https://jitpack.io/#JVMFrog/curve-gdx)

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

Then init `CurveGDX`

In [`DesktopLauncher`][DesktopLauncherLink] add this:

```java
CurveGDX.init(new DesktopBackend());
```

In [`AndroidLauncher`][AndroidLauncherLink] add this:

```java
CurveGDX.init(new AndroidBackend(this));
```
P.S. `this` = Context 

[AndroidLauncherLink]: https://github.com/JVMFrog/curve-gdx/blob/93424a33bf72959459fcf7d02d71e81770429ecd/examples/android/src/com/intkgc/androidexamples/AndroidLauncher.java#L15

[DesktopLauncherLink]: https://github.com/JVMFrog/curve-gdx/blob/93424a33bf72959459fcf7d02d71e81770429ecd/examples/desktop/src/com/intkgc/curvelibexample/desktop/DesktopLauncher.java#L12