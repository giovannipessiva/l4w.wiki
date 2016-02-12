1. <a href="#intro">Introduction</a>
1. <a href="#environment">Developement environment</a>
  1. <a href="#env_eclipse">Eclipse</a>
  1. <a href="#env_node">Node.js</a>
  1. <a href="#env_typescript">Typescript</a>
  1. <a href="#env_heroku">Heroku</a>
  1. <a href="#env_asm">ASM.js</a>
1. <a href="#flow">Build and deploy</a>
  1. <a href="#flow_local">Local build process</a>
    1. <a href="#flow_typescript">Typescript</a>
    1. <a href="#flow_emstripten">Emscripten</a>
  1. <a href="#flow_remote">Remote build process</a>
    1. <a href="#flow_travis">Travis</a>
    1. <a href="#flow_grunt">Grunt</a>
    1. <a href="#flow_shell">Shell script</a>
  1. <a href="#flow_heroku">Heroku deploy</a> 
    

<a name="intro" />
# :one: Introduction
L4w puts together different tools in order to achieve an automated flow that starts from the code on Eclipse and ends with a deployed app on Heroku; here you can find how that works.

<a name="environment" />
# :two: Development environment
This is what you need to install locally to work on L4w.

<a name="env_eclipse" />
## Eclipse
The project on GitHub can be opened as an Eclipse project. You can use the last version of Eclipse: https://eclipse.org/downloads/  
Choose the package for C/C++ developers, otherwise you will need this plugin:
* C/C++ Development Tools (org.eclipse.cdt.feature.group - Eclipse CDT)

Install these plugins:
* JavaScript Development Tools (org.eclipse.wst.jsdt.feature.feature.group - Eclipse Web Tools Platform)
* TypeScript (com.palantir.typescript.feature.feature.group - Palantir Technologies, Inc.) from this update site: http://eclipse-update.palantir.com/eclipse-typescript/
  
Open the Git perspective and clone the repository (https://github.com/giovannipessiva/l4w.git) in a new folder "ProjectL4W" inside the workspace; then import the project (Import > General > Existing Projects into Workspace). 

<a name="env_node" />
## Node.js
You will need node.js:
https://nodejs.org/  
After installation, go to ProjectL4W folder and run this command:
> `npm install`

<a name="env_typescript" />
## Typescript
After you have installed node.js, you can download the command-line Typescript compiler with npm:
> `npm install -g typescript`

<a name="env_heroku" />
## Heroku
If you want to test the application locally as an Heroku Node App using Foreman, you should install the Heroku client:
https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up
  
Don't install it in path with spaces or special characters, Foreman doesn't like it (e.g. _C:\Program Files (x86)\Heroku\_ is NOT ok).<br>
<a name="flow" />
# :three: Build and deploy
Here follows a description of the build & deploy process.
<a name="flow_local" />

<a name="env_asm" />
## ASM.js
If you want to modify the asm.js module, you need to install Emscripten SDK:
http://kripken.github.io/emscripten-site/
  
Also look for LLVM (llvm4eclipsecdt) on the Eclipse marketplace.

## Local build process
<a name="flow_typescript" />
### Typescript
The Eclipse Project is configured so Typescript files are automatically compiled into a single l4w.js file; this file should be pushed to the remote repo, together with the modified ts sources.

<a name="flow_emstripten" />
### Emscripten
ASM.js compilation should be configured through a custom Builder, and produce as output the l4w.asm.js file.
Both the cpp sources and the final js file should be pushed to the remote repo.

<a name="flow_remote" />
## Remote build process
<a name="flow_travis" />
### Travis
Every commit on Master branch trigger a Travis CI build: https://travis-ci.org/giovannipessiva/l4w  
The build process will call a Grunt script, and then a shell script which will commit the build output to the Deploy branch.

<a name="flow_grunt" />
### Grunt
Grunt will perform these tasks:
* run TSLint, a static analysis tool for TypeScript
* uglify the l4w.js file, producing l4w.min.js

<a name="flow_shell" />
### Shell script
The shell script will take the local repo modifyied by Grunt, remove some files and folders which are useless for the deployed app, and push everything to the Deploy branch of the GH repo.

<a name="flow_heroku" />
## Heroku deploy
The Heroku app for l4w is configured to automatically deploy from the Deploy branch.
This means that after every successful Travis build, the updated code is deployed on Heroku.