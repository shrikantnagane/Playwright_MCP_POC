# Quick Command Reference

## Installation & Setup

```bash
# Install all dependencies
npm install

# Install Playwright browsers
npx playwright install

# Verify installation
npx playwright --version
```

---

## Running Tests

### Run All Tests
```bash
npm test
```

### Run with Visible Browser (Headed Mode)
```bash
npm run test:headed
```

### Run Specific Test Suite
```bash
npm run test:signup      # Sign-up tests only
npm run test:login       # Login tests only
npm run test:e2e         # End-to-end tests only
npm run test:edge        # Edge case tests only
```

### Run Specific Test by Name
```bash
npx playwright test -g "TC_SIGNUP_001"
npx playwright test -g "successful sign up"
```

### Run Specific Test File
```bash
npx playwright test tests/signup.spec.ts
```

### Run Specific Browser
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

---

## Debug & Development

### Debug Mode (Interactive)
```bash
npm run test:debug
```

### Test UI (Interactive Dashboard)
```bash
npm run test:ui
```

### Run with Verbose Output
```bash
npx playwright test --verbose
```

### Generate HTML Report
```bash
npm run report
```

### Run with Screenshots
```bash
npx playwright test --screenshot=on
```

### Run with Video Recording
```bash
npx playwright test --video=on
```

---

## Environment & Configuration

### Check Node Version
```bash
node --version
npm --version
```

### Update Dependencies
```bash
npm update
```

### Clear Node Modules (If Issues)
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Code Quality

### Type Check (TypeScript)
```bash
npx tsc --noEmit
```

### List All Tests (Dry Run)
```bash
npx playwright test --list
```

---

## Reporting

### View HTML Report
```bash
npm run report
```

### Generate JUnit XML Report
```bash
# Configured in playwright.config.ts
# Runs automatically, output to: test-results/junit-report.xml
```

### Generate JSON Report
```bash
# Configured in playwright.config.ts
# Runs automatically, output to: test-results/results.json
```

---

## Advanced Options

### Run Tests in Parallel (N workers)
```bash
npx playwright test --workers=4
```

### Run Tests Serially (One at a time)
```bash
npx playwright test --workers=1
```

### Retry Failed Tests
```bash
npx playwright test --retries=2
```

### Increase Timeout
```bash
npx playwright test --timeout=60000
```

### Run with Specific Config
```bash
npx playwright test --config=playwright.config.ts
```

---

## CI/CD Integration

### For GitHub Actions
```bash
npm install
npx playwright install
npm test
```

### For Jenkins
```bash
#!/bin/bash
npm install
npm test
```

### Environment for CI
```bash
export CI=true
npm test
```

---

## Troubleshooting Commands

### Check Playwright Installation
```bash
npx playwright install --with-deps
```

### View System Information
```bash
npx playwright --version
node --version
npm --version
```

### Clear Cache
```bash
npx playwright install --clean
npm cache clean --force
```

### Test Single Page
```bash
npx playwright test --grep "HomePage"
```

---

## Common Workflows

### Complete Setup & First Test Run
```bash
npm install
npx playwright install
npm test
npm run report
```

### Development Cycle
```bash
# Make changes to test
npm run test:debug        # Debug the test
npm test                  # Run full suite
npm run report            # View results
```

### Before Committing
```bash
npm test                  # Run all tests
npm run report            # Generate report
# Review results, then commit
```

### For CI/CD Pipeline
```bash
npm install
npx playwright install --with-deps
npm test
# Reports auto-generated in test-results/
```

---

## Environment Variables

### Setting Variables (Windows PowerShell)
```powershell
$env:BASE_URL="https://www.demoblaze.com"
$env:CI="false"
npm test
```

### Setting Variables (Linux/Mac)
```bash
export BASE_URL="https://www.demoblaze.com"
export CI="false"
npm test
```

---

## Output Files Generated

After running tests, check:
- `test-results/html-report/` - HTML report
- `test-results/junit-report.xml` - JUnit XML
- `test-results/results.json` - JSON results
- `test-results/` - Screenshots/videos

---

## Project Scripts (from package.json)

| Command | What It Does |
|---------|-------------|
| `npm test` | Run all tests in headless mode |
| `npm run test:headed` | Run all tests with visible browser |
| `npm run test:debug` | Run in debug mode with inspector |
| `npm run test:ui` | Run with interactive UI |
| `npm run test:signup` | Run sign-up test suite |
| `npm run test:login` | Run login test suite |
| `npm run test:e2e` | Run end-to-end test suite |
| `npm run test:edge` | Run edge case test suite |
| `npm run report` | View HTML test report |

---

## Frequently Used Commands

### Daily Development
```bash
npm test                    # Quick test run
npm run test:headed         # See what's happening
npm run report              # Check results
```

### Before Push
```bash
npm test                    # Full test run
npm run report              # Verify all pass
```

### Debugging
```bash
npm run test:debug          # Interactive debugging
npm run test:ui             # Visual UI testing
```

---

## Tips & Tricks

### Run Tests Matching Pattern
```bash
npx playwright test --grep "login"
npx playwright test --grep "^(?!.*edge)"  # Exclude edge cases
```

### Generate Report After Tests
```bash
npm test && npm run report
```

### Run Tests with Specific Config
```bash
BASE_URL=https://staging.example.com npm test
```

### Measure Test Performance
```bash
time npm test
```

---

## Keyboard Shortcuts (Debug Mode)

- **P** - Step over
- **S** - Step into  
- **O** - Step out
- **C** - Continue
- **D** - Focus on inspector

---

## Resources

- **Framework Docs**: See README.md
- **Setup Guide**: See SETUP.md
- **Technical Details**: See FRAMEWORK_DOCUMENTATION.md
- **Test Results**: See TEST_EXECUTION_REPORT.md

---

**Version**: 1.0.0
**Last Updated**: March 25, 2024
