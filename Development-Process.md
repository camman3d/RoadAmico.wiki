The following is the basic workflow of developing RoadAmico.

1. Checkout the latest version of the code if you don't have it already
  * `git fetch` - Syncs your computer branches with GitHub
  * `git checkout [branch]` - Sets your code base to be a certain `[branch]`. The base branch is `master`
  * `git pull origin [branch]` - Retrieves updates to `[branch]` from GitHub
2. Run the development server
  * `mongod --dbpath ./data` - Runs Mongo DB
  * `grunt serve` - Starts Node.js running the Express server. This also opens the application in a browser. Whenever any updates are made the application is reloaded.
3. Develop the application
  * Add features incrementally.
  * Base your code off the existing code.
  * Use [Yeoman](https://github.com/camman3d/RoadAmico/wiki/Technology-Stack#yeoman) to scaffold out endpoints, routes and view, and factories.
4. Commit your changes, describing what you did.
  * `git add .` - Tells git to use all your changes
  * `git commit -m "message goes here"` - Tells git to save the changes. Replace the message with something meaningful
5. Push your changes to GitHub
  * `git push origin [branchName]` replacing `[branchName] with the name of the branch you are committing to.