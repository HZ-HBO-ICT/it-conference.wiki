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

### MVC Pattern

The Model, View, Controller or MVC is a key design pattern that divides the software in three main parts. The __Model__ that is a representation of the application’s data and business logic. The __View__ that is the display layer and user interface. The __Controller__ that simply put acts as a mediator between the model and the view. Learn more about this design pattern [here](https://medium.com/@nnadichime04/laravel-mvc-architecture-explained-21e783dbbd14)

### Factory Pattern

The Factory pattern is a creational design pattern that is used to build object without showing the mechanism for the creation to the client. In the application, the factories are mostly used when it comes to testing or development. The factories are used with Faker objects that help in creating dummy data for the database while the testing/development process is going on. 

### Observer Pattern

Objects can subscribe to events and receive notifications when those events are triggered using Laravel’s Observer pattern. The objects that send notifications and the objects that receive them can be separated using this technique. Within the application there are three observers namely `BoothObserver`, `SpeakerObserver` and `TeamObserver` that once they detect a change within the object they observe, they fire off an event or in this case they just send out emails.

# Codebase Overview

## Directory Structure

The directory structure that the project follows is the default one provided by Laravel. There are some additional folders that are not in the initial structure because they are scaffolded somewhere in the back of the app (`vendor` folder), hidden behind facades. They were created in order to carter to requirements that required overriding or adding functionality that was missing in the initial scaffold. Below is an overview of the key directories, highlighting their purpose and what you'll typically find inside them. 

- `.github`
  - Within the github folder, `workflows` folder can be found that contains the workflows for the GitHub actions.
    - `build.yml`: Workflow runs on every push and it builds the Laravel application and runs the unit/feature tests using PHPUnit.
    - `deploy.yml`: Workflow runs on push to a branch `release` and puts the website hosted on Strato in maintenance mode while building and releasing the new version of the conference website.
    - `main.yml`: Utilises PHP_CodeSniffer to check all PHP files within the repository on push on php files.
> ⚠️ **Warning:** Don't edit these when developing. Doing so results in a broken production pipeline. Only the lead developer and DevOps engineer are allowed to edit the workflows

- `app`
  - `Actions`: The folder action contains two subfolders with actions from Laravel Fortify and Laravel Jetstream. Using actions also known as single action classes help in achieving single responsibility and allows easier customisation amongst other characteristics of the actions.
    - `Fortify`: This folder contains user authentication methods provided by the Laravel Fortify package that comes hand in hand with Laravel Jetstream.
    - `Jetstream`: This folder contains methods that are automatically scaffolded when Jetstream is installed with the teams functionality.
  - `Console`: Directly within the folder there is a Kernel class that implements the ConsoleKernel interface.
    - `Commands`: The folder contains some functions that should not be accessible within the application, even to the content moderator.
  - `Events`: Events are part of Laravel's observer pattern.
  - `Http`: 
    - `Controllers`: The folder contains only controllers which as mentioned are the mediators between the Model and the views.
    - `Livewire`: This folder contains all the back-end logic of the Livewire components.
    - `Middleware`: The middlewares a way to filter the HTTP requests that are sent to the application.
  - `Listeners`: Listeners are the other part of the observer pattern.
  - `Exceptions`: Within that folder only the exception handler can be found.
  - `Mail`: In the mail folder only classes that are inheriting the `Mailable` can be found.
  - `Models`: The models is a representation of the application’s data and business logic.
  - `Notifications`: The notification classes support sending notifications through different channels.
  - `Observers`: Files within this folder also act as parts of the observer pattern.
  - `Policies`: Policies work as rules if a particular user should be able to access and/or modify a resource.
  - `Providers`: The service providers in Laravel allow to bind and register services, classes, and functionality.
  - `Views`: Within this folder all back-end logic of blade components can be found.

- `bootstrap`
  - This folder contains files that bootstrap the framework and configure autoloading.

- `config`
  - The folder contains configuration files for the framework itself as well as for different packages.

- `database`
  - `factories`: Within this folder factory files can be found that generate fake objects with dummy data for the database.
  - `migrations`: The migration files are blueprints/instructions on how to set up a table in the database.
  - `seeders`: The seeders are actually the files that insert data to the given table.

- `docs`
  - Long forgotten folder that contains some version of the database ERD.

- `public`
  - This is the front or public facing folder of the project.
    - `files`: Specific documents need to be public and are put in this folder.
    - `images`: All images that are used within the views of the website are within this folder.
    - `js`: The folder should only contain compiled and optimized JS files.

- `resources`
  - `css`: This folder contains CSS files that import tailwind as CSS framework and pure CSS code.
  - `fonts`: The folder contains the custom font that were installed for the application.
  - `js`: This directory is intended for storing the application's pure JavaScript source files.
  - `markdown`: This folder contains the text for privacy policy and terms and conditions.
  - `views`: Within this directory all of the views can be found.

- `routes`
  - The folder contain php files with all available routes within the application.

- `storage`
  - `app`: Whenever an user uploads a file in the application, the file gets saved within this folder.
  - `framework`: The framework uses this folder to save files that it generates like cache.
  - `logs`: The framework uses this folder to keep its logs.

- `tests`
  - The tests directory contain two types of tests - unit tests and feature tests.

---

Within the root folder of the project various configuration files can be found - environmental files, composer, npm, tailwind and others.

## Features within the project

The new edition of the conference website should contain all of the features below, that are currently present in the 2023 Edition. Some feature may have been missed on accident.

> Note: They will be listed/ordered in the approximate timeline in which they got developed.

### User Authentication

> ⚠️ **Warning:** Keep in mind that a lot of the Laravel Jetstream views are based on Livewire components.

Laravel Jetstream automatically scaffolds the login, two-factor login, registration, password reset, and email verification features. Under the hood of Laravel Jetstream's authentication is actually Laravel Fortify. In their essence most of the methods behind those routes are practically the same as the ones in a fresh installation. In order to see which features of Laravel Fortify are installed check the `config/fortify.php`. 

* There are significant changes in the __register__ method, because the registration for the conference requires more fields than just the basic ones that came with Laravel Jetstream - refer to `app/Actions/Fortify/CreateNewUser.php` to see the registration method. The participant or the user with least privileges has to fill in less data, then the user who is company representative, because the company representative has to fill data for the company. If the user is company representative in the `CreateNewUser.php` file, there is a section that creates a new team with the attribute of the company. Please, bear in mind that Team and Company in the context of the application refer to the same thing.

* The password validation rules are also updated, they are made stricter than the default ones that come with Laravel Fortify - refer to `app/Actions/Fortify/PasswordValidationRules.php`

* Overall there are three major registration routes that are accessible via the website (this does not include to the admin creation that is an artisan command). The three routes are as it follows:
  * __Participant__ : Since the participants are the most basic and least privileged user within the application, they just need to register by providing the needed data in the registration route and they'll have access to their MyHub part of the website.

  * __Company Representative__ : The company representative route follows the participant one with the exception that when registering it requires company data. When the representative registers they still will get access to their MyHub but it will be with limited features, because they will be awaiting approval of the content moderator. If the content moderator approves the company, the company representative will then gain access to all features that are recognised by this role - team management (adding and removing team members), company details and others. If they get rejected the company representative role will be dropped from this user and they'll simply become a participant.

  * __Invitation Route__ : The invitation route is accessible to the company representative and content moderator. Via the invitation route within the application the company representative selects a role either a speaker or booth owner, email and name of the person who will be in that role during the conference and they are invited to represent the company alongside the company representative. The content moderator on the other side can invite again via email with the name of the person, but they're able to invite only participants.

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

* If a participant wants to be a presenter, they need to request a presentation by filling out a form with the necessary details for the presentation.
* If a company wants to join the conference, the company representative requests that the company participates in the conference.
* If a company wants a booth, they request it.
* If a company wants to be sponsor, they request it.

All of those requests will be visible for the content moderator. The moderator is able to approve or reject the request. As of this edition, there is no feature that allows to explain why the request was rejected.

### Content Moderator dashboard

As already said in the System Architecture chapter since the content moderator is the role with the most privileges the functionalities that surround the content moderator dashboard are the following:  
- Overview - shows statistics like number of participants, companies, etc - approved and waiting for approval
- CRUD on the following resources
  - Room (more details below)
  - Company/Team
  - User
  - Presentation
  - Sponsorship
  - Booth
- Schedule Management (more about it below)

#### Room Management

Since all presentations within the conference have to take place in specific rooms, the content moderator has full CRUD abilities on the rooms. Only content moderators have access to this CRUD.

### Schedule Management

One of the features with the highest algorithmic complexity. The schedule manager works with four tables at the same time in order to create a programme. 

Based on an opening and closing that the content moderator manually creates, timeslots are generated with 5 minute break between them. The timeslots are lecture timeslots (30 mins) as well as workshop timeslots (85 mins). 

After the timeslots creation the content moderator is free to either manually assemble a programme or auto-generate one. The content moderator is free to change the auto-generated programme or the manually assembled one by selecting a presentation and moving timeslot/room. If there is a conflict the system will advise for it and ask if they really want to switch the presentations. 

If the state of the programme is not satisfactory the content moderator can reset the whole schedule and make it anew. The scheduler also shows how many presentations are still waiting for approval and the presentations that are approved but not scheduled. 

After the programme is finished and no further edits are expected the programme can be released. The system checks if there are no hanging presentations (approved but not scheduled) and if there are such, the content moderator must either schedule it or remove it from the system before proceeding.

Once the schedule is released people will be notified that now they are able to register for the presentations they want. After the final programme is released the content moderator still has some freedom over it, like last minute presentation cancelling - they can remove the presentation from the schedule or replace it with another. 

### Gold sponsor flow

There are some business rules for all of the companies one of them is that the companies may have only one presentation. The gold sponsor is an exception. The gold sponsor has 2 presentations, which complicates the business logic further. As of now for a normal company, the speaker who requested the presentation that got approved is the main speaker and automatically all other speakers added by the company become co-speakers. The gold sponsor flow is an exception, since they can have multiple presentations that complicates the situation further. 

### The HZ Team

The HZ team is also an exception to the general business rules for the company. The HZ team has the ability to have multiple presentations with multiple speakers. The HZ team was a last minute addition, therefore there may be unexpected behaviour. That functionality is granted to the company/team with the name "HZ University of Applied Sciences", which was in a matter of fact not seeded but manually added after the website was launched. Next year, this case should be carefully considered, developed and tested vigorously. 

## Database ERD
![most-recent-db](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/f6ca444a-d9c4-47cf-afb3-cdb89c4625f8)

# Development Practices

## Version Control
The classic GitFlow branching model was used. 
![image](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/32ca1021-956f-4215-91cf-b75262889d36)

### Branches
#### Forever branches
* Main - **protected**
* Development - **protected**

#### Temporary branches
##### Based on the branching model
* Feature - to develop new features that branches off the `development` branch 
* Release - help prepare a new production release; (from the `development` branch and must be merged back to both `development` and `main`)
* Hotfix - hotfix branches arise from a bug that has been discovered and must be resolved as soon as possible. Most of the time it is "quick and dirty" and can cause technical debt
##### Our own to make it more specific
* Bugfix -  branches arise from a bug that has been discovered and must be resolved UNLIKE the hotfix - it's not an urgent one. Most likely in `development` since it's not urgent. Branches off from `development` branch
* Rework/Refactor - branches that arise because of technical debt
* Test - branches for experimenting safely on them

### Naming conventions
All temporarily branches must be in the format: `<category/description-in-kebab-case>`
#### Category
The category references the type of development that the developer is going to do in the branch. It is based on the temporary branches.

Example: 
* Developer wants to create second factor authentication - **feature**
* Developer wants to fix bug in production - **hotfix** 
* Developer wants to fix bug in development - **bugfix**

#### Short description
The short description includes a short description what others should expect to see in the branch (short description of the user story/issue that is going to be implemented)

Example:
* `feature/two-factor-auth`
* `bugfix/dark-mode-rework`

### Merging and Pull Requests
Temporary branches will inevitably (unless cancelled) be merged in `development`. There MUST NOT be any direct merges to `main` from feature/bugfix/test etc. branches. There must be open a pull request for merging to `development`.

#### Pull requests
Pull requests are mandatory for each feature (and the rest of temp branches) in order to be accepted in `development`. Pull requests can be approved, returned for changes, etc. **1 reviewer minimum per pull request**. Each pull request must contain the following:

##### Title
Short description of what is being introduced - 'Feature - Second factor authentication'

##### Description
Reference the issue that this pull request will close. Details that the reviewer should know (or should be added to the documentation) before testing.

Link any issues that the pull request will close, by using the closing tags e.g. Closes #1 

Part for "What should be tested". Checkboxes with short description of the functionality that should be tested.

##### Development
Refer to the issue that this branch will close/is working on.

##### Reviewers
Add all team members if not specifically stated otherwise during meeting, stand-up, etc.

##### Labels
Match all labels of the issue it references. Add additional ones if you think that are necessary (technical debt, help wanted, etc.)

##### Milestone
Match the milestone to the one of the issue. It refers to the sprint.

## Coding standards

When it comes to the conventions, the project tried to match the Laravel conventions. You can find some of them [here](https://webdevetc.com/blog/laravel-naming-conventions/)

## Testing

Unfortunately most of the testing was done manually, not with unit/feature testing. The testing was done before approving a pull request to be merged in `development`. However, for the next edition, a lot more attention must be paid to the unit testing.

# Deployment Process
[Space for deployment steps, ci/cd pipeline]

# Future Considerations

The issues that will definitely need to be resolved will further be developed in a different document.

