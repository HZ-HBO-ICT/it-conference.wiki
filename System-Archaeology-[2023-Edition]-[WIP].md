This document will be the starting point for elicitation gathering for the new edition of the conference website. Over here a summary can be found of the website for the 2023 edition. This, except a starting point for elicitation gathering, can also act as a starting point for the new documentation for the 2024 edition of the "We are in IT together" website. 

# Overview
## Purpose and Goal
The purpose of the website for the IT Conference at its core was and still is to be a place in which all the information about the conference can be kept so that it is the single asset needed to be able to organise the conference. For the regular user the conference website was the place which they used to register for the presentations, while for the content moderators it was the place that allowed them to have a clear overview of all on-going matters like - presentation requests, new companies, booth requests and others that will be described in detail below.

## Technology Stack
* For the development of the application the full-stack web framework [Laravel](https://laravel.com/) was used. 
* [Docker](https://www.docker.com/) was used for the working environment, because of the containerisation abilities that it provides. Working with Laravel and Docker was made easier thanks to [Laravel Sail](https://laravel.com/docs/10.x/sail) an interface for interacting with Laravel's default Docker development environment without requiring previous Docker knowledge.
* [Laravel Livewire](https://livewire.laravel.com/) is a full-stack framework for Laravel that makes building dynamic interface simple without leaving the comfort of Laravel
* JavaScript is used for some elements that did not require a back-end logic (e.g. The counter on the landing page)
* [Tailwind CSS](https://tailwindcss.com/) is an atomic utility-first CSS framework

### Packages
* [Laravel Jetstream](https://jetstream.laravel.com/introduction.html) is a starter kit for Laravel that creates a default dashboard application, supporting user authentication (Laravel Forge) and providing the Teams functionality. The Teams functionality in the context of the conference website actually refers to the __companies__. Whenever in the documentation it is written teams and/or companies you should be aware that both refer to the same thing.

* [Laravel Permissions](https://spatie.be/index.php/docs/laravel-permission/v6/introduction) is a package developed by Spatie that allows for permission management based on roles. While Jetstream also supports permission/role management there is a difference in the way they are handled within the application. Jetstream's role management is used for managing roles within a team itself, while the Spatie role management is used for managing roles globally in the application. 

* [Laravel Image Optimiser](https://github.com/spatie/laravel-image-optimizer) is a package again developed by Spatie that allows for image compression when uploading an image. While the image upload in the application is done with Livewire, the optimization behind it (i.e. the compressing of the photo to save space) is done using this package

## Architecture summary
Since the main framework used in the project is Laravel, the project has a monolith architecture. Laravel uses a lot of design patterns but the ones that are actively worked with will be mentioned later in the document.

# Environment Setup
## Prerequisites
Since the application uses Docker, the development environment must be in Linux for optimal performance and compatibility with Laravel Sail; either use native Linux or use [WSL](https://learn.microsoft.com/en-us/windows/wsl/filesystems). Installing a Linux distribution also will be needed - the most used one during the development process was Ubuntu, but it is still a personal preference. NPM/Node should also be present on the distro as of this version.

## Configuration and Installation
Since Laravel Sail takes on most of the configuration and installation of the project, the following steps need to be taken in order to install.

1. Clone the repository (https://github.com/HZ-HBO-ICT/it-conference.git) onto your local machine (on the WSL)
2. Open PHPStorm (or the editor of choice) in remote development in the WSL and find the folder
3. Run in the root folder of the project 
```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs
```
4. Install the NPM packages - `npm install`
5. Set up the environment variables - `cp .env.example .env`
6. Add the app key - `./vendor/bin/sail artisan key:generate` 
7. After the dependencies are installed run `./vendor/bin/sail up -d`
8. After the creation of the containers run `./vendor/bin/sail artisan migrate`
9. Run `npm run dev`

### Possible complications 
- __Incorrectly set permissions__

This issue may be encountered after installing the application and trying to access it through the browser. It can be something along the lines of:
> The stream or file "/var/www/html/storage/logs/laravel.log" could not be opened in append mode: Failed to open stream: Permission denied

In order to fix this run `chmod -R 777 storage bootstrap/cache`. This issue might even occur when the artisan commands are used via sail. If that occurs, try granting only the permissions only to the specified directories.

- __Setting an alias__

Instead of using every time `./vendor/bin/sail` this can be shorten by using an alias - `alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'`. This way the commands will shorten (e.g. `sail up -d`)

# System Architecture

## Overall System Cores

The diagram below is a very brief and simplified overview of the system and the points of biggest interest in the software itself.

![Picture1](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/ad6945a0-db05-4049-8bf6-d28292227e99)

The project can roughly be split in 5 cores that are always interconnected, so no matter which core is being discussed, it should be kept in mind that it affects the rest and vice versa. They are dependent on each other and an error/issue that is born for example in companies can affect the schedule since the project is built with a monolith architecture.

### Participants core
The participants part of the system is the simplest part of the whole architecture because this part is also the one with least features. The only thing that a participant is able to do (except signing up) is managing their profile, requesting presentation (which would imply changing the role from participant to participant AND speaker) and signing up for a presentation when the schedule is released. This all is handled in the area of the website dubbed and referred within the development team as the Hub/MyConference/MyHub area.

### Speakers core
The speakers functionality of the system is accessible only by the users that have acquired the speaker role. Those users except the basic participant features that were described above, have features for their presentation. Users who are speakers are able to edit details about their presentation till a specific deadline and upload slides.

### Companies core
The companies part of the project is extremely complicated because it contains a lot of features with a lot of business logic behind and permission management. The roles within a company are Company Representative, Booth owner and Speaker. 

The most privileged role within the company is the Company Representative. The company representative is the one who registers the company and is the one approved by the content moderator. The representative has the ability to change details of the company, to request booth or sponsorship and handle their team. Handling the team means that they are allowed to invite other people to join them in representing the company during the conference in an explicitly specified role - Booth Owner or Speaker (or remove them for that matter). The representative can also be a speaker and request a presentation.

The speakers of the company is a really complex feature, because once a speaker requests a presentation and it gets approved, that speaker becomes a main speaker and automatically assigns the rest of the speakers as co-speakers. That process is a little different when it comes to the gold sponsor.

The booth owner is a part of the company, but it the simplest role, they are virtually a participant but within a company, so the only extra thing they can do that a normal participant cannot do is viewing details of the company.

There is a lot of business logic that comes with the companies core, especially when it comes to the gold sponsor, but that will be discussed further in code overview.

### Content Moderator core

The most privileged role is the content moderator, therefore the functionality that the moderator has is the functionality with most freedom and power. The content moderator is able to see all users, sponsors, rooms, companies, speakers and presentation. They have a CRUD for all of the resources mentioned before.

The content moderator has to review the companies before accepting them to the conference. 

The moderator has to take a decision for the requests that companies and participants have sent out.

### Schedule core

The scheduling system is available to the content moderator. The content moderator is required to add rooms that would be used during the conference. Also the content moderator is required to add an opening and closing of the event. After those prerequisites are in place the schedule can be created. Timeslots are generated and the content moderator can decide to schedule all of the presentations by hand or using the auto-generated schedule. 

After the schedule is set in stone, the schedule can be released to the public. This means that everyone would be able to see the program and register for presentations of their choice. The opening and closing would be automatically be appended to everyone's schedule.

The features that are shown above and mentioned will be explained in detail in the Codebase overview.

## Design Patterns

Laravel as a framework depends on a lot of different design patterns to keep the codebase organized, the ones that are mentioned below are actively used within the boundaries of the application. Laravel relies on other patterns as Facade and Service Provider, but the once explained above are actively worked with/implemented.

## MVC Pattern

The Model, View, Controller or MVC is a key design pattern that divides the software in three main parts. The __Model__ that is a representation of the application’s data and business logic. The __View__ that is the display layer and user interface. The __Controller__ that simply put acts as a mediator between the model and the view. Learn more about this design pattern [here](https://medium.com/@nnadichime04/laravel-mvc-architecture-explained-21e783dbbd14)

## Factory Pattern

The Factory pattern is a creational design pattern that is used to build object without showing the mechanism for the creation to the client. In the application, the factories are mostly used when it comes to testing or development. The factories are used with Faker objects that help in creating dummy data for the database while the testing/development process is going on. 

## Observer Pattern

Objects can subscribe to events and receive notifications when those events are triggered using Laravel’s Observer pattern. The objects that send notifications and the objects that receive them can be separated using this technique. Within the application there are three observers namely `BoothObserver`, `SpeakerObserver` and `TeamObserver` that once they detect a change within the object they observe, they fire off an event or in this case they just send out emails.

# Codebase Overview

## Directory Structure

The directory structure that the project follows is the default one provided by Laravel. There are some additional folders that are not in the initial structure because they are scaffolded somewhere in the back of the app (`vendor` folder), hidden behind facades. They were created in order to carter to requirements that required overriding or adding functionality that was missing in the initial scaffold. Below is an overview of the key directories, highlighting their purpose and what you'll typically find inside them. 

`.github`

&emsp; Within the github folder, `workflows` folder can be found that contains the workflows for the GitHub actions. <br>
&emsp; The `build.yml` workflow runs on every push and it builds the Laravel application and runs the unit/feature tests using PHPUnit. <br>
&emsp; The `deploy.yml` workflow runs on push to a branch `release` and puts the website hosted on Strato in maintenance mode while building and releasing the new version of the conference website <br>
&emsp; The `main.yml` utilises PHP_CodeSniffer to check all PHP files within the repository on push on php files. 

`app`

&emsp; `Actions` <br>
&emsp; The folder action contains two subfolders with actions from Laravel Fortify and Laravel Jetstream. Using actions also known as single action classes help in achieving single responsibility and allows easier customisation amongst other characteristics of the actions. 

&emsp; &emsp; `Fortify`<br>
&emsp; &emsp; This folder contains user authentication methods provided by the Laravel Fortify package that comes hand in hand with Laravel Jetstream. The folder contains actions for creating a new user, resetting password, updating password and updating user information. It comes as well with a trait for the password rules. Those actions are later called either by a controller or by Livewire component. The actions were modify to match the registration details needed.

&emsp; &emsp; `Jetstream`<br>
&emsp; &emsp; This folder contains methods that are automatically scaffolded when Jetstream is installed with the teams functionality. The methods are for creating a team and team management like adding team member and removing a team member as well as editing details. Jetstream also adds the functionality to delete user and invite team members via email. The actions were modified in order to match the updated team/company details.

&emsp; `Console` <br>
&emsp; Directly within the folder there is a Kernel class that implements the ConsoleKernel interface. The Kernel is used when you interact with your application from the command line. If you use artisan, or when a scheduled job is processed. For example a job is scheduled to delete all read notifications daily. 

&emsp; &emsp; `Commands`<br>
&emsp; &emsp; The folder contains some functions that should not be accessible within the application, even to the content moderator. The functions within that folder are only accessible via the terminal and the only person who can call them is the DevOps/Ops engineer. They are functions that modify the production database with special data for special cases.

&emsp; `Events` <br>
&emsp; Events are part of Laravel's observer pattern. They go hand in hand with Listeners. Whenever an event is fired off the listener detects it and handles it. The only event in the system is the final programme release that as soon as it fires off, it sets the current state of the conference in enrolment state.

&emsp; `Http`

&emsp; &emsp; `Controllers`<br>
&emsp; &emsp; The folder contains only controllers which as mentioned in the System Architecture point are the mediators between the Model (which act as the Data layer) and the views (the user interface). There is a subfolder `ContentModerator` that contains CRUD controllers that provide the moderator abilities to modify the data in the database.

&emsp; &emsp; `Livewire`<br>
&emsp; &emsp; This folder contains all the back-end logic of the Livewire components. Not all of the livewire components have a complicated business logic, there are a few that only have render as a function in their back-end files.

&emsp; &emsp; `Middleware`<br>
&emsp; &emsp; The middlewares a way to filter the HTTP requests that are sent to the application, for example if a route has a middleware for authenticated user, all unauthenticated requests will be filtered out and redirected to a route that is accessible without authentication. However if the user is authenticated they'll be granted access to the resource they're trying to access. There are different middlewares within the application most of them are out-of-the-box provided by Laravel. There is Content Moderator Middleware that checks if the user is content moderator and that middleware is put 

&emsp; `Listeners` <br>
&emsp; Listeners are the other part of the observer pattern, whenever a specific event is fired, if the listener is attuned to it, the listener will catch that the event is fired and handle it. Refer to the `Events` point to read the example. 

&emsp; `Exceptions` <br>
&emsp; Within that folder only the exception handler can be found that is not modified from the one that was initially created with the fresh Laravel installation.

&emsp; `Mail` <br>
&emsp; In the mail folder only classes that are inheriting the `Mailable` can be found. These classes only contain function that sets their title (subject) and the content. The content being in a markdown format which can be found in `Views`.

&emsp; `Models` <br>
&emsp; As said in the System Architecture point the models is a representation of the application’s data and business logic. All models used within the application can be found within this folder and in the files except business logic, there also can be found the relationship between models (the relationship between the tables in the database).

&emsp; `Notifications` <br>
&emsp; The notification classes support sending notifications through different channels. Most if not all of the notifications within the project are set to be sent either via mail, database (so whenever the user open their application they'll see it on their main) or both. Notifications are sent out for updates to the conference - e.g. a new company will be joining - everyone is notified; a booth is rejected - only the company is notified.

&emsp; `Observers` <br>
&emsp; Above this point there were two points talking about Events and Listeners and how they are implementation of the observer design pattern. The files within this folder also act as parts of the observer pattern but they observe a specific resource and its state - for example the booth and if it's updated.

&emsp; `Policies` <br>
&emsp; Policies as simplest explanation work as rules if a particular user should be able to access and/or modify a resource. Multiple functions can be created to handle different operations with the resource. They are basically an authorisation rule alongside the Gates. Very few policies are used like for presentations and teams. When a policy is created it should be registered within the `AuthServiceProvider` (see Laravel docs for Policies).

&emsp; `Providers` <br>
&emsp; The service providers in Laravel allow to bind and register services, classes, and functionality with Laravel's service container. It serves as the central place for configuring service classes, middleware, event listeners, and other functionalities. It allows modification to the core of the Laravel. Within the folder all service providers can be found - native for the framework and added ones by packages like Jetstream. 

&emsp; `Views` <br>
&emsp; Within this folder all back-end logic of blade components can be found. They are different with the Livewire ones because their technology is completely different. Most of the files contain constructor for all the data that would be needed for the component and a render function to actually show the component

`bootstrap`<br>
&emsp; This folder contains files that bootstrap the framework and configure autoloading. It includes the `app.php` file that bootstraps the application by initializing the service container, and the cache folder which holds various framework-generated files for optimization purposes, such as configuration and route caching for faster application performance.

`config`<br>
&emsp; The folder contains configuration files for the framework itself as well as for different packages. The configurations come with the packages and are rarely modified and if they're modified it is based on the documentation of the package. Most of the time there are additional features that are hidden with comments that once the comments are removed those features are installed as well. Refer to the documentation of the package/Laravel if modification of the config files is required.

`database`

&emsp; `factories`<br>
&emsp; As explained in the System Architecture Laravel uses Factory design pattern. Within this folder factory files can be found that generate fake objects with dummy data for the database for the development/testing process. The fake data is generated by using a special Faker class. The factories are not used in the production environment as of now.

&emsp; `migrations`<br>
&emsp; The migration files are blueprints/instructions on how to set up a table in the database. Most of the migrations are tied to a Model so basically a migration is setting fields/attributes for a specific model. A migration file is most of the time created alongside a Model. When a table that is planned in the migration file needs to be implemented to the database it needs to be migrated and most of the time it is using `artisan`.

&emsp; `seeders`<br>
&emsp; While the factories created dummy data and the migrations created the tables themselves, the seeders are actually the files that insert data to the given table. That data can be dummy data for testing/developing and can be achieved by calling a factory or it can be an actual data that would be used in production (for example the sponsor tiers).

`docs`<br>
&emsp; Long forgotten folder that contains some version of the database ERD. 

`public`<br>
&emsp; This is the front or public facing folder of the project. All items within this folder are visible to the public, so only data that should be accessible to the public should be there.

&emsp; `files` <br>
&emsp; Specific documents need to be public and are put in this folder for example the sponsorship package.

&emsp; `images` <br>
&emsp; All images that are used within the views of the website are within this folder

&emsp; `js` <br>
&emsp; The folder should only contain compiled and optimized JS files.

`resources`

&emsp; `css` <br>
&emsp; This folder contains CSS files that import tailwind as CSS framework and pure CSS code for which Tailwind couldn't suffice in one way or another.

&emsp; 'fonts' <br>
&emsp; The folder contains the custom font that were installed for the application

&emsp; `js` <br>
&emsp; This directory is intended for storing the application's pure JavaScript source files. The difference with the public one is that the public one contains the compiled js.

&emsp; `markdown` <br>
&emsp; This folder contains the text for privacy policy and terms and conditions.

&emsp; `views` <br>
&emsp; Within this directory all of the views can be found. 

`routes` <br>
The folder contain php files with all available routes within the application and currently the only one that is used is the `web.php`

`storage`

&emsp; `app` <br>
&emsp; Whenever an user uploads a file in the application whether it is an image or a pdf, the file gets saved within this folder, more specifically in subfolder `public` that is created by using a symbolic link to the `public` folder that was mentioned above.
 
&emsp; `framework` <br>
&emsp; The framework uses this folder to save files that it generates like cache, temporary database, views converted to pure php files and others that optimize the framework.

&emsp; `logs` <br>
&emsp; The framework uses this folder to keep its logs.

`tests` <br>
&emsp; The tests directory contain two types of tests - unit tests and feature tests. Within the two distinct sub-directories it keeps them separated from one another. Roughly put unit tests are made to ensure that a particular method (or a unit) of a class performs a set of specific tasks. While functional tests are written from the user's perspective. They ensure that the system is functioning as users are expecting it to.

---

Within the root folder of the project various configuration files can be found - environmental files, composer, npm, tailwind and others.

## Features within the project

> Note: They will be listed/ordered in the approximate timeline in which they got developed.

### User Authentication

> ⚠️ **Warning:** Keep in mind that a lot of the Laravel Jetstream views are based on Livewire components.

Laravel Jetstream automatically scaffolds the login, two-factor login, registration, password reset, and email verification features. Under the hood of Laravel Jetstream's authentication is actually Laravel Fortify. You can see all routes provided by Laravel Forify below. In their essence most of the methods behind those routes are practically the same as the ones in a fresh installation. In order to see which features of Laravel Fortify are installed check the `config/fortify.php`. 

* There are significant changes in the __register__ method, because the registration for the conference requires more fields than just the basic ones that came with Laravel Jetstream - refer to `app/Actions/Fortify/CreateNewUser.php` to see the registration method. The participant or the user with least privileges has to fill in less data, then the user who is company representative, because the company representative has to fill data for the company. If the user is company representative in the `CreateNewUser.php` file, there is a section that creates a new team with the attribute of the company. Please, bear in mind that Team and Company in the context of the application refer to the same thing.

* The password validation rules are also updated, they are made stricter than the default ones that come with Laravel Fortify - refer to `app/Actions/Fortify/PasswordValidationRules.php`

### Profile Management
Laravel Jetstream automatically scaffolds profile management features like two-factor authentication, browser sessions overview, deletion of the account changing password, email, name, profile photo. These features are furthered developed in the application as it now allows the user to have emailing preferences. The profile management should not be confused with the company management.

### Principle of Least Privilege and Roles
The user roles in this version of this edition is a little complicated because of the way the roles are handled. There are two completely separate mechanisms that are responsible for the user roles which raises the level of complication.

* Laravel Permissions (Spatie) - this is a package that helps with handling roles and permissions within the app. The roles within the application that are handled by this package are: Participant, Speaker, Company Representative and Content Moderator.

* Laravel Jetstream - this package also supports team creation and management. Since in the beginning of the conference we started our Company/Team management based on this package, within this package there are also roles, with the difference that they're inner (team/company) roles. Those roles are Company Representative, Speaker and Booth Owner.

Simply put Laravel Permisions' roles were used like global roles and Laravel Jetstream's roles were used locally (within a company).

This design choice brings additional level of complication when it comes to the principle of least privilege and the creation of policies. To make matters even more complicated, Laravel Permission allows for multiple roles for each user. So if a user that is initially a participant, gets a speaker role, it means that in the system it is reflected that the user is both participant and speaker.

Most of the methods/functions check if the user has permissions to use them (if the role matches) in the functions themselves. Policies are used sparingly only for three resources - Presentations, Team and User. In the future it would be better if most of the user authorisation is based around policies. 

One more way to authorise the user is through custom middleware that checks if the user is content moderator - `ContentModeratorMiddleware`.

### Team/Company Management

Laravel Jetstream also allows the application to be scaffolded to support team creation and management. Early in the testing/playing around with the available tools, it was discovered that it covered quite well the foundation for a company. After adding additional fields that were mandatory for a company, the resource quickly was modified in a way to match the need.

> ⚠️ **Warning:** In the document company and team refer to the same resource

Jetstream allowed to create a company quite easily by simply modifying the original flow for creating a team only additionally adding the needed fields. Jetstream includes actions like `CreateTeam`, `UpdateTeamName`, `DeleteTeam` which also got modified to match the company case.

Jetstream also came with a set of methods related to the user in relation to the team resource and vice versa that were used throughout the whole application. For example it allowed Member management for the team owner (or the company representative).

#### Member Management
Each team owner had the ability to add members to their team. An invitation email would be sent to their email, inviting them to register to the application as a part of the team. That invitation also included what their team role would be (please refer to the point above if there is any confusion). It as well allowed to remove team members.

### Requests
Core feature of the software is the ability to make requests for the conference. 

* If a participant wants to be a presenter, they need to request a presentation.
* If a company wants to join the conference, the company representative requests that the company participates in the conference.
* If a company wants a booth, they request it.
* If a company wants to be sponsor, they request it.

All of those requests will be visible for the content moderator. The moderator is able to approve or reject the request. As of this edition, there is no feature that allows to explain why the request was rejected.

