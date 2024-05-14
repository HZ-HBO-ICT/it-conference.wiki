# Introduction

For the new edition of the IT Conference we want to implement a proper permission/role management within the application. Last year the permissions were split in two - Spatie roles and Jetstream roles. Spatie roles were responsible for the so-called "global roles" - participant, company rep, content moderator, speaker. Meanwhile Jetstream was responsible for the dynamics of a company - speakers, booth owners. While it worked it added tremendous amount of technical debt. If we continue this way of managing the permissions at some point setting up permissions for a feature would take as long as implementing it maybe even more. Because of that we want to set a standard on setting up permissions.

We will be using ACL or Access-Control List this time around. 
> An access control list (ACL) is a list of rules that specifies which users or systems are granted or denied access to a particular object or system resource. 

# Implementation

In order to implement the permission management we will use this year again [Spatie Permissions](https://spatie.be/docs/laravel-permission/v6/introduction). If you've seen the database diagram this section might be familiar to you.

![image](https://github.com/HZ-HBO-ICT/it-conference/assets/77020646/88c7e50f-90e6-4eea-9443-08320ee6c27c)

As you can see there are two main tables - `roles` and `permissions`. While `roles` will be used to group the permissions for the participants, company representative, etc. we will be mostly interested in the `permissions` table. 

## Maintaining roles and permissions in the database

The roles and permissions that are maintained in the database need to be synchronized with the ones used in the code. A dedicated Artisan command is created to perform this task: `php artisan admin:sync-permissions`. This command reads a version controlled file called `/storage/app/config/permissions.yml` and adds, updates and deletes roles, permissions and associations between roles and permissions.

### The roles section

The roles are declared in the roles section, for example:
```yml
roles:
  - participant               # Users that can participate to presentations and workshops
  - company representative    # Company representatives
  - company member            # Company members
```
Because YML is used, you can add comments to describe the roles.

It is allowed to declare roles in different styles. The example above uses the list style for example. When only one role needs to be declared, you can just declare a single value:
```yml
roles: admin
```
Besides this, the array style is also allowed:
```yml
roles: [ admin, user ]
```

### The permissions section
The permissions sections declare permissions and their associated roles. the following example shows one role (admin) and one permission (format disk) that is associated to the admin:
```yml
roles: admin
permissions:
  format disk: admin
```
It is also possible to assign multiple roles to a permission using either the list or array style.
```yml
roles: [admin, editor]
permissions:
  format disk: admin
  create article: [ admin, editor ]
  update article:
    - admin
    - editor
```

### Resource permissions

There are two ways to declare roles: atomic permissions and resource permissions. All the examples above are atomic permissions: one permission name, that has one group of associated roles. In many cases it is practical to group permissions by resources to improve readability and maintainability. The following example shows a resource permission group:
```yml
roles: [ admin, editor, user ]
permissions:
  article:
    viewAny: [ admin, user ]
    view: [ admin, user ]
    create: editor
    update: editor
    publish: admin
    delete: [ admin, editor ]
```
When synchronizing, the resource name and nested permission name is used to generate a permission name like so: `[nested-permission] [resource]`. The example above will generate the permissions:

- `'viewAny article'`
- `'view article'`
- `'create article'`
- `'update article'`
- `'publish article'`
- `'delete article'`

### working with multiple Guards

In some applications it is practical to use multiple Guards for roles and permissions, which is implemented in Spatie's laravel-permissions. Guards act like namespaces for roles and permissions. Read more about this here: [link](https://spatie.be/docs/laravel-permission/v6/basic-usage/multiple-guards). You may specify an additional `guard-name` to each role like:
```yml
roles:
  - admin
  - user
  - name: api_user
    guard_name: api
```
If omitted, the `web` guard is assumed.

When roles have multiple guards, each role must have permissions that belong to the same guard. To associate guard_names to permissions like so:
```yml
roles:
  - name: admin
    guard_name: api
  - editor
permissions:
  format-disk:
    guard_name: api
    roles: admin
  article:
    create: editor

```