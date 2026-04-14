Project Overview
This project demonstrates a privacy vulnerability in a Shopify-based referral system and its secure refactoring. The original implementation exposed personally identifiable information (PII) in the browser URL through query parameters. The improved version removes all sensitive data from the URL and replaces it with secure client-side session storage handling.
The goal is to show how frontend-only systems can unintentionally leak sensitive data and how simple browser-based storage techniques can mitigate this risk without backend infrastructure.
Problem Statement
The original referral system passed user data such as name email and treatment category directly through URL query parameters after form submission. This caused:
Exposure of PII in browser history
Risk of analytics and logging leaks
Potential privacy and compliance issues
Solution Overview
The system was refactored using a secure frontend-only approach:
Removed all PII from URL parameters
Stored user data temporarily using sessionStorage
Encoded data using Base64 for lightweight obfuscation
Retrieved and rendered data on the success page
Maintained personalized user experience without exposing sensitive data
Features
Referral form for collecting user data
Success page with personalized message
Secure data handling using sessionStorage
No PII exposed in browser URL
Validation confirming empty URL search parameters
Fully frontend-based Shopify implementation
Tech Stack
Shopify Liquid for theme structure
JavaScript for form handling and logic
HTML for UI structure
sessionStorage for temporary client-side storage
Base64 encoding for lightweight data obfuscation
Browser DevTools for testing and validation
Project Structure
sections/referral-form.liquid → Referral form UI and submission logic
sections/success-page.liquid → Success page rendering logic
templates/page.referral.json → Referral page layout
templates/page.success.json → Success page layout
theme.liquid → Global script handling (if used)
How It Works
Vulnerable Flow
User submits referral form
Data is appended to URL as query parameters
Success page reads data from URL
PII is exposed in browser address bar
Secure Flow
User submits referral form
Data is converted to JSON and encoded
Data is stored in sessionStorage
User is redirected to clean success page URL
Success page retrieves and decodes data
Personalized message is displayed without exposing PII
Security Improvements
Eliminated PII exposure in URL parameters
Reduced risk of data leakage in browser history
Prevented exposure through server logs or analytics tools
Improved privacy compliance using frontend-only solution
Used session-based storage instead of query strings
Validation
Validation was performed using browser developer tools.
Test results confirmed:
window.location.search contains no sensitive data
No PII is visible in the browser URL after submission
sessionStorage securely holds temporary user data
Success page renders personalized message correctly
How to Run
Add files to a Shopify theme
Assign referral template to a page
Assign success template to a page
Open referral page and submit form
Verify secure redirect and success message
Future Improvements
Add encryption instead of Base64 encoding
Implement session expiration handling
Improve UI/UX design of referral flow
Add backend API for production-grade security
Author Notes
This project was built as a security-focused frontend exercise to demonstrate real-world risks of exposing sensitive user data in URLs and how to mitigate them using simple browser storage techniques.
