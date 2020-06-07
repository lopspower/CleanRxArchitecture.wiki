The size of Android applications has been increasing for years.

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/size_app.png" width="500" height="310" />

To make your app as small as possible, you should enable shrinking option in your release build to remove unused code and resources. When enabling shrinking option, you also benefit from obfuscation which shortens the names of your app’s classes and members, and optimization which applies more aggressive strategies to further reduce the size of your app.

### ProGuard (Shrink, Optimize and Obfuscate)

Enable **D8 shrinker** on [**gradle.properties**](https://github.com/lopspower/CleanRxArchitecture/blob/master/gradle.properties)

```groovy
android.enableD8=true
```

**All proguard rules:**
-    [**model-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/model-rules.pro)
-    [**support-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/support-rules.pro)
-    [**apache-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/apache-rules.pro)
-    [**gson-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/gson-rules.pro)
-    [**okhttp3-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/okhttp3-rules.pro)
-    [**retrofit2-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/retrofit2-rules.pro)
-    [**stetho-rules.pro**](https://github.com/lopspower/CleanRxArchitecture/blob/master/proguard/stetho-rules.pro)

Defined on [**dependencies.gradle**](https://github.com/lopspower/CleanRxArchitecture/blob/master/dependencies.gradle):
```groovy
// PROGUARD
proguardFolder              = '../proguard/'
modelRules                  = proguardFolder + 'model-rules.pro'
supportRules                = proguardFolder + 'support-rules.pro'
apacheRules                 = proguardFolder + 'apache-rules.pro'
gsonRules                   = proguardFolder + 'gson-rules.pro'
okhttp3Rules                = proguardFolder + 'okhttp3-rules.pro'
retrofit2Rules              = proguardFolder + 'retrofit2-rules.pro'
stethoRules                 = proguardFolder + 'stetho-rules.pro'
```

Add on **Data** module:

```groovy
release {
    minifyEnabled true
    consumerProguardFiles modelRules, supportRules, apacheRules, gsonRules, okhttp3Rules, retrofit2Rules, stethoRules
}
```

Enable on **Presentation** module:

```groovy
release {
    signingConfig signingConfigs.release
    shrinkResources true
    minifyEnabled true
    proguardFiles getDefaultProguardFile('proguard-android-optimize.txt')
}
```

:warning: Don't forget to disable proguard when you run Android tests, that's why I setup a new buildType `debugTest` like this:

```groovy
debugTest {
    initWith(debug)
    minifyEnabled false
}
testBuildType 'debugTest'
```