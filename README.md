# OpenCart E-Commerce — Manual QA Testing Project

End-to-end functional and UI test execution artifacts for the OpenCart e-commerce web application (frontend), prepared following Software Testing Life Cycle (STLC) standards.

## Scope & Modules Tested (31 Frontend Modules)
- **Authentication & Account:** Register, Login, Logout, Forgot Password, My Account, Account Information, Change Password, Address Book
- **Product Discovery:** Home Page, Search, Product Compare, Product Display Page, Category & Menu Navigation, Special Offers, Brands, Currencies
- **Cart, Checkout & Orders:** Add to Cart, Wish List, Shopping Cart, Checkout Flow, Order History, Order Information, Product Returns, Gift Certificates, Contact Us

## Test Execution Summary
- **Total Test Cases Executed:** 514
- **Passed:** 458
- **Failed:** 25 (20 unique defects logged: `OPENCART-BUG-1` through `OPENCART-BUG-23`)
- **Blocked:** 31 (blocked due to disabled email server and Cash-on-Delivery-only checkout in the demo environment)

## Artifacts Included
- `OpenCart_Test_Execution_Results.xlsx`: Complete test scenarios, step-by-step test cases, test data, expected vs. actual results, execution status, and defect references across all 31 frontend modules.
