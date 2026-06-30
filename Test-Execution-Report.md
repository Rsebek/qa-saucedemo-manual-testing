# Test Execution Report

## Project

SauceDemo - Manual Testing Project

## Test Objective

The objective of this test execution was to verify the core functionality of the SauceDemo web application based on the approved Test Plan and Test Cases.

The testing focused on the main user workflow, including authentication, product browsing, product details, cart management, checkout process, and logout.

## Test Environment

| Item | Value |
|------|-------|
| Application | SauceDemo |
| Environment | Production (Demo) |
| Browser | Google Chrome 138 |
| Operating System | Windows 11 |
| Testing Type | Manual Functional Testing |

## Test Scope

Executed Test Scenarios:

- TS-001 User Authentication
- TS-002 Product Browsing
- TS-003 Product Details
- TS-004 Cart Management
- TS-005 Checkout Process
- TS-006 User Logout

## Test Execution Summary

| Metric | Result |
|---------|-------:|
| Total Test Cases | 79 |
| Executed | 79 |
| Passed | 77 |
| Failed | 2 |
| Blocked | 0 |
| Not Run | 0 |
| Pass Rate | 97.47% |

## Defects Found

| ID | Summary | Severity | Priority | Status |
|----|---------|----------|----------|--------|
| BUG-001 | Incorrect product image displayed on Inventory page (visual_user) | Medium | Medium | Reported |
| BUG-002 | Sorting options do not change product order (problem_user) | Medium | Medium | Reported |

## Testing Notes

Additional testing was performed using multiple predefined user accounts provided by SauceDemo.

Besides the standard user, the following accounts were used during execution:

- visual_user
- problem_user

These role-based test accounts helped identify UI inconsistencies and functional defects that were not reproducible with the standard user account.

## Risks

No critical defects blocking the main purchasing workflow were identified.

The reported defects affect user experience and specific functionality but do not prevent users from completing an order using the standard user account.

## Recommendation

The application is considered stable for demonstration purposes.

However, the reported defects should be reviewed and fixed before a production release.

## Conclusion

The planned scope of testing was completed successfully.

A total of 79 test cases were executed, resulting in a pass rate of 97.47%.

Two functional defects were identified, documented in Jira, and included in the project documentation.