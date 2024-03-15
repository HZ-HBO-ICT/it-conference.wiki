# Introduction

For the new edition of the IT Conference we want to implement a proper permission/role management within the application. Last year the permissions were split in two - Spatie roles and Jetstream roles. Spatie roles were responsible for the so-called "global roles" - participant, company rep, content moderator, speaker. Meanwhile Jetstream was responsible for the dynamics of a company - speakers, booth owners. While it worked it added tremendous amount of technical debt. If we continue this way of managing the permissions at some point setting up permissions for a feature would take as long as implementing it maybe even more. Because of that we want to set a standard on setting up permissions.

We will be using ACL or Access-Control List this time around. 
> An access control list (ACL) is a list of rules that specifies which users or systems are granted or denied access to a particular object or system resource. 

# Implementation

In order to implement the permission management we will use this year again [Spatie Permissions](https://spatie.be/docs/laravel-permission/v6/introduction). If you've seen the database diagram this section might be familiar to you.

![image](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/88c7e50f-90e6-4eea-9443-08320ee6c27c)

As you can see there are two main tables - `roles` and `permissions`. While `roles` will be used to group the permissions for the participants, company representative, etc. we will be mostly interested in the `permissions` table. 