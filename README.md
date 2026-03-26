# Playwright DemoBlaze Automation Framework

A comprehensive, production-ready Playwright automation framework implemented with the Page Object Model (POM) pattern for testing the DemoBlaze e-commerce website.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Test Cases](#test-cases)
- [POM Architecture](#pom-architecture)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## 🎯 Overview

This framework provides:
- **Complete Page Object Model** implementation for maintainability and scalability
- **Comprehensive test coverage** including sign-up, login, product browsing, and checkout flows
- **Multiple test scenarios** covering happy path and edge cases
- **TypeScript** for type safety and better IDE support
- **Parallel test execution** across multiple browsers (Chromium, Firefox, WebKit)
- **Detailed reporting** with HTML, JUnit, and JSON formats
- **Screenshot and video capture** on test failures
- **Reusable fixtures** for page object initialization

## 📁 Project Structure

```
playwright-demoblaze/
├── src/
│   ├── pages/                    # Page Object Model classes
│   │   ├── BasePage.ts           # Base class with common functionality
│   │   ├── HomePage.ts           # Home page object
│   │   ├── AuthPage.ts           # Authentication (Sign up/Login) page object
│   │   ├── ProductPage.ts        # Product details page object
│   │   ├── CartPage.ts           # Shopping cart page object
│   │   └── index.ts              # Exports all page objects
│   ├── fixtures/
│   │   └── page-fixtures.ts      # Playwright test fixtures
│   └── utils/
│       └── test-data.ts          # Test data constants and utilities
├── tests/
│   ├── signup.spec.ts            # Sign-up functionality tests (8 test cases)
│   ├── login.spec.ts             # Login functionality tests (9 test cases)
│   ├── e2e-flow.spec.ts          # End-to-end flow tests (5 test cases)
│   └── edge-cases.spec.ts        # Edge cases and error scenarios (10 test cases)
├── test-results/                 # Test execution reports
├── playwright.config.ts          # Playwright configuration
├── tsconfig.json                 # TypeScript configuration
├── package.json                  # Project dependencies
└── README.md                     # This file
```

## ✨ Features

### Page Object Model Classes

1. **BasePage.ts**
   - Shared functionality for all page objects
   - Common methods for navigation, clicking, filling text
   - Alert and dialog handling
   - Screenshot and element visibility methods

2. **HomePage.ts**
   - Category navigation (Phones, Laptops, Monitors)
   - Product listing and navigation
   - Carousel controls

3. **AuthPage.ts**
   - Sign-up modal handling
   - Login modal handling
   - Form filling and submission
   - Alert message capture

4. **ProductPage.ts**
   - Product details navigation
   - Add to cart functionality
   - Product information retrieval

5. **CartPage.ts**
   - Cart item management
   - Product deletion from cart
   - Checkout form handling
   - Order placement

### Test Coverage

#### Sign-Up Tests (signup.spec.ts)
- TC_SIGNUP_001: Successful sign up with valid credentials
- TC_SIGNUP_002: Sign up with existing username should fail
- TC_SIGNUP_003: Sign up with empty username field
- TC_SIGNUP_004: Sign up with empty password field
- TC_SIGNUP_005: Sign up modal can be closed by close button
- TC_SIGNUP_006: Verify sign up form structure
- TC_SIGNUP_007: Sign up with special characters in password
- TC_SIGNUP_008: Sign up with very long username

#### Login Tests (login.spec.ts)
- TC_LOGIN_001: Successful login with valid credentials
- TC_LOGIN_002: Login with invalid username
- TC_LOGIN_003: Login with wrong password
- TC_LOGIN_004: Login with empty username field
- TC_LOGIN_005: Login with empty password field
- TC_LOGIN_006: Login modal can be closed by close button
- TC_LOGIN_007: Multiple login attempts with wrong credentials
- TC_LOGIN_008: Verify login form structure
- TC_LOGIN_009: Login with case-sensitive username

#### End-to-End Flow Tests (e2e-flow.spec.ts)
- TC_E2E_001: Complete purchase flow (Sign up → Browse → Add to Cart → Checkout)
- TC_E2E_002: Login existing user → Browse categories → Select Dell laptop → Add to Cart
- TC_E2E_003: Add multiple products to cart and verify total
- TC_E2E_004: Browse different categories (Phones, Laptops, Monitors)
- TC_E2E_005: Logout after purchase flow

#### Edge Cases & Error Scenarios (edge-cases.spec.ts)
- TC_EDGE_001: SQL injection attempt in username field
- TC_EDGE_002: XSS attempt in username field
- TC_EDGE_003: Checkout with empty cart
- TC_EDGE_004: Submit order with missing required fields
- TC_EDGE_005: Negative price handling
- TC_EDGE_006: Rapid add to cart clicks
- TC_EDGE_007: Special characters in credit card field
- TC_EDGE_008: Delete product from cart and verify total updates
- TC_EDGE_009: Cart persistence - reload page maintains cart
- TC_EDGE_010: Year field with invalid year value

**Total: 32 Production-Ready Test Cases**

## 🔧 Prerequisites

- **Node.js**: 16.0.0 or higher
- **npm**: 7.0.0 or higher
- **OS**: Windows, macOS, or Linux

## 📦 Installation

### Step 1: Clone or extract the project

```bash
cd playwright-demoblaze
```

### Step 2: Install dependencies

```bash
npm install
```

This will install:
- `@playwright/test` - Playwright testing framework
- `typescript` - TypeScript support
- All required type definitions

### Step 3: Install Playwright browsers (optional)

If browsers are not automatically installed:

```bash
npx playwright install
```

### Step 4: Verify installation

```bash
npx playwright --version
```

## ⚙️ Configuration

### playwright.config.ts

The configuration file includes:
- Base URL: `https://www.demoblaze.com`
- Test directory: `./tests`
- Multiple browser testing: Chromium, Firefox, WebKit
- Mobile viewport testing
- Screenshot and video capture on failures
- HTML and JUnit reporting

### Environment Variables

Create a `.env` file in the root directory (optional):

```env
BASE_URL=https://www.demoblaze.com
CI=false
```

## 🚀 Running Tests

### Run all tests

```bash
npm test
```

### Run tests in headed mode (browser visible)

```bash
npm run test:headed
```

### Run specific test file

```bash
npm run test:signup
npm run test:login
npm run test:e2e
npm run test:edge
```

### Run tests in debug mode

```bash
npm run test:debug
```

### Run tests in UI mode (interactive)

```bash
npm run test:ui
```

### View test report

```bash
npm run report
```

## 📊 Test Execution Screenshots

### Home Page
![Home Page](01-home-page.png)

### Product Details Page
![Product Details](02-product-detail.png)

### Shopping Cart
![Shopping Cart](03-cart-page.png)

### Checkout Form
![Checkout Form](04-order-form.png)

## 🎯 POM Architecture

### Locator Strategy (Priority Order)

1. **Role-based selectors** (preferred)
   ```typescript
   getByRole('button', { name: 'Add to cart' })
   getByRole('link', { name: 'MacBook air' })
   ```

2. **Text-based selectors**
   ```typescript
   getByText('Welcome')
   getByLabel('Username:')
   ```

3. **Test ID** (if available)
   ```typescript
   getByTestId('product-card')
   ```

4. **CSS/XPath** (last resort)
   ```typescript
   locator('button.primary')
   ```

### Method Naming Convention

- Action methods: `clickButton()`, `fillForm()`, `submitLogin()`
- Verification methods: `verifyElementVisible()`, `verifyCartNotEmpty()`
- Navigation methods: `navigateToCart()`, `goBackToHome()`
- Getter methods: `getProductTitle()`, `getTotalPrice()`

### Reusable Methods

Common operations in BasePage:
- `navigateTo(path)` - Navigate to URL
- `clickElement(locator)` - Click with wait
- `fillText(locator, text)` - Clear and fill input
- `waitForElementVisible(locator)` - Wait for visibility
- `handleAlert(accept)` - Handle JavaScript alerts
- `waitForAlertMessage()` - Capture alert text
- `takeScreenshot(filename)` - Save screenshot

## 📝 Best Practices

### 1. Test Independence
- Each test can run independently
- Setup/teardown in beforeEach/afterEach
- No shared state between tests

### 2. Resilience
- Use role-based selectors for stability
- Implement proper waits (not hard sleeps)
- Retry mechanisms for flaky operations

### 3. Maintainability
- Page objects encapsulate UI logic
- DRY principle - no duplicate code
- Clear, descriptive method names

### 4. Scalability
- Modular page object structure
- Reusable fixtures
- Centralized test data constants

### 5. Reporting
- HTML reports with screenshots
- Video recordings on failure
- JUnit XML for CI/CD integration

## 🐛 Troubleshooting

### Issue: Tests won't run
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: Browsers not found
```bash
# Reinstall Playwright browsers
npx playwright install
```

### Issue: Port already in use
- Change the base URL in playwright.config.ts or .env

### Issue: Timeout errors
- Increase timeout in playwright.config.ts `use.timeout`
- Check if website is accessible
- Verify network connectivity

### Issue: Test flakiness
- Increase wait timeouts
- Use role-based selectors instead of CSS
- Avoid hard-coded sleep delays

## 📈 Performance Tips

1. **Parallel Execution**: Tests run in parallel by default
2. **Browser Reuse**: Configure `fullyParallel: true` for faster execution
3. **Video Recording**: Enable only for failed tests to save storage
4. **Screenshot**: Capture only on failures

## 🔐 Security Considerations

- No hardcoded credentials in code
- Use environment variables for sensitive data
- Sanitize test data before logging
- Secure storage of test reports

## 📚 Additional Resources

- [Playwright Documentation](https://playwright.dev)
- [Page Object Model Best Practices](https://playwright.dev/docs/pom)
- [Assertion Methods](https://playwright.dev/docs/api/class-expect)

## 🤝 Contributing

To add new tests:

1. Create new test file in `tests/` directory
2. Use existing page objects or create new ones in `src/pages/`
3. Follow naming conventions (TC_MODULE_###)
4. Add descriptive comments
5. Ensure tests are independent

## 📄 License

MIT License - Feel free to use this framework for your projects

## 👨‍💻 Author

QA Automation Engineer - Playwright POM Framework

---

**Happy Testing! 🎉**
