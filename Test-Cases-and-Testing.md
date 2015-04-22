# Running Test Cases

You can run all the test cases with the command:

```
grunt test
```

You can run just the server- or client- side tests with:

```
grunt test:server
grunt test:client
```

# Developing Test Cases

## Server-side tests

Server-side tests use [mocha.js](http://mochajs.org/).

To access an endpoint, use **supertest**.

```javascript
var request = require('supertest');
var should = require('should');
var app = require('../../app');

describe('Group API', function () {
  it('should return a list of groups', function (done) {
    request(app)
      .get('/api/groups')
      .expect(200)
      .expect('Content-Type', /json/)
      .end(function(err, res) {
        if (err) return done(err);
        res.body.should.be.instanceof(Array);
        done();
      });
  });
});
```

To test authenticated endpoints, you set the authorization header using the auth service:

```javascript
var request = require('supertest');
var should = require('should');
var app = require('../../app');
var auth = require('../../auth/auth.service');

describe('Group API', function () {
  it('should get a list of things', function (done) {
    request(app)
      .get('/api/groups/unapproved')
      .set('Authorization', 'Bearer ' + auth.signToken(user))
      .expect(200)
      .end(function(err, res) {
        if (err) return done(err);
        // TODO: Do test
        done();
      });
  });
});
```

## Client-side test

Client-side tests are tests of Angular components. They are driven by [Karma](http://karma-runner.github.io/0.12/index.html).
