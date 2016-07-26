## What is Bower?

[Bower](https://bower.io/) is a package manager much like NPM, except it's optimized for the front-end. With it, we're going to install all third-party front-end dependencies such as Bootstrap, Angular, jQuery and so on.

## Installing Bower

    npm install --save bower

By supplying the `--save` argument, we're telling `npm` to add the dependency to our `package.json` under `"dependencies"`, in addition to downloading the files and dependencies to `node_modules`.

You can also (optionally) install `bower` globally (so as to just run `bower` instead of `./node_modules/.bin/bower` in your command line):

    npm install -g bower

## Initializing Bower and installing dependencies

    bower init

The process to initialize Bower is much like NPM: it will ask for a project name, description, entry file, keywords, author, license, homepage and other options. The default values are the same as described in your `package.json`.