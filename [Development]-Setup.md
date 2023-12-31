# Prerequisites

The setup instructions are pretty straight-forward for Microsoft Windows users & Linux users. Mac setup may be different.

**REQUIRED: PHP, MYSQL, COMPOSER**

Other prerequisites, the simple ones, such as a keyboard and mouse, a functioning brain, etc.

# 1. Cloning the Repository
To clone the repository, run the following comand.

`git clone https://github.com/MW-was-taken/LRC-Revamp.git`

Once you are finished, CD into the directory: `cd LRC-Revamp`

**OPTIONAL**: If you already have created a folder for the project, run the following command instead of the one above:

`git clone https://github.com/MW-was-taken/LRC-Revamp.git .`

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