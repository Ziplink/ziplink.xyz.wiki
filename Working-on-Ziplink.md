# A Guide To Working On Ziplink And Its Modules

## Basics

#### Use of Branches

All work is to be done on branches, we should not be making regular commits to the master branch for any module

#### Standardisation

Each node module should be written to conform to an API standard laid out in this wiki rather than the expectations of other modules in order to minimise coupling and allow proper modularity. Modules with the same function should be able to be swapped independently of the surrounding code and still work. Integration tests that work for one module should also work for another module with the same function.

#### Backwards Compatability

Each node module should be backwards compatible, no changes to node module specifications should break compatibility with older versions of Ziplink core. i.e. if a new specification is developed for the storage module which adds functionality to be used in a later version of Ziplink core, the original functionality should be preserved. No existing functionality should be removed or modified in such a way that it will cause older core code to be non-functional.

## node_module Specifics

NPM currently automatically downloads all required modules from github (see the package.json file in ziplink.xyz), however it does not set these modules up as repositories, therefore if you are going to be modifying a module, you should run `npm install` as usual to get the whole app, delete the module you want to work on from node_modules, and then clone the repository for that module. You can then work on that repository as usual.

The whole process should look like:

    git clone https://github.com/Ziplink/ziplink.xyz.git
    cd ziplink.xyz
    npm install
    cd node_modules
    rm -rf ./[module-name]
    git clone http://github.com/Ziplink/[module-name].git
    cd [module-name]
    npm install


## Style

* Double space indentation, doesn't matter hugely which we do as long as we stick to one and not a mixture of spaces and tabs