## Maven repository

[CrossPlatformCore](https://github.com/TexTrueStudio/CrossPlatformCore) uses Jitpack as the Maven repository.

You need to add the following to `build.gradle` (If you are building a multiplatform mod, you need to add this to the main `build.gradle`).

```groovy 
repositories {
     maven { url 'https://jitpack.io' }
}
```
## Add Dependencies

### Only Fabric/Forge

#### Fabric

You need to add the following to `build.gradle`.

```groovy 
dependencies {
     implementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-fabric:${rootProject.cpc_version}'
}
```

#### Forge

```groovy 
dependencies {
     implementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-forge:${rootProject.cpc_version}'
}
```

### Multiplatform mod

If you are making a multi-platform mod, you need to add dependencies to the `build.gradle` of each `module`.

> Are you looking for `${rootProject.cpc_version}`? 
>
> You can go to this mod [version tags](https://github.com/TexTrueStudio/CrossPlatformCore/tags) or [jitpack](https://jitpack.io/#TexTrueStudio/CrossPlatformCore).

#### Common

```groovy 
dependencies {
     implementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore:${rootProject.cpc_version}'
}
```

#### Fabric

```groovy 
dependencies {
     implementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-fabric:${rootProject.cpc_version}'
}
```

#### Forge

```groovy 
dependencies {
     implementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-forge:${rootProject.cpc_version}'
}
```