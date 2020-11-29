Here is what you should do if you want do modify the source code or the game data. Beware, this is a personal side-project, I cannot recommend using it for your projects :wink:

1. <a href="#environment">Setup</a>
   1. <a href="#env_dev">Local project</a>
   1. <a href="#env_node">Node.js</a>
   1. <a href="#env_heroku">Heroku</a>
   1. <a href="#env_pg">PostgreSQL (optional)</a>
1. <a href="#local">Run</a>

# Setup <a name="environment" />

## Local project <a name="env_dev" />
Create a local copy of the git repository (requires (git)[https://git-scm.com/downloads]):
> `git clone https://github.com/giovannipessiva/l4w.git`

You can rename the ".env_example" file to just ".env" if you need to customize environment variables; for basic usage it should not be necessary.

## Node.js <a name="env_node" />
Enter the l4w folder, install the dependencies and build the application (requires (npm/Node.js)[https://nodejs.org/it/download/]):

`npm install`

`npm run build`


There are a couple of modules which should be globally available:

`npm install -g typescript`

`npm install -g sequelize-auto`

## Heroku <a name="env_heroku" />
Install the Heroku client, for testing the application as an Heroku Node App: https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up

## PostgreSQL (optional) <a name="env_pg" />
**This is only required if you want to use user authentication; by default it is disabled (see .env file)**

Install PostgreSQL: http://www.postgresql.org/download/

Put local configuration (port, root user and password) in the config shell _setLocalConnectionConfig.bat_, and in the .env file. For shells automatic authentication, you must configure the pgpass file:
* Windows: _%APPDATA%\postgresql\pgpass.conf_
* Linux: _~\.pgpass_

See: https://www.postgresql.org/docs/11/libpq-pgpass.html

Put Production connection config in file: "/server/setRemoteConnectionConfig.bat" (copying _example file).
Then you can use _database_creation.bat_ to create and initialize your local DB.

# Run <a name="local">
After completing all the configuration steps, you can launch the application locally, as an Heroku app:

`npm start`

If you use Windows, you can use these bat scripts with cmd:
1. Starts the PostgreSQL DB using _start_postgres.bat_ (optional)
1. Starts the application using _start_node.bat_

You should then be able to connect to: https://localhost:5000

In Chrome you can also use Node.js debug.