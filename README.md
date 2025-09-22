
📝Test Summary Report

Module Name: Daraz
Testing Type: Manual Testing
Prepared By: Rezwanul Rimel
Date of Creation: 21-09-2025
Date of Review: 23-09-2025

1. Objective

The goal of this testing cycle was to validate the functional, usability, security, and compatibility aspects of the Daraz Bangladesh e-commerce platform. Focus was given to ensuring that end-to-end customer journeys — from account creation to order management — work as intended without critical defects.

2. Scope of Testing

Testing covered the following areas:

User Account: Registration, Login, Logout, Password Recovery

Product Discovery: Search, Filters, Brand Selection

Shopping Flow: Cart, Wishlist, Checkout, Payment (Card, COD)

Orders: History, Tracking, Cancel, Return, Refund

Profile & Notifications: Profile updates, Order confirmation emails

UI/UX: Responsiveness, Layout, Broken links, Font consistency

Security: SQL Injection, XSS, Session timeout

Compatibility: Multiple browsers (Chrome, Firefox, Safari, Edge) and devices (Windows, Android, iOS)

Miscellaneous: Terms & Conditions, Language switch

3. Test Execution Summary

Total Test Cases: 42

Executed: 42

Passed: 40

Failed: 2

4. Defects Identified
Defect ID	Area	Test Case ID	Description	Severity	Status
D-001	Security	38.00	Session timeout did not trigger after 30 minutes of inactivity	Medium	Open
D-002	Product Search	12.00	Empty search redirected to homepage instead of showing error message	Low	Open
5. Test Environment

Browsers: Chrome, Firefox, Safari, Edge

Devices: Windows 10/11, Android, iOS

Test Data: Dummy user accounts, test mobile numbers, simulated card details (valid, expired, low balance), sample order IDs

6. Key Observations

Core workflows — Registration, Login, Product Search (with valid input), Cart, Checkout, Payments, and Order Management — functioned as expected.

Email notifications for orders were triggered successfully.

Security checks for SQL Injection and XSS passed with no exposure.

UI/UX was consistent and responsive across devices and browsers.

Identified issues:

Session timeout not enforcing auto-logout.

Empty search input not handled gracefully.

7. Conclusion

The Daraz e-commerce platform is functionally stable with 95% of test cases passing. No high-severity or blocker defects were identified. The two open issues (session timeout and empty search handling) should be addressed in the next development cycle to improve both security and user experience.

Overall, the system is ready for release with minor improvements required.
