# Verification: Quotes Feature

This document records the verification steps for the Quotes feature, including creation, filtering, details view, and editing.

## Summary

| Test Case | Description | Result |
| :--- | :--- | :--- |
| **TS01** | Create & Validate Quote | ✅ Passed |
| **TS02** | Filter Quotes (Status: Draft) | ✅ Passed |
| **TS03** | View Quote Details | ✅ Passed |
| **TS06** | Edit Quote | ✅ Passed |

## Detailed Results

### 1. TS01: Create & Validate Quote
**Objective:** Create a new quote with validation.
**Result:** Successfully created a draft quote after initial validation errors.
- **Customer:** Test Edit
- **Product:** Meja (Qty: 5)
- **Status:** Draft

![Quote Created Successfully](after_final_save_draft_1765428061330.png)

### 2. TS02: Filter Quotes
**Objective:** Verify filtering by Status "Draft".
**Result:** The list correctly filtered to show the newly created draft quote.

![Filtered by Draft](filter_results_1765428148416.png)

### 3. TS03: View Quote Details
**Objective:** Verify details page actions.
**Result:** Details page loaded with "Edit", "Submit", and other actions visible.

![Quote Details Actions](quote_details_actions_correct_1765428314552.png)

### 4. TS06: Edit Quote
**Objective:** Edit an existing draft quote (Change Quantity).
**Result:**
- Changed Quantity of "Meja" from 15 to 6.
- Saved successfully.
- Verified update on details page.

![Quote Edited and Saved](after_edit_save_1765428547746.png)

## Recordings

1. **TS01 Part 1 (Validation)**
   ![TS01 Part 1 (Validation)](ts01_create_quote_1765427478430.webp)

2. **TS01 Part 2 (Form Fill)**
   ![TS01 Part 2 (Form Fill)](ts01_create_quote_part2_1765427704071.webp)

3. **TS01 Part 3 (Add Product & Save)**
   ![TS01 Part 3 (Add Product & Save)](ts01_create_quote_part3_1765427868544.webp)

4. **TS02, TS03, TS06 (Filter, Details, Edit)**
   ![TS02, TS03, TS06 (Filter, Details, Edit)](ts02_03_06_verify_workflow_1765428097093.webp)

5. **TS06 (Final Save)**
   ![TS06 (Final Save)](ts06_edit_save_quote_1765428421206.webp)
