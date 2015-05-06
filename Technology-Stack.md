## Software Stack

Part | Tech | Description
--- | --- | ---
Backend | [Node.js](https://nodejs.org/) | JavaScript platform for the server
Web Server | [Express](http://expressjs.com/) | Web server framework for receiving requests and sending responses
Database | [MongoDB](https://www.mongodb.org/) | We store application data as JSON objects in MongoDB
ORM/ODM | [Mongoose](http://mongoosejs.com/) | A method on interacting with MongoDB via objects
Client Framework | [Angular JS](https://angularjs.org/) | A MVW (Model-view-whatever) framework that handles routing, views, controllers, and application logic.

Two big libraries that are available on both the client and the server are:
* [Moment.js](http://momentjs.com/) - A library for handling and manipulating dates and times
* [Lodash](https://lodash.com/docs) - A utility library for JavaScript with many higher-order functions

## Design Stack

There are four layers of the site design:

1. [Bootstrap](http://getbootstrap.com/) - This provides the base of the design.
2. [Bootflat](http://bootflat.github.io/) - This modifies Bootstrap styling and adds some extra components.
3. Site-wide styling. These are the `.scss` files under [client/app](https://github.com/camman3d/RoadAmico/tree/master/client/app)
4. Individual page styling.

## Tooling Stack

We have a bunch of tools that help with building the application:

### NPM

[NPM](https://www.npmjs.com/) is a tool for installing development and backend libraries from the NPM repository.

To install a library for the backend, do (replacing `[library]` with the library name):

```bash
npm install [library] --save
```

To install a library to be used for development, do (replacing `[library]` with the library name):

```bash
npm install [library] --save-dev
```

NPM package configuration is stored in [package.json](https://github.com/camman3d/RoadAmico/blob/master/package.json).

### Bower

[Bower](http://bower.io/) is a tool for installing client library from the bower repository.

To install a library for the client, do (replacing `[library]` with the library name):

```bash
bower install [library] --save
```

The Bower package configuration is stored in [bower.json](https://github.com/camman3d/RoadAmico/blob/master/bower.json)

### Grunt

[Grunt](http://gruntjs.com/) is a tool which runs tasks. The following are tasks that you can run:

* `grunt serve` - Starts the web server in development mode and opens the site in your browser.
* `grunt build` - Build the production version of the application.
* `grunt test` - Runs the all the client and server test cases. If you want to run just one part then you can do: `grunt test:server` or `grunt test:client`
* `grunt jshint` - Runs the code through a linter, which gives you warnings when it sees bad style.

The Grunt configuration is stored in [Gruntfile.js](https://github.com/camman3d/RoadAmico/blob/master/Gruntfile.js)

### Karma

[Karma](http://karma-runner.github.io/0.12/index.html) is the testing framework used for testing the Angular application. This is automatically used via Grunt. The Karma configuration is stored in [karma.conf.js](https://github.com/camman3d/RoadAmico/blob/master/karma.conf.js)

### Yeoman

[Yeoman](http://yeoman.io/) is a scaffolding tool that quickly creates essential parts of the application. You can use different generators for different types of applications. This project is based on the [angular-fullstack generator](https://github.com/DaftMonk/generator-angular-fullstack).

The following are common Yeoman commands for this project. You replace `[name]` with the name of the piece you are creating.

* `yo angular-fullstack:endpoint [name]` - (backend) Creates a model, controller, router, socket.io plug, and test script for a resource with the provided name.
* `yo angular-fullstack:route [name]` - (client) Creates everything needed for a Angular page based on the provided name. This includes the state configuration, controller, HTML view, SCSS styling, and test script.
* `yo angular-fullstack:factory [name]` - (client) Creates an Angular factory and corresponding test script based on the provided name.

## Cloud Stack

> If you need access to a part of the cloud stack, IM me and I'll get you access.

Part | Tech | Purpose | Details
--- | --- | --- | ---
Source Code | [Github](https://github.com/camman3d/RoadAmico) | Storing and tracking code | If you need contributor access you can IM me (camman3d)
Platform | Heroku | Application Hosting | The application (Heroku name: road-amico) is running on Heroku. It is automatically deployed here via the [[Deployment Pipeline]].
Continuous Integration | [Travis CI](https://travis-ci.org/camman3d/RoadAmico) | Validation and Deployment | When there are changes made to the application then Travis will take the latest version, run all the test cases, and then if they pass build and deploy the application to Heroku.
Database | [mongolab](https://www.mongolab.com/) (MongoDB) | Application data storage | You can access it by logging into Heroku and navigating to it via the add-ons