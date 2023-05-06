# Prerequisites

This page only covers setup for contribution or development of this project for devices running Debian or any of its children. With a little problem solving you can probably have it running on other distros of Linux as well. If you are on Windows or Mac, find a way to do it yourself (and contribute to this wiki with instructions on how to do it if you please) or kindly fuck off.

This is a Laravel project so it requires PHP packages, MySQL, and  Composer.

Other prerequisites, the simple ones, such as a keyboard and mouse, a functioning brain and a little cocaine to get you going. If you have all of these, it's time to get into the instructions.

# 1. Cloning the Repository
CD into a directory of your choosing for all of your GitHub forks that have 1 commit in them and then they are abandoned and then execute the following command:
`git clone https://github.com/eIfo1/LRC-Revamp.git`

Now, CD into `LRC-Revamp`. Congrats, you have finished step one.

# 2. Generating Composer autoload files
This command is simple.
```
composer install
```
That's it, that's the entire step.

# 3. Creating and configuring your .env file
Continuing in the LRC-Revamp directory, execute the following command:
`cp .env.example .env`

This will create a new environment file for your project that follows the example environment. Fill it out to your liking and then continue to the next step.

# 4. Setting up database

To generate the application's key and set up the database tables, execute the following commands:

```shell
php artisan key:gen
php artisan migrate
```

The application key has been set and if the migrate command returned no errors, you have successfully set up the database.

im too lazy to finish the rest of this tutorial be back soon bbs