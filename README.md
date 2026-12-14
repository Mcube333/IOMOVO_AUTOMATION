# IOMOVO Automation Framework

[![Java](https://img.shields.io/badge/Java-JDK_8%2B-orange?logo=openjdk)](https://adoptium.net/)
[![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?logo=selenium)](https://www.selenium.dev/)
[![TestNG](https://img.shields.io/badge/TestNG-Suite_Runner-red)](https://testng.org/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven)](https://maven.apache.org/)

A **Selenium WebDriver + Java + TestNG** test automation framework for the IOMOVO application, built on the **Page Object Model (POM)** with **Extent Reports**, failure screenshots, and file-upload test fixtures.

---

## Project Structure

```text
IOMOVO_AUTOMATION/
├── src/main/java/com/iomovo/
│   ├── basepackage/       BaseClass and shared driver setup
│   ├── pagespackage/      Page Object classes (Convert, Copy, Dashboard, Encode, Insights, IoPortal, Move, ScheduleCopy)
│   └── utilspackage/      Reusable helper utilities
├── src/test/java/com/iomovo/
│   ├── basetest/          Base test lifecycle classes
│   └── *tests/            Module test suites (convert, copy, dashboard, encode, ioportal, move)
├── FilesToUpload/         Sample audio, document, image, and video upload fixtures
├── PropertyFiles/         TestData.Properties and extent-config.xml
├── ExtentReports/         Generated HTML test reports
├── ScreenShots/           Captured failure screenshots
├── pom.xml                Maven dependencies and plugins
├── testng.xml             Default TestNG suite
└── RegressionSuite.xml    Full regression TestNG suite
```

---

## Prerequisites

- **Java:** JDK 8 or higher
- **Maven:** 3.6+
- **Browsers:** Chrome / Firefox / Edge

---

## Setup & Running Tests

```bash
git clone https://github.com/Mcube333/IOMOVO_AUTOMATION.git
cd IOMOVO_AUTOMATION
mvn clean install -DskipTests
```

Run suites with Maven:

```bash
# Default TestNG suite
mvn test

# Specific suite file
mvn test -DsuiteXmlFile=testng.xml
mvn test -DsuiteXmlFile=RegressionSuite.xml
```

---

## Reporting & Evidence

- **Extent Reports:** Generated in `ExtentReports/` after test execution.
- **Failure Screenshots:** Saved in `ScreenShots/` on test failure.

---

## Author

Mohammed Mudassir Maniyar, SDET · [LinkedIn](https://linkedin.com/in/mohammed-mudassir03)
