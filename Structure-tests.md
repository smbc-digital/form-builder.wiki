# Structure tests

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


## Updating a snapshot