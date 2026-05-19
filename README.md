# Selenium Cucumber Automation Framework

End-to-end UI test automation framework for a web-based marketplace application,
built with Java, Selenium WebDriver, Cucumber (BDD), and TestNG, with Allure
reporting and Jenkins CI integration.

This is a representative portfolio framework. It demonstrates the architecture,
patterns, and engineering practices I use for building and maintaining stable
automation suites against complex single-page applications.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 11 |
| Build | Maven |
| Browser automation | Selenium WebDriver 4.x |
| BDD framework | Cucumber 7.x |
| Test runner | TestNG |
| Reporting | Allure |
| CI/CD | Jenkins (declarative pipeline) |
| Containerized runs | Kubernetes-hosted Jenkins agents |

---

## Architecture

```
Page Object Model (POM) + Cucumber BDD + TestNG runner + Allure reporting
```

Design principles:

- Every page object extends a shared `BasePage` containing reusable wait,
  click, JavaScript, and diagnostic helpers.
- Step definitions are intentionally thin — all Selenium interaction and
  synchronization logic lives in page objects.
- Driver lifecycle is fully hook-managed. Drivers are never created or quit
  inside pages or step definitions.
- Cross-step and cross-session state is shared through a ThreadLocal
  `ScenarioContext`, with role-scoped keys for multi-user flows.
- Credentials are resolved through a priority chain
  (system property → environment variable → config file) and are never
  hardcoded.

### My workflow for adding a test

1. Write the feature file first — scenario and steps in Gherkin.
2. Glue the Gherkin to code via thin step definitions.
3. Identify robust, stable locators (prefer IDs and semantic hooks over
   generated CSS classes or inline styles).
4. Create or extend the owning page object with the interaction logic.
5. Verify with the narrowest useful Maven tag filter before widening scope.

---

## Project Structure

```
.
├── Jenkinsfile
├── pom.xml
├── README.md
├── testng.xml
├── testng-smoke.xml
├── testng-regression.xml
└── src/
    └── test/
        ├── java/
        │   ├── config/
        │   │   ├── ConfigReader.java          # base/env config, priority chain
        │   │   ├── CredentialManager.java     # credential resolution
        │   │   ├── UserType.java              # PRIMARY / SECONDARY roles
        │   │   ├── UserCredentials.java
        │   │   └── AllureEnvironmentWriter.java
        │   ├── hooks/
        │   │   ├── Hooks.java                 # @Before/@After, screenshot on failure
        │   │   └── MultiSessionHooks.java     # dual-session driver setup
        │   ├── pages/
        │   │   ├── BasePage.java              # 50+ reusable helpers
        │   │   ├── LoginPage.java
        │   │   ├── HomePage.java
        │   │   ├── SearchPage.java
        │   │   ├── ProductListPage.java
        │   │   ├── ProductDetailPage.java
        │   │   ├── CartPage.java
        │   │   ├── CheckoutPage.java
        │   │   ├── PaymentPage.java
        │   │   ├── OrderPage.java
        │   │   ├── MessagingPage.java          # two-party transaction flow
        │   │   ├── ProfilePage.java
        │   │   └── SignUpPage.java
        │   ├── stepdefinitions/                # thin glue, delegates to pages
        │   │   ├── LoginSteps.java
        │   │   ├── SearchSteps.java
        │   │   ├── CheckoutSteps.java
        │   │   ├── PaymentSteps.java
        │   │   ├── MessagingSteps.java
        │   │   └── SignUpSteps.java
        │   ├── runners/
        │   │   ├── TestRunner.java
        │   │   ├── SmokeTestRunner.java
        │   │   └── RegressionTestRunner.java
        │   └── utils/
        │       ├── DriverFactory.java          # ThreadLocal primary driver
        │       ├── DualDriverManager.java      # primary + secondary drivers
        │       ├── ScenarioContext.java        # ThreadLocal state store
        │       ├── TestDataGenerator.java
        │       ├── ScreenshotUtil.java
        │       └── ImageGenerator.java
        └── resources/
            ├── config/
            │   ├── config.properties           # base defaults
            │   ├── config-dev.properties        # placeholders only
            │   └── config-prod.properties       # placeholders only
            ├── features/
            │   ├── login-smoke.feature
            │   ├── search.feature
            │   ├── product-detail.feature
            │   ├── checkout.feature
            │   ├── payment.feature
            │   ├── messaging.feature
            │   └── signup.feature
            ├── logback.xml
            └── testData/
                └── images/
```

---

## Key Engineering Practices

These are the stability rules the framework enforces. They are the difference
between a suite that passes once and a suite that stays green in CI.

1. **No `Thread.sleep()`** — every wait is condition-based (element state,
   document readiness, or a specific UI signal).
2. **State-first assertions** — verification prefers a persistent badge or
   status over a transient success toast, which is timing-sensitive.
3. **No driver creation in pages or steps** — centralized in a factory and
   hook layer so primary and dual-session drivers behave identically.
4. **Resilient locators** — IDs and semantic hooks are preferred. Inline-style
   and generated-class locators are treated as technical debt and replaced
   when stable hooks become available.
5. **Guarded readiness checks at high-impact transitions** — login, refresh,
   and cold-session entry points get explicit readiness waits to absorb
   network and CI variance.
6. **Headless/headed parity** — the suite runs in both modes; headless-only
   rendering differences are handled explicitly rather than masked with
   blanket retries.

---

## Dual-Session Testing

The framework supports true two-party scenarios — two independent browser
sessions driven within a single test — for flows that require two users
interacting in real time (for example, a buyer and a seller negotiating and
completing a transaction).

- A `@dual-session` tag activates a dedicated hook that creates an isolated
  secondary driver.
- Each session's state is kept separate via role-scoped context keys.
- Handoff points between the two sessions use explicit state checkpoints
  rather than timing assumptions.

---

## Failure Triage Discipline

Every investigated failure is classified before a fix is attempted:

- **Product defect** — the application is wrong; report with reproduction
  evidence, do not paper over it in the test.
- **Test defect** — the automation is wrong (stale locator, optimistic state
  assumption, synchronization gap).
- **Environment / network issue** — slow infra, cold session, CI variance.
- **Third-party dependency issue** — external service latency or flakiness.

Speculative fixes that do not address the classified root cause are reverted,
not left in place "just in case."

### Example: a real headless-only failure

A suite that passed in headed mode failed in headless CI: elements present in
the DOM and not hidden by CSS were invisible to visibility waits. Root cause
was a Chrome flag (`--disable-gpu`) that is appropriate for legacy headless but
breaks the compositor in modern headless mode (Chrome 112+), causing CSS
stacking and visibility to render incorrectly. Fix: remove the flag and
document why, to prevent reintroduction. Classified as an infrastructure
defect, not a test defect — no test logic was changed.

---

## Running the Tests

```bash
# Compile test sources only
mvn -DskipTests test-compile

# Dry-run step binding (no browser)
mvn test -Dcucumber.filter.tags="@smoke" -Dcucumber.execution.dry-run=true

# Targeted run
mvn clean test -Dheadless=false -Dcucumber.filter.tags="@checkout"

# Headless run
mvn clean test -Dheadless=true -Dcucumber.filter.tags="@smoke"

# CI profiles
mvn test -Pdev-ci
mvn test -Pprod-ci

# Allure report
mvn allure:serve      # serve live report
mvn allure:report     # generate static HTML
```

---

## CI/CD

A declarative `Jenkinsfile` drives the pipeline: source checkout, an
environment guard that prevents test runs against protected environments,
dependency resolution, the Selenium/Cucumber test stage, and Allure report
publishing as a post-build action. Agents run on Kubernetes-hosted Jenkins
infrastructure.

---

## Notes

This repository is a sanitized portfolio version. It demonstrates framework
architecture and engineering approach using a generic marketplace domain and
placeholder configuration. It contains no client code, credentials, captured
traffic, or proprietary business logic.
