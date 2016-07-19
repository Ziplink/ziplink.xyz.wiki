# A Guide To Working On Ziplink And Its Modules

## Basics

* All work is to be done on branches, we should not be making regular commits to the master branch for any module

## node_module Specifics

NPM currently automatically downloads all required modules from github (see the package.json file in ziplink.xyz), however it does not set these modules up as repositories, therefore if you are going to be modifying a module, you should run:

`    npm install`

as usual to get the whole app, delete the module you want to work on from node_modules, and then clone the repository for that module. You can then work on that repository as usual.

The whole process should look like:

`    git clone https://github.com/Ziplink/ziplink.xyz.git

    cd ziplink.xyz

    npm install

    cd node_modules

    rm -rf ./[module-name]

    git clone http://github.com/Ziplink/[module-name].git

    cd [module-name]

    npm install`


## Style

* Double space indentation, doesn't matter hugely which we do as long as we stick to one and not a mixture of spaces and tabs