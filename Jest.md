## Why Jest
- It takes care both nodejs and typescript
- It is widely used in Meta
- Compared to mocha
  - `ts-mocha` is not recognized by Webstorm
  - No simple way to configure for mocha test framework for Typescript
## Notes
- default test folder is `__tests__`, see in https://jestjs.io/docs/configuration#testregex-string--arraystring


### Setup jest for TS
- Prerequisites: `npm i -D jest typescript`
- Install: `npm i -D ts-jest @types/jest`
- Create config file `jest.config.js`: `npx ts-jest config:init`
- run: `npx jest`





