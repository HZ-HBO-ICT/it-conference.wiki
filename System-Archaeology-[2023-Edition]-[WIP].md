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

