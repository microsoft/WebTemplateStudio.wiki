Generate-test scripts:
- generates all the different permutations of a fullstack project (without azure services)
- will detect if anything interferes with the corets cli calls 
run-test script:
- downloads all the dependencies for the generated project, run yarn start and yarn test on all the generated projects
- will test if there are issues with the server side code (will detect traceback errors)
- run the existing unit tests for each project