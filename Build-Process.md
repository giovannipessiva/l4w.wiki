Here follows a description of the build & deploy process in the local environment and server-side.

1. <a href="#flow_local">Local build process</a>
   1. <a href="#flow_typescript">TypeScript</a>
1. <a href="#flow_remote">Remote build process</a>
   1. <a href="#flow_travis">Travis</a>
   1. <a href="#flow_grunt">Grunt</a>
   1. <a href="#flow_shell">Shell script</a>
1. <a href="#flow_heroku">Heroku deploy</a>

# Local build process <a name="flow_local" />

## TypeScript <a name="flow_typescript" />
IDEs will use the top level tsconfig file, which will not produce runnable code, and must only be used for errors highlighting in the editor and such.

The runnable code is produced by the Grunt build, which must be launched before testing and use more advanced tsconfig files.
The Grunt build is configured so that TypeScript files are compiled as:
- Many minified scripts for client-side code (/client/dist/*.js)
- Many ES6 modules for server-side code (/server/dist/*.mjs)

Three different Grunt build tasks are available:
- l4w-build-pipeline (default, buildsboth server and client)
- l4w-build-client (faster, builds only the client)
- l4w-build-server (faster, builds only the server

# Remote build process <a name="flow_remote" />

## Travis <a name="flow_travis" />
Every commit on Master branch trigger a Travis CI build: https://travis-ci.org/giovannipessiva/l4w  
The build process will call the Grunt script, and then a shell script which will commit the build output to the Deploy branch of the GitHub repository.

## Grunt <a name="flow_grunt" />
Grunt will perform these tasks:
- Run TSLint, a static analysis tool for TypeScript
- Run TSC, the TypeScript compiler, producing many .js files for the server
- Rename the server-side files, changing extensions from .js to .mjs
- Run WebPack, for compiling the client into a dedicated js for every page (Game, Mapper, Tilesetter, Tester) with a source map
- Run Babel, in order to convert the client-side files to ES5, producing l4w-*.es5.js
- Uglify the client-side file, producing l4w-*.min.js

## Shell script <a name="flow_shell" />
The shell script will take the local repo modified by Grunt, remove some files and folders which are useless for the deployed app, and push everything to the Deploy branch of the GH repo.

# Heroku deploy <a name="flow_heroku" />
The Heroku app for l4w is configured to automatically deploy from the Deploy branch.
This means that after every successful Travis build, the updated code is deployed on Heroku as a new app version.