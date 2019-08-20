Generate-test scripts:
- generates all the different permutations of a fullstack project (without azure services)
- will detect if anything interferes with the corets cli calls 
run-test script:
- downloads all the dependencies for the generated project, run yarn start and yarn test on all the generated projects
- will test if there are issues with the server side code (will detect traceback errors)
- run the existing unit tests for each project

Client Tests 

TODO BELOW ARE OLD DOCS

Opportunities to Unit Test
The following parts of the client are commonly tested in a React application:
-	Selectors
-	Actions/Reducers
-	Components (Snapshot testing via Jest)
Selectors contain a large amount of business logic; therefore, testing selectors should be one of the first things tested in the codebase. Actions and reducers should be tested if there is heavy modification for a payload within a reducer before it is saved into the application state. However, proper usage of TypeScript can often ensure the correct data eventually ends up in the right place.
Integration testing was not explored between the client and extension. Methods on integration testing should be consulted with via the VSCode team.
Relevant Documentation (common testing frameworks):
-	https://mochajs.org/
-	https://www.chaijs.com/
-	https://jestjs.io/en/
-	https://jestjs.io/docs/en/snapshot-testing
Future
Ejecting
The client was built off Create-React-App with TypeScript. This has its advantages (it hides a lot of complexity) but some packages require the configuration files to be modified, which aren’t exposed in CRA. If a config file needs to be changed in order to obtain some functionality, CRA has exposed and `eject` command that exposes all the configuration options.
Redux-Saga
Thunks are a great way to fire off multiple actions to complete an operation (something like login, for example, may fire off a spinner, update redux with profile information, update certain components with profile information) but its use case is limited beyond simple actions and asynchronous requests. It also does not have access to the global application state, thus severely limiting the data that it can affect.
Redux-Sagas solve many limitations of thunks by both modularizing business logic into one area (much like selectors) and giving it access to the global application state. If, in development, more complex side effects are required when firing off a redux-action, consider including Redux-Sagas into the codebase.
Relevant Documentation:
-	https://facebook.github.io/create-react-app/docs/available-scripts#npm-run-eject
-	https://github.com/redux-saga/redux-saga
