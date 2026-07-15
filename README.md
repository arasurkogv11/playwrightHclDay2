# playwrightHclDay2

This repository contains Day 2 Playwright automation tasks for checkbox, page actions, locator practice, and advanced locator scenarios.

## Folder Structure

```
Playwright/Day2-TS/
├── .gitignore
├── package.json
├── playwright.config.js
├── README.md
└── tests/
    ├── locators.spec.js
    ├── checkbox-locators.spec.js
    ├── page-actions.spec.js
    └── advanced-locators.spec.js
```

---

## Setup

```bash
cd Playwright/Day2-TS
npm install
npx playwright install
```

---

## Run Tests

```bash
# Run ALL tests
npm test

# Run Task 1 only
npm run test:task1

# Run Task 2 only
npm run test:task2

# Run Part 2 only
npm run test:part2

# Run Part 3 only
npm run test:part3

# View HTML Report
npm run report
```

---

## Locator Strategies Used (Task 1)

| Strategy          | Example Used                              |
|-------------------|-------------------------------------------|
| getByRole()       | Submit button                             |
| getByLabel()      | Full Name input                           |
| getByPlaceholder()| Email input                               |
| getByText()       | "Text Box" heading                       |
| locator()         | Current Address (#currentAddress)         |
| CSS Selector      | textarea#permanentAddress                 |
| XPath             | //input[@id="userName"]                 |

---

## Test Sites

- https://demoqa.com/text-box
- https://demoqa.com/checkbox
- https://demoqa.com/radio-button
- https://demoqa.com/buttons
- https://the-internet.herokuapp.com/add_remove_elements/
- https://the-internet.herokuapp.com/checkboxes
- https://the-internet.herokuapp.com/dropdown

