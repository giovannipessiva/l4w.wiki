1. <a href="#environment">Developement environment</a>
   1. <a href="#env_locproj">Local projects</a>
   1. <a href="#env_vscode">IDE</a>
   1. <a href="#env_node">Node.js</a>
   1. <a href="#env_heroku">Heroku</a>
   1. <a href="#env_pg">PostgreSQL</a>
1. <a href="#local">Run locally</a>

# Development environment <a name="environment" />
Local configuration for L4W development.
I use Windows, but this should work on Linux and iOS too.
For every tool, you can use the last version.

## Local projects <a name="env_locproj" />
The git repository can be cloned locally using this command:
> `git clone https://github.com/giovannipessiva/l4w.git`

Git credentials can be cached, in order to avoid prompts while committing from the editor: 
https://help.github.com/articles/caching-your-github-password-in-git/

## IDE <a name="env_ide" />
The recommended IDE is Visual Studio Code (aka VS Code): https://code.visualstudio.com/

## Node.js <a name="env_node" />
Download and install node.js: https://nodejs.org

After installation, go to ProjectL4W folder and run:
> `npm install`

There are a couple of modules which should be globally available:
> `npm install -g typescript`

> `npm install -g sequelize-auto`

## Heroku <a name="env_heroku" />
Install the Heroku client, for testing the application as an Heroku Node App: https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up

## PostgreSQL <a name="env_pg" />
Install PostgreSQL: http://www.postgresql.org/download/

Depending on your configuration (installation directory, port, root password), you could have to edit the development shells _sequelize_model_generator.bat_ and _start_postgres.bat_. For shells automatic authentication, you must configure the pgpass file:
* Windows: _%APPDATA%\postgresql\pgpass.conf_
* Linux: _~\.pgpass_

See: https://www.postgresql.org/docs/10/static/libpq-pgpass.html

To initialize the DB, check out this file: https://github.com/giovannipessiva/l4w/blob/master/server/config/setRemoteConnectionConfig.bat_example.txt

You should put Production connection settings in a file "/server/config/setRemoteConnectionConfig.bat".

Then you can use this script _database_migration.bat_ to migrate Production DB to local environment.

# Run locally <a name="local">
After completing all the configuration steps, you can launch the application locally, as an Heroku app:

1. Starts the PostgreSQL DB using _start_postgres.bat_ (may need admin privileges)
1. Starts the application using _start_node.bat_

You should then be able to connect to: http://localhost:5000

In Chrome you can also use Node.js debug.