# Structure tests

## Table of contents
- [How to run structure tests locally](#How-to-run-structure-tests-locally)
- [Adding a new structure test](#Adding-a-new-structure-test)
- [Updating a snapshot](#Updating-a-snapshot)

## How to run structure tests locally
- `cd` into `tests/structure-tests`
- Run `npm i` or `npm install`
- In a separate terminal, run formbuilder with `dotnet run`
  - You can run formbuilder in IIS through Visual Studio, if you do you need to change the `baseUrl` value in `cypress.json`
- Run `npm run start`. This should open a browser with the list of Cypress tests

<img src="./Cypress-structure-test-runner.jpg" width="40%" height="40%">

- To run all the tests, click on `Run ** integration specs` in the upper right hand corner
- Each test will run and show you pass/fail information

<img src="./Cypress-structure-test-results.jpg" width="40%" height="40%">

### Common reasons for failure
- If your test returns a 500 when navigating to the form page, it's likely there is a Property missing from the form json or your BaseUrl Property does not match your test url

<img src="./Cypress-structure-test-page-not-found.jpg" width="40%" height="40%">

- The snapshot is different
  - Before you generate a new snapshot, make sure that the DOM structure change is expected behaviour

<img src="./Cypress-structure-test-snapshot-different.jpg" width="40%" height="40%">

## Adding a new structure test
- Add your test json to the main `dsl` folder in formbuilder, and make sure it's prefixed with `ui-` so it doesn't get included in the git ignore
- Create a new folder in the `integration` folder, and inside that create an `index.js` file and a `snapshot.js` file
- In the `snapshot.js` file, add an empty object `{ }`
- In the `index.js` file you write your tests
  - `describe` is the name of the group of tests, this should be the name of the Component being tested and the same as the name of the folder
  - `it` is the name of the test, this should be descriptive of the configuration or page of the Component being tested

<img src="./Cypress-structure-test-indexjs.jpg" width="40%" height="40%">

- Run the test and this should update the `snapshot.js` file with the current DOM

## Updating a snapshot
- Once you are sure that a `snapshot.js` should be updated, remove the contents of the file and replace with an empty object `{ }`
- Run the test and this should update the `snapshot.js` file with the new DOM