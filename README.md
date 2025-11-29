# Next.js Production Testing Suite

A comprehensive End-to-End testing implementation featuring extensive test coverage for complex user flows, authentication workflows, and full-stack operations using [Playwright](https://playwright.dev/). This repository demonstrates production-grade automated testing practices for Next.js applications with Prisma ORM and NextAuth.js.

## Testing Philosophy

This project emphasizes **heavy flow testing** and **comprehensive test coverage** across all critical user journeys:
- ✅ Complete authentication flows (login, logout, session management)
- ✅ Complex multi-step user interactions
- ✅ Database state validation and data integrity checks
- ✅ API endpoint testing with various scenarios
- ✅ Protected route access control verification
- ✅ Cross-browser compatibility testing
- ✅ CI/CD integration with automated test execution

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/en/) (v14.15.4 or higher)
- [Docker](https://www.docker.com/) (v20.10.2 or higher)

### Usage

1. Clone the repo
   ```sh
   git clone
   ```
2. Install local and browser dependencies
   ```sh
   npm install && npx playwright install
   ```
3. Run local test server

   ```sh
   docker-compose down && docker-compose build --no-cache && docker-compose up
   ```

   The server will be automatically configured in 5 Steps (see `./docker-compose.yml`):

   1. Initializion of a empty mysql database
   2. Preperation of the nextjs docker image (see `./Dockerfile`)
   3. Import of the database schema (configured in `./prisma/schema.prisma`)
   4. Import of the database seed data (configured in `./prisma/seed.ts`)
   5. Starting the server on port 3000

4. Run the tests

   ```sh
   npm run test:e2e
   ```

   or in order to have a visual representation of the tests you can use the playwright vscode extension.

   https://user-images.githubusercontent.com/25990007/233356809-d2f33e43-1635-47ce-be48-382889e23199.mp4

## Additional Information

### Comprehensive Test Coverage

Our testing suite (`./e2e`) provides extensive coverage across multiple dimensions:

**Flow Testing:**
- Complete user journeys from authentication to task completion
- Multi-step workflows with state persistence validation
- Error handling and edge case scenarios
- Cross-functional integration testing

**Technical Implementation:**
- Tests written in TypeScript using [Playwright Test Framework](https://playwright.dev/docs/test-intro)
- Headless browser execution for CI/CD pipelines
- Visual testing support via [Playwright VSCode Extension](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)
- Automated browser detection and cross-browser testing
- Session state management and authentication persistence

**Test Categories:**
- `navigation.spec.ts` - Full navigation flow coverage
- `tasks.spec.ts` - Complete CRUD operation testing with validation
- Global setup scripts for consistent test environment initialization

### Continuous Integration

The repository implements production-ready CI/CD testing workflows:
- Automated test execution on every push and pull request
- Configuration available in `./.github/workflows/testing.yml`
- Dockerized test environment matching production setup
- Test results integrated into Pull Request reviews
- Comprehensive test reporting in GitHub Actions tab
