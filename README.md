# Selenium Automation Framework

A modular, production-ready UI test automation framework built with **Selenium WebDriver**, **Java**, **TestNG**, and **Maven** — following the **Page Object Model (POM)** design pattern.

Built and maintained by [Yokesprabhu D](https://linkedin.com/in/yokesprabhu-d-b76216b2) — Senior QA Engineer | SDET with 5 years of experience delivering automation frameworks in regulated Life Sciences environments at Medtronic (via Cognizant).

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Selenium WebDriver 4.x | Browser automation |
| Java 11 | Programming language |
| TestNG 7.x | Test execution and assertions |
| Maven | Build and dependency management |
| WebDriverManager | Automatic browser driver management |
| ExtentReports | HTML test execution reports |
| Log4j2 | Logging |
| Page Object Model | Framework design pattern |

---

## Framework Structure

```
selenium-automation-framework/
├── src/test/java/com/yokesprabhu/
│   ├── config/
│   ├── pages/
│   │   ├── BasePage.java          # Parent page with reusable methods
│   │   ├── LoginPage.java         # Login screen page object
│   │   └── InventoryPage.java     # Products page object
│   ├── tests/
│   │   ├── BaseTest.java          # Setup, teardown, screenshot on failure
│   │   ├── LoginTest.java         # Login test cases
│   │   └── InventoryTest.java     # Inventory test cases
│   └── utils/
│       ├── ConfigReader.java      # Reads config.properties
│       ├── DriverManager.java     # ThreadLocal WebDriver (parallel-safe)
│       ├── WaitUtils.java         # Explicit wait helpers
│       └── ScreenshotUtils.java   # Auto-screenshot on failure
├── src/test/resources/
│   ├── config.properties          # Browser, URL, credentials, timeouts
│   └── testng.xml                 # Test suite configuration
├── reports/                       # Generated test reports and screenshots
├── .gitignore
└── pom.xml
```

---

## Key Features

- **Page Object Model** — clean separation of test logic and UI locators
- **ThreadLocal WebDriver** — thread-safe for parallel test execution
- **Auto browser driver management** — no manual chromedriver downloads needed
- **Explicit waits** — no hardcoded `Thread.sleep()` anywhere in the framework
- **Auto screenshot on failure** — every failed test captures a screenshot automatically
- **Data-driven ready** — config.properties externalises all test data
- **Cross-browser support** — Chrome, Firefox, Edge via single config change
- **Headless mode** — set `headless=true` in config.properties for CI pipelines

---

## Prerequisites

- Java 11 or higher
- Maven 3.6 or higher
- Chrome / Firefox / Edge browser installed

---

## How to Run

**Run all tests:**
```bash
mvn clean test
```

**Run specific test class:**
```bash
mvn clean test -Dtest=LoginTest
```

**Run in headless mode (for CI/CD):**
```bash
# Set headless=true in config.properties, then:
mvn clean test
```

**Run with a different browser:**
```bash
# Change browser=firefox in config.properties, then:
mvn clean test
```

---

## Configuration

Edit `src/test/resources/config.properties` to change:

```properties
browser=chrome          # chrome | firefox | edge
headless=false          # true for CI/CD pipelines
base.url=https://...    # target application URL
implicit.wait=10        # seconds
explicit.wait=20        # seconds
```

---

## Test Reports

After execution, HTML reports are generated in the `reports/` folder.
Screenshots of failed tests are saved in `reports/screenshots/`.

---

## CI/CD Integration

This framework is designed for Jenkins CI/CD integration:

```groovy
// Jenkinsfile snippet
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                sh 'mvn clean test'
            }
        }
        stage('Reports') {
            steps {
                publishHTML([reportDir: 'reports', reportFiles: 'index.html'])
            }
        }
    }
}
```

---

## Author

**Yokesprabhu D**
Senior QA Engineer | SDET
Chennai, India
[LinkedIn](https://linkedin.com/in/yokesprabhu-d-b76216b2) | yokesdhoni@gmail.com
