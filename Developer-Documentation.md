# Getting Started
## Environment Setup

## Useful commands

- __Create a prisma migration__: npx prisma migrate dev --name {NAME_OF_THE_MIGRATION}

# Requirements
Throughout the development process, each step outlined below has a specific set of requirements to be considered "done". The following sections outline the typical flow of development, requirements must be met in order for the associated feature or task to be integrated into the application. A feature is not considered complete until all requirements have been met.

## Testing
1. Test coverage shall maintain 85% C0 code coverage.
2. Tests shall be randomized when possible (i.e. an input string should always be random rather than constant).
3. Test data shall not persist between tests.
4. Tests must be passing.
5. Tests shall be written for new functionality implemented.
6. Tests shall be written prior to work on a new feature.

## Feature Implementation
1. A feature shall be written in the form of a user story.
2. A feature shall be reviewed via a pull request and must meet all pull requests requirements.
3. A feature shall have all new and existing tests passing.
4. A feature shall have the approval of atleast one additional maintainer.
5. A feature shall include test coverage over new functionality added.
6. A feature shall have all code linting requirements met.

## Pull Requests
1. Pull requests shall require approval of one other maintainer before a merge can take place.
2. Pull requests shall have all portions of the pipeline passing before a merge can take place.
3. Pull requests shall have all required fields of the template included and filled out to the best of the author's ability.
4. Pull requests shall be merged to the develop branch.

At the end of each sprint, the current state of the develop branch is tested and then merged into main to be rolled out to the product.

# Stack
We have decided to follow several of the tools used in the [t3 stack](https://create.t3.gg/)

- Prisma: MySQL DB tool
- tRPC: Type safe RPC backend API
- NextJS: Website development framework
- TailWindCSS: Functional CSS
- TypeScript: Type safety with JavaScript
- eslintrc/prettier: Code linting using the prettier ruleset
- playwright: Behavioral (browser) end-to-end tests
- JUnit: functional tests
- Github Actions: CI/CD