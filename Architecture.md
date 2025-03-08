The main framework used in the project is Laravel, therefore the project has a monolith architecture. This edition we want to improve the maintainability of the system so we encourage you to think of long-term solutions. Laravel uses a lot of design patterns so make full use of them and incorporate others when you see fit. Here is a preview of the most used patterns in the application.

Keep in mind Laravel as a framework depends on a lot of different design patterns to keep the codebase organized, the ones that are mentioned below are actively used within the boundaries of the application. Laravel relies on other patterns as Facade and Service Providers, but the once explained above are actively worked with/implemented.

### MVC Pattern

The Model, View, Controller or MVC is a key design pattern that divides the software in three main parts. The __Model__ that is a representation of the application’s data and business logic. The __View__ that is the display layer and user interface. The __Controller__ that simply put acts as a mediator between the model and the view. Learn more about this design pattern [here](https://medium.com/@nnadichime04/laravel-mvc-architecture-explained-21e783dbbd14)

### Factory Pattern

The Factory pattern is a creational design pattern that is used to build object without showing the mechanism for the creation to the client. In the application, the factories are mostly used when it comes to testing or development. The factories are used with Faker objects that help in creating dummy data for the database while the testing/development process is going on. 

### Observer Pattern

Objects can subscribe to events and receive notifications when those events are triggered using Laravel’s Observer pattern. The objects that send notifications and the objects that receive them can be separated using this technique. Within the application there are three observers namely `BoothObserver`, `SpeakerObserver` and `TeamObserver` that once they detect a change within the object they observe, they fire off an event or in this case they just send out emails.
