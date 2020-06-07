<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/clean_archi.png" width="700" height="668" />

## Domain

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/domain.png" width="300" height="201" align="right" />

The Domain module doesn't know Android. It's purely Java/Kotlin. We use this module to define the business aspect of your application: data models, usecases and interfaces of our Repositories. This module knows neither data nor presentation.

- [**Model**](https://github.com/lopspower/CleanRxArchitecture/tree/master/domain/src/main/kotlin/com/mikhaellopez/domain/model): Kotlin data class so that the object is immutable. No dependencies such as parsing (GSON) or database (Room) annotations are needed to detach these models from everything else.

- [**UseCase**](https://github.com/lopspower/CleanRxArchitecture/tree/master/domain/src/main/kotlin/com/mikhaellopez/domain/usecases): These objects allow you to execute specific actions. It is necessary that the logic of the manipulation of your data is here but not the way or the techno that you will use to do it which it will be defined in the implementation of your repositories.
For example: if I am connected I get the data from the web service, then I save it in cache and I return the data from the cache. If I am not connected I return the cached data. If there is no data in cache I return an error to prevent that the user is not connected.

- [**Repository**](https://github.com/lopspower/CleanRxArchitecture/tree/master/domain/src/main/kotlin/com/mikhaellopez/domain/repository): These are the DataRepository interfaces which will then be implemented in data. They are defined here for usecases to use. They include all possible data manipulation actions.

> 👀 You can check the domain module here: [**domain**](https://github.com/lopspower/CleanRxArchitecture/tree/master/domain/src/main/kotlin/com/mikhaellopez/domain)

## Data

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/data.png" width="300" height="423" align="right" />

The data module is defined such as an Android library in your project. You can find the following packages:

- [**Net**](https://github.com/lopspower/CleanRxArchitecture/tree/master/data/src/main/java/com/mikhaellopez/data/net): It allows you to manage the consumption of your web services. In this example we use Retrofit and GSON. It is therefore also necessary to define all the DTOs which represent the data classes of all the objects in response to your web services with GSON annotations.

- [**Persistence**](https://github.com/lopspower/CleanRxArchitecture/tree/master/data/src/main/java/com/mikhaellopez/data/persistence): It allows you to manage the way in which you will manage the backup of your data in your application. In this example we use Room. In the same way as for DTOs we must also define the Entities of all the objects that we will save in DB.

- [**Mapper**](https://github.com/lopspower/CleanRxArchitecture/tree/master/data/src/main/java/com/mikhaellopez/data/mapper): It allows you to transform your DTO into a Model and your Model into an Entity.

- [**DataRepository**](https://github.com/lopspower/CleanRxArchitecture/tree/master/data/src/main/java/com/mikhaellopez/data/repository): This class is the most important in the whole module. It is in this that we will define the technical logic of the manipulation of our data with the set of classes that we have just presented. If we make the choice to modify the technical behavior (for example change library for the consumption of webservices) all the logic will be found in this class and will allow not to modify the rest of our application.

> 👀 You can check the data module here: [**data**](https://github.com/lopspower/CleanRxArchitecture/tree/master/data/src/main/java/com/mikhaellopez/data)

## Presentation

<img src="https://github.com/lopspower/CleanRxArchitecture/blob/master/preview/presentation.png" width="300" height="423" align="right" />

The presentation module is the module intended for displaying and managing the views of your application. This is your main module: application module. He knows the other two data and domain modules.<br/>
This module mainly contains what are called scenes: which represents each screen of your application. In this architecture we use **MVI** (Model View Intent) for each scene.

> 👀 You can check the data presentation here: [**presentation**](https://github.com/lopspower/CleanRxArchitecture/tree/master/presentation/src/main/java/com/mikhaellopez/presentation)

Each scene is composed of:
- **Activity**: mostly contains a toolbar and a container to display a fragment.
- **Fragment**: contains the content of our screen. Each scene contains a fragment to allow you to easily manage a future tablet version if necessary. It is not mandatory but rather recommended.
- **View**: interface with all the intents (interactions) available in our scene and a `render` function to allow sending a ViewModel to our scene.
- **ViewModel**: it represents the state of our screen.
- **Presenter**: it is attached to our view and will thus be able to listen to the different actions, the treaties and return the state of our screen in the form of ViewModel.

In our architecture our **Fragment** inherits from **View** and thus implements each action in the form of **Rx** events. So we attach our **Presenter** to our **View** to start listening to the interactions. And finally, we implement the render function which will be called by our presenter to return the state of our screen.<br/>
**MVI** is very similar to **MVP** but its biggest advantage is that it contains only one entry point. We only call our **Presenter** once to attach to it. This detail greatly facilitates unit and UI testing.

> 👀 You can check a sample of scene here: [**repo scene**](https://github.com/lopspower/CleanRxArchitecture/tree/master/presentation/src/main/java/com/mikhaellopez/presentation/scenes/repo)