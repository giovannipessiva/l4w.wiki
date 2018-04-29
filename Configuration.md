1. <a href="#environment">Developement environment</a>
   1. <a href="#env_node">Node.js</a>
   1. <a href="#env_eclipse">Eclipse</a>
   1. <a href="#env_heroku">Heroku</a>
   1. <a href="#env_pg">PostgreSQL</a>
1. <a href="#local">Run locally</a>

# Development environment <a name="environment" />
Local configuration for L4W development.
I use Windows, but this should work on Linux too.
For every tool, you can use the last version.

## Node.js <a name="env_node" />
You will need node.js: https://nodejs.org

After installation, go to ProjectL4W folder and run:
> `npm install`

There are a couple of modules which should be globally available:
> `npm install -g typescript`

> `npm install -g sequelize-auto`

## Eclipse <a name="env_eclipse" />
The project can be opened as an Eclipse project. Dowload Eclipse ("Eclipse IDE for JavaScript and Web Developers" package) from here: https://eclipse.org/downloads/eclipse-packages/  

You need a TypeScript plugin:
* Clone this repository: https://github.com/Rouche/eclipse-typescript
* Launch these commands from the _eclipse-typescript_ folder:
  * `npm install`
  * `grunt` (need `npm install -g grunt`)
  * `mvn package` (need https://maven.apache.org/download.cgi)
* Install the generated zip in Eclipse (Help > Install New Software... > Add... > Archive...)
  
Open the Git perspective and clone the repository (https://github.com/giovannipessiva/l4w.git) in a new folder "ProjectL4W" inside the workspace; then import the project (Import > General > Existing Projects into Workspace). 

Open the Preferences, go to Typescript > Compiler, then check _Compile all TypeScript files on build_, and select ES6 as _ECMAScript target version_.

Then go to General > Workspace, and set _Text file encoding_ to Other: UTF-8

Check the filter applied to the Project Explorer view, and customize it so that it does not hide .* resources (files such as .env and .travis.yml are relevant).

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

1. Starts the PostgreSQL DB using _start_postgres.bat_
1. Starts the application using _start_node.bat_

You should then be able to connect to: http://localhost:5000

In Chrome you can also use Node.js debug.