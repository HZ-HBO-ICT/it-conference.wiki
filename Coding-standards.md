# Naming conventions

## Models
All model should be in PascalCase, in singular form, no spacing between words.
> Example: `User`, `Timeslot`, `UserInvitation`

## Controllers
All controllers should be in PascalCase, in singular form, no spacing between words, and end with "Controller".
> Example: `UserController`, `RoomController`, `ContentModeratorController`

## Database

### Migrations
Two types of migrations will be used - create migrations and update migration. 

- The create migrations should follow the standard naming `create_table_name_table` but artisan takes care of it. When creating a table make sure that the contents of it are between `id` and `timestamps`.
> Example: `create_password_reset_tokens_table` (Laravel will add a timestamp in the beginning of the name automatically)

- The update migration should follow the standard naming `[action_on_that_table]_table_name_table`
> Example: `add_two_factor_columns_to_users_table` (Laravel will add a timestamp in the beginning of the name automatically)

### Tables
Database tables should be in snake_case (undescore to separate words), lower case and should be in plural form.
> Example: `users`, `sponsor_tiers`

### Primary Key
Laravel provides the `$table->id()` function that automatically creates a primary key for the table that is unsigned integer and auto-incrementing. If you have a very good reason to use instead some sort of string consult first `@v-stamenova` or `@TimKardol`.

### Attributes/Properties/Columns
The columns should be snake_case (undescore to separate words), lower case and should be in singular form.
> Example: `title`, `company_description`

### Foreign Key
Foreign keys should be the model name they refer to (singular), with '_id' appended to it (assuming the PK in the other table is 'id').
> Example: `user_id`, `sponsor_tier_id`

## Simple variables
Normal variables should be in camelCase (with the first character lower case), no spacing between words.
> Example: `$users`, `$newElements`

## Methods (in Models, Controllers)
All methods should be in camelCase (with the first character lower case), no spacing between words.
> Example: `getUsers()`, `generateTimeslots()`, `index()`

### Resource Controller methods
If the controller is responsible for normal CRUD resource operations
| VERB      | URI                 | TYPICAL METHOD NAME | ROUTE NAME     |
|-----------|---------------------|---------------------|----------------|
| GET       | /photos             | index()             | photos.index   |
| GET       | /photos/create      | create()            | photos.create  |
| POST      | /photos             | store()             | photos.store   |
| GET       | /photos/{photo}     | show()              | photos.show    |
| GET       | /photos/{photo}/edit| edit()              | photos.edit    |
| PUT/PATCH | /photos/{photo}     | update()            | photos.update  |
| DELETE    | /photos/{photo}     | destroy()           | photos.destroy |


## Relationships
- `hasOne` or `belongsTo` Relationship - like the naming of a normal method
> Example: `author()`, `user()`, `sponsorTier()`

- `hasMany, belongsToMany, hasManyThrough` - like the naming of a normal method but make sure it's in plural
> Example: `posts()`, `userInvitations()`

## Polymorphic relationships
If you need to use polymorphic relationship that is probably not a good idea, talk to `@TimKardol` or `@v-stamenova`.

## Blade files
All files should be in kebab-case (only lowercase letters with dash between word), matching their related controllers/functions. If the blade needs to be in a subdirectory it is separated with a `.` when typing the artisan command.

### Blade views
💡 Tip: Generate views using the artisan command -> `sail artisan make:view [subDir].[viewName]`
> Example: `index()` of `ArticleController` should return the view from `articles/index.blade.php` and should be created using `sail artisan make:view articles.index`

### Blade components
Choose wisely if you need a full component (view part + backend part) or you require just the view (aka anonymous component). 

#### Full component
If you require a full component, once you generate it, you can find the frontend part in the `views/component` directory and the backend part in the `app/View`.

💡 Tip: Generate full component using the artisan command -> `sail artisan make:component [subDir].[viewName]`

#### Anonymous (frontend only) component
If you require only a frontend component you can find it in the `views/component` directory.

💡 Tip: Generate anonymous component using the artisan command -> `sail artisan make:component [subDir].[viewName] --view`

If something is missing you can refer to [this article](https://www.linkedin.com/pulse/laravel-naming-conventions-thiago-delgado/) and the big table in it.

#  Structural standards
## Blade Component Usage Standard
When using nested components, use component based approaches rather than template inheritance!

✅ DO 
```blade
<x-layout>
    <x-slot:title>
        Custom Title
   </x-slot>

   @foreach ($tasks as $task)
       <div>{{ $task }}</div>
   @endforeach
</x-layout>
```

❌ DO NOT 
```blade
@extends('layouts.app')

@section('title', 'Page Title')
```



