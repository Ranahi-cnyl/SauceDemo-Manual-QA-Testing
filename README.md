# SauceDemo — Manual QA Testing

## Project Overview

This project demonstrates practical Manual QA testing of the SauceDemo (Swag Labs) web application.

The goal was to verify the main e-commerce functionality, execute test cases, document defects, and summarize the testing results.

## Application Under Test

- **Application:** SauceDemo (Swag Labs)
- **URL:** https://www.saucedemo.com/
- **Operating System:** Windows 11
- **Browser:** Google Chrome

## Testing Scope

The following functional areas were tested:

- User Authentication (Login)
- Product Inventory
- Shopping Cart
- Checkout Process
- Product Sorting

## Test Documentation

The project includes:

- **43 Checklist items** covering the main functional areas.
- **42 Test Cases** with execution results.
- **Bug Report** documenting a confirmed defect.
- **Test Summary Report** describing scope, results, limitations, and conclusions.

## Test Execution Results

| Status | Count |
|---|---:|
| PASS | 39 |
| FAIL | 2 |
| NOT ASSESSED | 1 |
| **Total** | **42** |

## Defect Summary

### BUG-001 — User can complete checkout with an empty cart

- **Severity:** High
- **Priority:** High
- **Related Test Cases:** TC-CHECKOUT-002, TC-CHECKOUT-006

**Description:**

The application allows a user to proceed through the checkout process with an empty shopping cart and reach the order completion page.

**Expected Result:**

A user should not be able to create or complete an order when the cart contains no products.

**Actual Result:**

The checkout process can be completed with an empty cart, displaying a total of $0.00.

## Testing Limitations

The following areas were outside the scope of this project:

- Database testing
- Real financial transactions
- Mobile device testing
- Verification of previously reported defect fixes

## Project Files

- `SAUCEDEMO — QA PROJECT.md` — project documentation in Markdown format.
- `SAUCEDEMO — QA PROJECT.pdf` — PDF version of the project documentation.

## Skills Demonstrated

- Manual Functional Testing
- Test Case Design and Execution
- Checklist Preparation
- Bug Reporting
- Severity and Priority Assessment
- Test Summary Reporting
- Exploratory Testing

## Project Status

Completed.
