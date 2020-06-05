Type | Name
---- | ----
**Logs** | [**Timber**](https://github.com/lopspower/CleanRxArchitecture/wiki/Debug-Tools#timber)
**HTTP requests** | [**Chuck**](https://github.com/lopspower/CleanRxArchitecture/wiki/Debug-Tools#chuck)
**Database Inspector** | [**Stetho**](https://github.com/lopspower/CleanRxArchitecture/wiki/Debug-Tools#stetho)
**Dependencies version** | [**Gradle versions plugin**](https://github.com/lopspower/CleanRxArchitecture/wiki/Debug-Tools#plugin-gradle-versions)
**Log Unit Tests** | [**Gradle test logger plugin**](https://github.com/lopspower/CleanRxArchitecture/wiki/Debug-Tools#plugin-gradle-test-logger)

## [**Timber**](https://github.com/JakeWharton/timber):

Don't forget to **remove your debug logs** on your application in **production**. You probably already know this library, if it's not the case I strongly invite you to use it.

## [**Chuck**](https://github.com/jgilfelt/chuck):

Chuck is a simple in-app **HTTP inspector** for **Android OkHttp clients**. Chuck intercepts and persists all HTTP requests and responses inside your application. It also provides UI for inspecting their content.

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/chuck.gif" width="300" height="533" />

## [**Stetho**](https://github.com/facebook/stetho):

Stetho is a powerful library created by **Facebook** with many tools. I mainly use it when I need to analyze the **database**.

To do this, inspect your device on chrome with the following link: **chrome://inspect/#devices**

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/stetho.png" width="700" height="435" />

However, since **version 4.0 of Android Studio** we are lucky to have a [**Database Inspector**](https://developer.android.com/studio/preview/features#database-inspector) tool directly integrated into the IDE which allows us to do the same but more easily:

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/database_inspector.png" width="900" height="312" />

## Plugin [**Gradle versions**](https://github.com/ben-manes/gradle-versions-plugin):

This is probably the plugin I use the most. It allows in a command line to check that the libraries currently used in the application are up to date.

```groovy
 ./gradlew dependencyUpdates
```

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/gradle_deps_plugin.png" width="400" height="526" />

You can also configure the update strategy to keep only release versions this way:

```groovy
dependencyUpdatesStrategy = {
    componentSelection { rules ->
        rules.all { ComponentSelection selection ->
            boolean rejected = ['alpha', 'beta', 'rc', 'cr', 'm'].any { qualifier ->
                selection.candidate.version ==~ /(?i).*[.-]${qualifier}[.\d-]*/
            }
            if (rejected) {
                selection.reject('Release candidate')
            }
        }
    }
}
```

## Plugin [**Gradle test logger**](https://github.com/radarsh/gradle-test-logger-plugin):

Last but not least, this plugin improves the **display** of your **unit test results**.<br/>
It is very practical especially when you have to **analyze the results in CI**.

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/gradle_test_logger.png" width="700" height="488" />