RoadAmico is automatically built and deployed with every commit to master.

[Travis CI](https://travis-ci.org/camman3d/RoadAmico) is triggered when there is a commit. It pulls the latest code and runs the test cases. This behavior is configured in the [.travis.yml](https://github.com/camman3d/RoadAmico/blob/master/.travis.yml) file.

If all the test cases pass then Travis will build the code and deploy it to Heroku. This behavior is configured in the [travis/after_success.sh](https://github.com/camman3d/RoadAmico/blob/master/travis/after_success.sh) script.