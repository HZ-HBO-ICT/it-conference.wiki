# Entity-Relationship Diagram

## Current version
### Development
![image](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/6e8244aa-f6b8-4dba-b875-ed9d0357d866)

### Main
The diagram bellow is representation of the database as of the moment of writing this (12.08.23)
![image](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/ebcc7f14-fc44-46ec-9643-3585a0b3403a)

Please if you update the database, update the file that is in the `docs` folder and update the diagram here as well!

# Specifics

## Registration
Based on the way a user registers, there are different registration flows, therefore the storing of data in the database is different.

### Participant
If a user registers as participant, a record is added in the `users` table (all data that the user provided) and in the `model_has_roles`. In the `model_has_roles` the record reflects the fact that the newly registered user gets the role participant.

### Company / Company Representative
If a user registers as company, a record is added in the `users` table as well. The table `teams` is utilised as a `companies` table, therefore since a new company is added, a new record is added over there. The `model_has_roles` will get updated with a record stating that the user is company representative as soon as they're approved by a moderator.

### Company employee
If a user registers as an employee from the company, it means that they had gotten an invitation to join (saved in the `team_invitations` table). As soon as the user registers through the link, the record from `team_invitations` is deleted, the `users` table saves the user and automatically adds a record in table `team_user` with the role that was predefined by the company representative who invited the employee,

## Roles and Permissions
Currently we are relying both on [laravel-permissions](https://spatie.be/docs/laravel-permission/v5/introduction) package by Spatie and [Jetstream](https://jetstream.laravel.com/introduction.html).

### Laravel permissions
We are currently using Spatie's package for 'global roles'. They reflect what is the global/general status of the user - they can be participant, company representative, speaker, moderator.

### Jetstream
We are using Jetstream to reflect the roles in the teams. They reflect what are the employee from the company assigned to be -  presenters, booth owners.

## Presentations

### Speakers and participants
The `presentations` table is linked with table `users` with two tables - `speakers` and `participants`. The `participants` table saves all the participants and to which presentations they want to join. The `speakers` table contains all speakers that are having a presentation. In that table is the approval of the presentation. This table allows for more than one person to lead a presentation. When a speaker is approved here, they get the role of a speaker in the `model_has_roles` table.