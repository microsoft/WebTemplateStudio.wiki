# Client Tests 

Currently, we use [Jest](https://jestjs.io/docs/en/tutorial-react) for our unit tests which was set up by [create-react-app](https://github.com/facebook/create-react-app).

To run the client tests, go to `src/client` and run `CI=true yarn test` to run all the tests. Running this execute tests in files that end with `*.{spec,test}.{js,jsx,ts,tsx}`.

Future areas for tests are:
- Selectors
- Actions/Reducers

Integration testing between client and extension was not explored. Methods on integration testing should be consulted with via the VSCode team.

# Extension Tests

TODO

# Template Tests
Generate-test scripts
- generates all the different permutations of a fullstack project (without azure services)
- will detect if anything interferes with the corets cli calls 
run-test script:
- downloads all the dependencies for the generated project, run yarn start and yarn test on all the generated projects
- will test if there are issues with the server side code (will detect traceback errors)
- run the existing unit tests for each project

