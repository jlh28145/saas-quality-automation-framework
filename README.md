# SaaS Quality Automation Framework

A Python test-automation portfolio project demonstrating how to organize **UI, API, and system-level validation** around a small, intentionally bundled Flask application.

The application under test includes login, dashboard, forms, exports, and audit logging. The main deliverable is the test architecture rather than a production SaaS service.

## What this demonstrates

- **Browser testing:** Playwright page objects and Pytest workflows covering login, navigation, and form submission
- **API testing:** Requests clients, JSON Schema validation, and endpoint assertions
- **System testing:** validation of exported files, audit events, and background-job outcomes
- **Repeatability:** seeded test data, shared fixtures, explicit markers, and opt-in variation/performance lanes
- **Failure evidence:** HTML reports, logs, and UI screenshots when configured
- **CI:** lint gating followed by a Chromium/Firefox browser matrix and uploaded reports

[Browse test suites](tests/) · [Inspect framework code](src/) · [See CI results](https://github.com/jlh28145/saas-quality-automation-framework/actions)

## Try it locally

**Prerequisites:** Python 3.11+, Git, Make, and the system libraries needed by Playwright.

```bash
git clone https://github.com/jlh28145/saas-quality-automation-framework.git
cd saas-quality-automation-framework

# Recommended: use a virtual environment
python3 -m venv .venv
source .venv/bin/activate

make install
ENV=ci make test
```

The Pytest session fixture starts and stops the bundled Flask application. You do not need a separate SaaS account.

Run one test layer or a smoke suite:

```bash
make test-ui
make test-api
make test-system
make test-smoke
```

Choose a browser explicitly:

```bash
ENV=ci BROWSER=firefox pytest tests/ui -m ui
```

Run opt-in lanes only when needed:

```bash
make test-data-variation
make test-performance
```

For developer workflows, `ENV=dev` uses the development configuration; `ENV=ci` uses headless settings. Shared and per-environment configuration lives in [config/](config/).

## How it is organized

```text
app/              Flask application used as the test target
src/pages/        Playwright page objects
src/api/          API clients, JSON Schemas and assertions
src/services/     Test-support services
src/utils/        Configuration, paths, logging and data helpers
tests/ui/         Browser workflows
tests/api/        Endpoint and contract assertions
tests/system/     File, audit and integration outcomes
tests/conftest.py Browser and service lifecycle fixtures
data/             Synthetic test inputs and expected outputs
config/           Development and CI settings
```

The tests separate **test intent** from browser interactions and HTTP transport. Fixtures manage state and lifecycle; page objects and API clients provide reusable interfaces. A deterministic baseline is the default, with optional variation and performance checks kept out of the normal lane.

## CI and verification

[GitHub Actions](.github/workflows/ci.yml) runs lint checks before executing the Pytest suite separately under Chromium and Firefox. Reports and failure screenshots are uploaded as workflow artifacts. See [live CI history](https://github.com/jlh28145/saas-quality-automation-framework/actions) for actual results rather than relying on a static pass count.

```bash
make lint
make test
make docker-build
make docker-test
```

Test reports are generated under `reports/`. Screenshot capture depends on the active test configuration.

## Design decisions and scope

- **Separate layers:** API validation and system assertions catch issues without requiring every check to run through the browser.
- **Fixtures plus page objects:** Fixtures own setup/cleanup; page objects own browser interactions. They complement each other.
- **Bundled application:** A self-contained sample target makes the framework inspectable and reproducible without relying on a third-party SaaS environment.
- **Cross-browser verification:** CI exercises Chromium and Firefox. WebKit is not part of the current matrix.
- **Not a production certification:** This repository demonstrates an automation architecture. It does not establish production performance, security, or exhaustive browser compatibility.

**Stack:** Python, Pytest, Playwright, Requests, JSON Schema, Flask, Ruff, Black, Docker, GitHub Actions.
