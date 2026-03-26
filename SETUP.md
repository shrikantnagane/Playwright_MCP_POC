# Setup & Installation Guide

## Complete Setup Instructions for Playwright DemoBlaze Framework

### System Requirements
- Windows 10/11, macOS 10.15+, or Linux
- Node.js 16.0.0 or higher
- npm 7.0.0 or higher
- 500MB free disk space

### Installation Steps

#### 1. Install Node.js (if not already installed)
- Download from: https://nodejs.org/
- Install LTS version (v18.x or higher recommended)
- Verify installation:
  ```bash
  node --version
  npm --version
  ```

#### 2. Navigate to Project Directory
```bash
cd C:\Users\YourUsername\Desktop\playwright-demoblaze
```

#### 3. Install Project Dependencies
```bash
npm install
```

This will install:
- `@playwright/test@1.40.0` - Main testing framework
- `typescript@5.3.0` - TypeScript support
- `@types/node@20.10.0` - Node.js type definitions

#### 4. Install Playwright Browsers
```bash
npx playwright install
```

This downloads browsers for:
- Chromium
- Firefox
- WebKit

#### 5. Verify Setup
```bash
npx playwright --version
npx tsc --version
```

### Running Your First Test

#### Quick Test Run
```bash
npm test
```

#### Run with Browser Visible
```bash
npm run test:headed
```

#### Run Specific Test Suite
```bash
npm run test:signup     # Run sign-up tests only
npm run test:login      # Run login tests only
npm run test:e2e        # Run end-to-end tests
npm run test:edge       # Run edge case tests
```

#### View Test Results
```bash
npm run report
```

### Project Structure Explained

```
playwright-demoblaze/
├── src/
│   ├── pages/              # Page Object Models
│   │   ├── BasePage.ts     # Base functionality
│   │   ├── HomePage.ts
│   │   ├── AuthPage.ts
│   │   ├── ProductPage.ts
│   │   ├── CartPage.ts
│   │   └── index.ts
│   ├── fixtures/
│   │   └── page-fixtures.ts # Test fixtures
│   └── utils/
│       └── test-data.ts    # Test constants
├── tests/
│   ├── signup.spec.ts       # 8 test cases
│   ├── login.spec.ts        # 9 test cases
│   ├── e2e-flow.spec.ts     # 5 test cases
│   └── edge-cases.spec.ts   # 10 test cases
├── test-results/            # Reports generated here
├── playwright.config.ts     # Configuration
├── tsconfig.json            # TypeScript config
├── package.json
└── README.md
```

### Configuration Files

#### playwright.config.ts
Main configuration for test execution:
- Base URL: `https://www.demoblaze.com`
- Browsers: Chromium, Firefox, WebKit
- Reporting: HTML, JUnit XML, JSON
- Timeouts: 30 seconds default
- Retries: 0 in dev, 2 in CI

#### tsconfig.json
TypeScript configuration:
- Target: ES2020
- Strict mode: enabled
- Module: ESNext
- Source maps: enabled

### Common npm Commands

```bash
# Run all tests
npm test

# Run tests in headless mode (default)
npm test

# Run tests with visible browser
npm run test:headed

# Run tests in debug mode
npm run test:debug

# Run tests with interactive UI
npm run test:ui

# Run only signup tests
npm run test:signup

# Run only login tests
npm run test:login

# Run E2E tests
npm run test:e2e

# Run edge case tests
npm run test:edge

# View HTML report
npm run report
```

### Test Execution Timeline

Each test typically takes:
- Sign-up tests: 30-45 seconds
- Login tests: 40-60 seconds
- E2E tests: 60-90 seconds
- Edge case tests: 45-75 seconds

Total execution time: ~4-5 minutes for full suite

### Expected Output

After running `npm test`:
```
Running tests in 1 worker with chromium, firefox, webkit

Sign Up Functionality
  ✓ TC_SIGNUP_001: Successful sign up...
  ✓ TC_SIGNUP_002: Sign up with existing username...
  ...

Log In Functionality
  ✓ TC_LOGIN_001: Successful login...
  ...

End-to-End Flow
  ✓ TC_E2E_001: Complete purchase flow...
  ...

Edge Cases and Error Scenarios
  ✓ TC_EDGE_001: SQL injection attempt...
  ...

32 passed (2 minutes)
```

### Troubleshooting

#### Issue 1: "npm: command not found"
**Solution**: Node.js not installed. Download from nodejs.org

#### Issue 2: "Module not found"
**Solution**: Run `npm install` again
```bash
npm install
```

#### Issue 3: "Playwright browsers not found"
**Solution**: Install browsers
```bash
npx playwright install
```

#### Issue 4: Tests timeout
**Solution**: Increase timeout in playwright.config.ts
```typescript
use: {
  navigationTimeout: 30000,
  actionTimeout: 10000,
},
```

#### Issue 5: Port already in use
**Solution**: The application uses the web, not a local server. Check firewall settings.

### Performance Optimization

1. **Parallel Execution** (Default)
   - Tests run across multiple workers
   - Faster feedback

2. **Browser Selection**
   - Run only chromium for faster tests: Add `--project=chromium` to npm test

3. **Headless Mode** (Default)
   - Faster than headed mode
   - Better for CI/CD

### Debugging Tests

#### Run single test with debug
```bash
npx playwright test tests/signup.spec.ts --debug
```

#### Run in UI mode (interactive)
```bash
npm run test:ui
```

#### Enable verbose logging
```bash
npx playwright test --debug
```

### CI/CD Integration

#### For GitHub Actions
Create `.github/workflows/test.yml`:
```yaml
name: E2E Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm install
      - run: npx playwright install
      - run: npm test
```

### Next Steps

1. ✅ Installation complete
2. Run first test: `npm test`
3. View results: `npm run report`
4. Review test cases in `tests/` folder
5. Customize for your needs

### Support Resources

- [Playwright Docs](https://playwright.dev)
- [Test Report Examples](test-results/)
- [Page Object Models](src/pages/)
- [Test Data](src/utils/test-data.ts)

---

**You're all set! Happy testing! 🚀**
