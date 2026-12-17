# SwiftPay QA Review

This repository contains a Software Testing and Quality Assurance review of Swift Pay's **Scan-to-Pay (P2M QR)** feature.

The review is based on the feature specification and Figma prototype and includes:

- Positive test cases
- Negative / edge-case test cases
- Bug reports
- Process improvement suggestions
- Shift Left Testing recommendations from a Data Engineering perspective

## Feature Reviewed

**Swift Pay — Scan to Pay (QR)**  
Specification: `FS-P2M-v1.0`

The feature allows a registered user to scan a merchant QR code, confirm a payment, authorize it using a 4-digit PIN, and receive a transaction result.

## QA Focus

The review checks the implementation against acceptance criteria `AC-01` through `AC-09`, with particular attention to:

- QR scanning and validation
- Embedded and user-entered payment amounts
- PIN authorization
- Error handling
- Merchant identity consistency
- Payment confirmation and success states

## Key Findings

Examples of issues identified include:

- No error message is shown when a payment fails. After a wrong PIN, the user returns to the confirmation screen with no explanation (BUG-001, rated critical).
- In the flow where the user types the amount, the amount is also cleared without warning.

## Report

The full 5-page review is in [Joseph_Swiftpay_QA_Lab.pdf](Joseph_Swiftpay_QA_Lab.pdf). Testing was done on a Figma prototype, not a working app.

## Process Improvement

A Data Engineering approach is used to recommend early transaction-data contracts and validation rules so that payment and merchant data remain consistent across the full transaction flow.

This supports **Shift Left Testing** by identifying data and interface inconsistencies during requirements and design rather than after implementation.
