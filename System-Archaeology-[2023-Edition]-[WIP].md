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
The diagram below is a very brief and simplified overview of the system and the points of biggest interest in the software itself.

![Picture1](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/ad6945a0-db05-4049-8bf6-d28292227e99)

The project can roughly be split in 5 cores that are always interconnected, so no matter which core is being discussed, it should be kept in mind that it affects the rest and vice versa. They are dependent on each other and an error/issue that is born for example in companies can affect the schedule since the project is built with a monolith architecture.

## Participants core
The participants part of the system is the simplest part of the whole architecture because this part is also the one with least features. The only thing that a participant is able to do (except signing up) is managing their profile, requesting presentation (which would imply changing the role from participant to participant AND speaker) and signing up for a presentation when the schedule is released. This all is handled in the area of the website dubbed and referred within the development team as the Hub/MyConference/MyHub area.

## Speakers core
The speakers functionality of the system is accessible only by the users that have acquired the speaker role. Those users except the basic participant features that were described above, have features for their presentation. Users who are speakers are able to edit details about their presentation till a specific deadline and upload slides.

## Companies core
The companies part of the project is extremely complicated because it contains a lot of features with a lot of business logic behind and permission management. The roles within a company are Company Representative, Booth owner and Speaker. 

The most privileged role within the company is the Company Representative. The company representative is the one who registers the company and is the one approved by the content moderator. The representative has the ability to change details of the company, to request booth or sponsorship and handle their team. Handling the team means that they are allowed to invite other people to join them in representing the company during the conference in an explicitly specified role - Booth Owner or Speaker (or remove them for that matter). The representative can also be a speaker and request a presentation.

The speakers of the company is a really complex feature, because once a speaker requests a presentation and it gets approved, that speaker becomes a main speaker and automatically assigns the rest of the speakers as co-speakers. That process is a little different when it comes to the gold sponsor.

The booth owner is a part of the company, but it the simplest role, they are virtually a participant but within a company, so the only extra thing they can do that a normal participant cannot do is viewing details of the company.

There is a lot of business logic that comes with the companies core, especially when it comes to the gold sponsor, but that will be discussed further in code overview.

## Content Moderator core

The most privileged role is the content moderator, therefore the functionality that the moderator has is the functionality with most freedom and power. The content moderator is able to see all users, sponsors, rooms, companies, speakers and presentation. They have a CRUD for all of the resources mentioned before.

The content moderator has to review the companies before accepting them to the conference. 

The moderator has to take a decision for the requests that companies and participants have sent out.

## Schedule core

The scheduling system is available to the content moderator. The content moderator is required to add rooms that would be used during the conference. Also the content moderator is required to add an opening and closing of the event. After those prerequisites are in place the schedule can be created. Timeslots are generated and the content moderator can decide to schedule all of the presentations by hand or using the auto=generated schedule. 

After the schedule is set in stone, the schedule can be released to the public. This means that everyone would be able to see the program and register for presentations of their choice. The opening and closing would be automatically be appended to everyone's schedule.

The features that are shown above and mentioned will be explained in detail in the Codebase overview.

# Codebase Overview

## User Authentication

> ⚠️ **Warning:** Keep in mind that a lot of the Laravel Jetstream views are based on Livewire components.

Laravel Jetstream automatically scaffolds the login, two-factor login, registration, password reset, and email verification features. Under the hood of Laravel Jetstream's authentication is actually Laravel Fortify. You can see all routes provided by Laravel Forify below. In their essence most of the methods behind those routes are practically the same as the ones in a fresh installation. In order to see which features of Laravel Fortify are installed check the `config/fortify.php`. 

* There are significant changes in the __register__ method, because the registration for the conference requires more fields than just the basic ones that came with Laravel Jetstream - refer to `app/Actions/Fortify/CreateNewUser.php` to see the registration method. The participant or the user with least privileges has to fill in less data, then the user who is company representative, because the company representative has to fill data for the company. If the user is company representative in the `CreateNewUser.php` file, there is a section that creates a new team with the attribute of the company. Please, bear in mind that Team and Company in the context of the application refer to the same thing.

* The password validation rules are also updated, they are made stricter than the default ones that come with Laravel Fortify - refer to `app/Actions/Fortify/PasswordValidationRules.php`

<details>
<summary>
 <b>The routes provided by Laravel Fortify</b>
</summary>

- **Login Routes**
  - GET `/login` (views enabled)
  - POST `/login`
  - POST `/logout`

- **Password Reset Routes**
  - GET `/forgot-password` (views enabled, if reset passwords feature is enabled)
  - GET `/reset-password/{token}` (views enabled, if reset passwords feature is enabled)
  - POST `/forgot-password`
  - POST `/reset-password`

- **Registration Routes**
  - GET `/register` (views enabled, if registration feature is enabled)
  - POST `/register`

- **Email Verification Routes**
  - GET `/email/verify` (views enabled, if email verification feature is enabled)
  - GET `/email/verify/{id}/{hash}`
  - POST `/email/verification-notification`

- **Profile Information Route**
  - PUT `/user/profile-information`

- **Password Update Route**
  - PUT `/user/password`

- **Password Confirmation Routes**
  - GET `/user/confirm-password` (views enabled)
  - GET `/user/confirmed-password-status`
  - POST `/user/confirm-password`

- **Two Factor Authentication Routes**
  - GET `/two-factor-challenge` (views enabled, if two factor authentication feature is enabled)
  - POST `/two-factor-challenge`
  - POST `/user/two-factor-authentication`
  - POST `/user/confirmed-two-factor-authentication`
  - DELETE `/user/two-factor-authentication`
  - GET `/user/two-factor-qr-code`
  - GET `/user/two-factor-secret-key`
  - GET `/user/two-factor-recovery-codes`
  - POST `/user/two-factor-recovery-codes`

</details>

## Profile Management
Laravel Jetstream automatically scaffolds profile management features like two-factor authentication, browser sessions overview, deletion of the account changing password, email, name, profile photo. These features are furthered developed in the application as it now allows the user to have emailing preferences. The profile management should not be confused with the company management.

## Principle of Least Privilege and Roles
The user roles in this version of this edition is a little complicated because of the way the roles are handled. There are two completely separate mechanisms that are responsible for the user roles which raises the level of complication.

* Laravel Permissions (Spatie) - this is a package that helps with handling roles and permissions within the app. The roles within the application that are handled by this package are: Participant, Speaker, Company Representative and Content Moderator.

* Laravel Jetstream - this package also supports team creation and management. Since in the beginning of the conference we started our Company/Team management based on this package, within this package there are also roles, with the difference that they're inner (team/company) roles. Those roles are Company Representative, Speaker and Booth Owner.

Simply put Laravel Permisions' roles were used like global roles and Laravel Jetstream's roles were used locally (within a company).

This design choice brings additional level of complication when it comes to the principle of least privilege and the creation of policies. To make matters even more complicated, Laravel Permission allows for multiple roles for each user. So if a user that is initially a participant, gets a speaker role, it means that in the system it is reflected that the user is both participant and speaker.

Most of the methods/functions check if the user has permissions to use them (if the role matches) in the functions themselves. Policies are used sparingly only for three resources - Presentations, Team and User. In the future it would be better if most of the user authorisation is based around policies. 

One more way to authorise the user is through custom middleware that checks if the user is content moderator - `ContentModeratorMiddleware`.

## Team/Company Management

Laravel Jetstream also allows the application to be scaffolded to support team creation and management. Early in the testing/playing around with the available tools, it was discovered that it covered quite well the foundation for a company. After adding additional fields that were mandatory for a company, the resource quickly was modified in a way to match the need.

> ⚠️ **Warning:** In the document company and team refer to the same resource

Jetstream allowed to create a company quite easily by simply modifying the original flow for creating a team only additionally adding the needed fields. Jetstream includes actions like `CreateTeam`, `UpdateTeamName`, `DeleteTeam` which also got modified to match the company case.

Jetstream also came with a set of methods related to the user in relation to the team resource and vice versa that were used throughout the whole application. For example it allowed Member management for the team owner (or the company representative).

### Member Management
Each team owner had the ability to add members to their team. An invitation email would be sent to their email, inviting them to register to the application as a part of the team. That invitation also included what their team role would be (please refer to the point above if there is any confusion). It as well allowed to remove team members.

## Requests
Core feature of the software is the ability to make requests for the conference. 

* If a participant wants to be a presenter, they need to request a presentation.
* If a company wants to join the conference, the company representative requests that the company participates in the conference.
* If a company wants a booth, they request it.
* If a company wants to be sponsor, they request it.

All of those requests will be visible for the content moderator. The moderator is able to approve or reject the request. As of this edition, there is no feature that allows to explain why the request was rejected.

