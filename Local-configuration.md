# Setup <a name="environment" />

## 1. Local project <a name="env_dev" />
Create a local copy of the git repository (requires [git](https://git-scm.com/downloads)):
> `git clone https://github.com/giovannipessiva/l4w.git`

ℹ️ You can rename the ".env_example" file to just ".env" if you need to customize environment variables (for basic usage it should not be necessary)

## 2. Node.js <a name="env_node" />
Enter the l4w folder, install the dependencies and build the application (requires [npm/Node.js](https://nodejs.org/it/download/)):

`npm install`

`npm run build`

## 3. PostgreSQL (optional) <a name="env_pg" />
ℹ️ This is only required if you want to use user authentication; by default it is disabled (see .env file)

Install PostgreSQL: http://www.postgresql.org/download/

Put local configuration (port, root user and password) in the config shell _setLocalConnectionConfig.bat_, and in the .env file. For shells automatic authentication, you must configure the pgpass file:
* Windows: _%APPDATA%\postgresql\pgpass.conf_
* Linux: _~\.pgpass_

See: https://www.postgresql.org/docs/11/libpq-pgpass.html

Put Production connection config in file: "/server/setRemoteConnectionConfig.bat" (copying _example file).
Then you can use _database_creation.bat_ to create and initialize your local DB.

# 4. Run <a name="local">
You can launch the application as an Heroku app:

`npm start`

You should then be able to connect to: https://localhost:5000

ℹ️ If you use Windows, you can use these bat scripts with cmd:
1. Starts the PostgreSQL DB using _start_postgres.bat_ (optional)
1. Starts the application using _start_node.bat_

ℹ️ In Chrome you can also use Node.js debug.