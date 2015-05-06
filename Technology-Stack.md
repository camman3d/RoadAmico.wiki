Part | Tech | Purpose | Details
--- | --- | --- | ---
Platform | Heroku | Hosting the web application. | The application (Heroku name: road-amico) is running on Heroku. It is automatically deployed here via the [[Deployment Pipeline]].
Continuous Integration | [Travis CI](https://travis-ci.org/camman3d/RoadAmico) | Validating the application and deployment. | When there are changes made to the application then Travis will take the latest version, run all the test cases, and then if they pass build and deploy the application to Heroku.
Database | MongoDB | Application data is stored here. | We are using [mongolab](https://www.mongolab.com/). You can access it by logging into Heroku and navigating to it via the add-ons