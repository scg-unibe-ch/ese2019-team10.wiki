# Goal
Find errors and report them so that they can be fixed.

## Specific Goals
* Validate that the response of the API endpoints is expected.
* Test that the API returns the correct data to the frontend.
* Ensure that the frontend forms and interfaces work properly.

# Backend
The backend was tested using [Postman](https://www.getpostman.com/), you can find our Postman tests [here](https://github.com/scg-unibe-ch/ese2019-team10/tree/develop/backend/postman-tests).

# Frontend
Besides manually and interactively testing the frontend and validating the API calls and responses by printing the result on the console and watching what was happening in the network tab in the developer tools, we used [Karma](https://karma-runner.github.io) for unit testing which can be run with `ng test`; and [Protractor](http://www.protractortest.org/) for end-to-end-testing which are [here](https://github.com/scg-unibe-ch/ese2019-team10/tree/master/frontend/e2e) in our repository and can be run with `ng e2e`.

For the forms and interfaces we tested each [user story](https://github.com/scg-unibe-ch/ese2019-team10/wiki/User-Stories) and the acceptance criteria in the [epics](https://github.com/scg-unibe-ch/ese2019-team10/wiki/Epics).