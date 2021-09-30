# Structure tests

## How to run structure tests locally
- `cd` into `tests/structure-tests`
- Run `npm i` or `npm install`
- In a separate terminal, run formbuilder with `dotnet run`
  - You can run formbuilder in IIS through Visual Studio, if you do you need to change the `baseUrl` value in `cypress.json`
- Run `npm run start`. This should open a browser with the list of Cypress tests
![image](./Cypress-structure-test-runner.jpg)
[[/Cypress-structure-test-runner.jpg|Example of the Cypress test runner]]

## Adding a new structure test


## Updating a snapshot