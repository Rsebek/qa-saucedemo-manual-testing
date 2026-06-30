# SauceDemo Manual Testing Project

## Project Overview

This repository contains a complete manual testing project created for the SauceDemo web application.

The goal of the project was to simulate a real QA testing process from planning and test design to execution, defect reporting, and final test summary.

---

## Project Objectives

- Create a professional Test Plan
- Design Test Scenarios
- Prepare comprehensive Test Cases
- Execute manual functional tests
- Report defects using Jira
- Document defects for portfolio purposes
- Use Chrome DevTools to support defect investigation
- Observe API communication during testing
- Manage the project using Git and GitHub

---

## Application Under Test

- **Application:** SauceDemo
- **Type:** Demo E-commerce Web Application
- **Testing Type:** Manual Functional Testing
- **Browser:** Google Chrome 138
- **Operating System:** Windows 11

---

## Test Scope

The following business scenarios were tested:

- User Authentication
- Product Browsing
- Product Details
- Cart Management
- Checkout Process
- User Logout

---

## Test Deliverables

- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Report
- Bug Reports
- DevTools Documentation
- API Observation Notes

---

## Test Execution Summary

| Metric | Result |
|---------|-------:|
| Total Test Cases | 79 |
| Executed | 79 |
| Passed | 77 |
| Failed | 2 |
| Pass Rate | 97.47% |

---

## Reported Defects

| ID | Summary |
|----|---------|
| BUG-001 | Incorrect product image displayed on Inventory page (`visual_user`) |
| BUG-002 | Sorting options do not change product order (`problem_user`) |

Detailed bug reports are available in the **Bug-Reports** directory.

---

## Tools Used

- Jira
- Git
- GitHub
- Visual Studio Code
- Google Chrome DevTools
- Microsoft Excel

---

## Repository Structure

```text
Project_01_SauceDemo
    README.md
    Test-Plan.md
    Test-Scenarios.md
    Test-Cases.xlsx
    Test-Execution-Report.md
    Bug-Reports
        BUG-001.md
        BUG-002.md
        Evidence/
    DevTools
        README.md
    API
        README.md
    .gitignore
```

---

## Skills Demonstrated

This project demonstrates practical experience with:

- Manual functional testing
- Test planning
- Test design techniques
- Test execution
- Bug reporting
- Defect lifecycle
- Jira
- Chrome DevTools
- API observation
- Git version control
- Technical documentation

---

## Lessons Learned

During this project, different predefined user accounts (such as `visual_user` and `problem_user`) were used to extend test coverage.

This approach helped identify defects that were not reproducible using only the standard user account and demonstrated the importance of role-based testing during exploratory and functional testing.