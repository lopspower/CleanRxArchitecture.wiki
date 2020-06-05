Type | Name
---- | ----
**Android Instrument Test** | [**AndroidXTest**](https://developer.android.com/jetpack/androidx/releases/test) (Runner, JUnit, Rules) / [**Espresso**](https://developer.android.com/training/testing/espresso) (Core, Intents, Contrib)

## Room Database:

To really test the database of your application, you need to use instrumental tests to launch the application and create the database. Each test creates a database and deletes it at the end. It is easily implemented with [Room](https://developer.android.com/training/data-storage/room).

👀 You can check a full example here: [**RepoDaoTest.kt**](https://github.com/lopspower/CleanRxArchitecture/blob/master/data/src/androidTest/java/com/mikhaellopez/data/persistence/dao/RepoDaoTest.kt)

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/android_test_data.png" width="600" height="154" />

## UI & UseCase Test:

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/android_test.gif" width="200" height="355" align="right" />

This architecture, in particular with **MVI**, makes it very easy to test your views. To do this, simply send a **ViewModel** to your view and check that the graphic elements (and only them) are clearly visible there with [Espresso](https://developer.android.com/training/testing/espresso).

👀 You can check a full example here: [**RepoActivityTest.kt**](https://github.com/lopspower/CleanRxArchitecture/blob/master/presentation/src/androidTest/java/com/mikhaellopez/presentation/scenes/repo/RepoActivityTest.kt), [**RepoRobot.kt**](https://github.com/lopspower/CleanRxArchitecture/blob/master/presentation/src/androidTest/java/com/mikhaellopez/presentation/scenes/repo/RepoRobot.kt)

After visually testing each screen you must test their sequence (use cases).<br/>
Just use the same **Robot** in each scene to trigger interactions and navigate from screen to screen.

👀 You can check a full example here: [**AppUseCaseTest.kt**](https://github.com/lopspower/CleanRxArchitecture/blob/master/presentation/src/androidTest/java/com/mikhaellopez/presentation/scenes/AppUseCaseTest.kt)

I also invite you to watch and use function extensions of the example project to facilitate your UI tests with Expresso: [**EspressoExtension.kt**](https://github.com/lopspower/CleanRxArchitecture/blob/master/presentation/src/androidTest/java/com/mikhaellopez/presentation/extensions/EspressoExtension.kt)

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/android_test_presentation.png" width="600" height="202" />