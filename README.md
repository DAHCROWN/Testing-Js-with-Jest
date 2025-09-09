# Jest Unit Testing Examples

This repository demonstrates basic usage of [Jest](https://jestjs.io/), a delightful JavaScript testing framework, with simple examples and explanations. It is intended as a reference for learning and for quick copy-paste of common test patterns.

## Getting Started

### Prerequisites

- Node.js (v14 or higher recommended)
- npm

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/jest-unit-testing-examples.git
   cd jest-unit-testing-examples
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running Tests

To run all tests:

```bash
npm test
```

### Useful Jest CLI Flags

You can add flags to the `npm test` or `jest` command to get more information or customize the output. Some useful flags include:

- `--verbose` — Show individual test results with the test suite hierarchy
- `--coverage` — Generate a code coverage report
- `--watch` — Run tests related to changed files, and rerun them on file changes
- `--watchAll` — Continuously run all tests on every file change
- `--runInBand` — Run tests serially in the current process (useful for debugging)
- `--detectOpenHandles` — Helps track down async operations that are keeping Jest from exiting
- `--bail` — Stop running tests after the first failure
- `--testNamePattern="pattern"` — Only run tests with names matching the pattern
- `--testPathPattern="pattern"` — Only run tests in files with paths matching the pattern
- `--silent` — Prevent Jest from printing messages to the console

**Example:**

```bash
npm test -- --verbose --coverage
```

For a full list of options, run:

```bash
npx jest --help
```

## Example: `sum` Function

The `
