## Maven repository

[CrossPlatformCore](https://github.com/TexTrueStudio/CrossPlatformCore) uses Jitpack as the Maven repository.

You need to add the following to `build.gradle` (If you are building a multiplatform mod, you need to add this to the main `build.gradle`).

```groovy 
repositories {
     maven { url 'https://jitpack.io' }
}
```
## Add Dependencies (Loom)

> This dependency addition method is only available for Architectury Loom/Fabric Loom/Quilt Loom.
> 
> Are you looking for `${rootProject.cpc_version}`? 
>
> You can go to this mod [version tags](https://github.com/TexTrueStudio/CrossPlatformCore/tags) or [jitpack](https://jitpack.io/#TexTrueStudio/CrossPlatformCore).

### Only Fabric/Forge

You need to add the following to `build.gradle`.

#### Fabric

```groovy 
dependencies {
     modImplementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-fabric:${project.cpc_version}'
}
```

#### Forge

```groovy 
dependencies {
     modImplementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-forge:${project.cpc_version}'
}
```

### Multiplatform mod

If you are making a multi-platform mod, you need to add dependencies to the `build.gradle` of each `module`.

#### Common

```groovy 
dependencies {
     modImplementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore:${rootProject.cpc_version}'
}
```

#### Fabric

```groovy 
dependencies {
     modImplementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-fabric:${rootProject.cpc_version}'
}
```

#### Forge

```groovy 
dependencies {
     modImplementation 'com.github.TexTrueStudio.CrossPlatformCore:CrossPlatformCore-forge:${rootProject.cpc_version}'
}
```