# Prerequisites
This project uses the following tools and programs for it to work;
* Composer
* Node
* Docker

Please ensure you have all of these installed on your local machine prior to moving on to the installation instructions for your OS.

***

# Windows
1. Run both `npm install` and `composer install` for the dependencies.
2. Copy **.env.example** into **.env**.
3. Run `php artisan key:generate`.
4. Fill out all empty parameters inside the **.env** file.
5. Run `docker compose up -d`.
6. Run `php artisan migrate`.
7. Run `npm run dev`.

>⚠️ Note that WSL2 performance is atrocious due to a constant rewrite from the Windows filesystem to a Linux one, and vice versa. It may take on average 10 seconds for a simple request to pass through. Please be patient. Alternatively, see the WSL chapter below.

# Linux
1. Run both `npm install` and `composer install` for the dependencies.
2. Copy **.env.example** into **.env**.
3. Run `php artisan key:generate`.
4. Fill out all empty parameters inside the **.env** file.
5. Run `docker compose up -d`.
6. Inside of the Laravel container terminal, run `chown -R sail:sail .`.
7. Run `php artisan migrate`.
8. Run `npm run dev`.

>⚠️ For some reason, storing your files _within_ WSL or on a Linux filesystem gives these particular folders a permission (chmod) level of 755, whereas on Windows it is 777 by default. This is presumably due to Windows having built-in protection beyond the filesystem whereas Linux doesn't always have that. Sail is supposed to set file ownership to itself, but this doesn't always happen automatically. This is why step 6 exists.

# WSL
You may store your files within the WSL filesystem itself and avoid the tedious rewrite from Windows to Linux. This can massively speed up load times without requiring a full Linux OS on your machine. Before considering this though, please acknowledge the following:
>❗The WSL filesystem is considered a 'network' within Windows. It can not be accessed if WSL is not running on your machine.

>❗Your Windows tools such as Composer and Node will not be accessible within WSL.

>❗Docker shortcuts present in VSCode or Docker Desktop may break unexpectedly. You should be familiar and comfortable with the commandline.

If you agree to and acknowledge the aforementioned points, you may proceed.

***

1. Install a Linux distro of your choice from the MS Store, such as Ubuntu. You only need to open it once, then close it afterwards. Ignore any account prompts.
2. Go to Docker Desktop > Settings > Resources > Check `Enable integration with my default WSL distro` and check the additional distro you just downloaded.
3. Return to your files. Open a terminal and run `docker compose -f docker-compose-wsl.yml up`. This will install Node and Composer dependencies. Afterwards, these containers will quit. You may delete them now.
4. Copy **.env.example** into **.env**.
5. Fill out all empty parameters inside the **.env** file except for `APP_KEY`.
6. Run `docker compose up -d`.
7. Start a terminal in the Laravel.test container through Docker Desktop or `docker exec -it <ContainerID>`
8. In this terminal, run `php artisan key:generate`.
9. Run `php artisan migrate`.
10. Run `chown -R sail:sail storage bootstrap`.
11. Run `npm run dev`.

>⚠️The terminal at step 7 will be your de-facto terminal to perform any Laravel commands, and this is how you will interact with the application from here on out as your local terminal lacks all dependencies. You can install them using the APT package manager however, but this is personal preference.