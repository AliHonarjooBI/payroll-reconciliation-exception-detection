# Automated Biweekly Payroll Reconciliation and Exception Detection

**Cross-system reconciliation of workforce timekeeping data and Oracle PeopleSoft payroll records to identify potential payroll discrepancies before payroll is finalized.**

> **Repository format:** This repository is a documentation-based technical case study. It does not publish production source code, original payroll data, employee information, internal identifiers, proprietary payroll rules, or confidential system configurations. All employee examples, identifiers, hours, rates, leave records, amounts, and report examples are synthetic.

## Project Summary

| Item | Description |
|---|---|
| Systems compared | Workforce timekeeping system and Oracle PeopleSoft payroll |
| Reporting cycle | Biweekly payroll |
| Source format | Text/CSV exports requiring cleaning and normalization |
| Core function | Independent cross-system payroll reconciliation |
| Logic | Rule-based treatment of worked hours, leave, overtime, and other payroll categories |
| Output | Clean Excel reconciliation report |
| Exception handling | Records that do not reconcile are highlighted for review |
| Operational purpose | Detect and correct potential payroll or timesheet issues before payroll is finalized |

## 1. Institutional Need

Biweekly payroll processing depends on accurate timekeeping, leave reporting, employee classification, and payroll-system calculations.

For hourly employees, compensation can vary directly with worked hours and other eligible pay components. Salaried employees generally have a more stable biweekly amount, but leave without pay, special pay, payroll adjustments, or other exceptions can affect the expected result.

The underlying calculations may also involve multiple categories such as:

- Regular worked hours
- Administrative leave
- Banked holidays
- Event pay
- Extended sick leave
- Intermittent leave of absence
- Leave without pay
- Military leave
- Injury-related pay
- Overtime
- Scheduled or unscheduled paid leave
- Parental/FMLA leave
- Protected leave
- Other institution-specific payroll and leave categories

The source systems perform their own payroll and timekeeping functions, but discrepancies can still arise from inaccurate timesheets, missing or incorrect entries, payroll-processing errors, or unusual combinations of payroll conditions.

This project provides an **independent validation layer** between the timekeeping and payroll systems.

## 2. Cross-System Reconciliation Architecture

The workflow uses two principal sources:

1. **Workforce timekeeping export** — employee pay-period activity, worked hours, overtime, leave categories, and other timekeeping information.
2. **Oracle PeopleSoft payroll export** — payroll hours, earnings, payroll classifications, adjustments, and calculated payroll results.

Both exports require parsing, cleaning, field standardization, and employee/pay-period alignment before meaningful comparison can occur.

![Cross-system payroll reconciliation architecture](images/01-cross-system-payroll-reconciliation.png)

At a high level, the process:

1. Imports the two source datasets.
2. Cleans and normalizes the source fields.
3. Matches corresponding employee and pay-period records.
4. Applies the applicable reconciliation logic.
5. Reconstructs an independently calculated expected result.
6. Compares the expected result with the PeopleSoft payroll result.
7. Flags exceptions for investigation.
8. Produces a clean Excel reconciliation report.

## 3. Rule-Based Payroll Evaluation

Payroll reconciliation is not a simple comparison of total hours.

Different categories can affect the expected result differently. The reconciliation therefore evaluates a combination of worked hours, compensated leave, unpaid leave, overtime, special pay, and other adjustments.

Conceptually:

```text
Regular Worked Hours
+ Eligible Paid Leave
+ Applicable Holiday / Administrative Leave
+ Overtime and Special Pay
+ Other Eligible Components
- Unpaid Leave
± Applicable Adjustments
--------------------------------------------
Expected Payroll Result
```

The exact treatment depends on employee classification and the payroll or leave categories present in the record.

![Payroll rule evaluation model](images/02-payroll-rule-evaluation-model.png)

This rule-based approach allows the report to test whether the payroll outcome is consistent with the underlying timekeeping activity rather than relying solely on a single total.

## 4. Employee-Level Reconciliation

After data normalization, corresponding records are matched using the employee and pay-period dimensions.

For each matched record, the workflow compares:

- Timekeeping components
- Applicable payroll and leave categories
- Independently reconstructed expected result
- PeopleSoft payroll result
- Calculated difference
- Reconciliation status

![Employee-level reconciliation flow](images/03-employee-level-reconciliation-flow.png)

A matching result passes the control. A mismatch is treated as an **exception requiring review**.

A flagged record does not automatically mean a confirmed payroll error. It indicates that the independently reconstructed result and the corresponding payroll record do not initially reconcile and should be investigated.

## 5. Exception Detection and Correction

Potential discrepancies can result from issues such as:

- Incorrect timesheet entry
- Missing hours
- Incorrect overtime
- Incorrect leave code
- Leave recorded for the wrong amount or period
- Missing payroll adjustment
- Incorrect employee or pay-period information
- Data-entry error
- Unusual combinations of leave and pay categories
- Other payroll-rule or setup conditions requiring review

The workflow highlights affected records in the Excel output so HR or payroll staff can investigate the underlying timesheet and payroll information before the payroll cycle is finalized.

The program also flags employees who record **0 worked hours for three consecutive biweekly pay periods**. Repeated zero-hour records may indicate that an employee has separated, retired, been laid off, or otherwise should no longer remain in the active payroll population, so the record is routed for HR/payroll review.

![Exception review and resolution workflow](images/04-exception-review-resolution-workflow.png)

This makes the reconciliation a **preventive control** rather than only a historical error-detection report.

## 6. Excel Reconciliation Output

The final report is designed to make both the calculation and the exception visible.

Depending on the employee record, the output can include fields such as:

- Synthetic employee identifier
- Pay period
- Employee classification
- Regular worked hours
- Overtime
- Relevant leave categories
- Other payroll components
- Independently calculated expected result
- PeopleSoft payroll result
- Difference
- Reconciliation status

Exceptions are automatically highlighted so reviewers can focus on records requiring investigation rather than manually reviewing the full employee population.

In the original operational use, approximately **2–3% of processed records were typically identified for additional review**. These exceptions may include genuine entry or calculation issues as well as unusual cases that require validation; therefore, an exception is not treated as a confirmed error until reviewed.

## 7. Validation and Control Value

The project creates an additional control layer by independently processing information from both systems.

Key control benefits include:

- Cross-system validation
- Consistent application of reconciliation logic
- Early identification of potential overpayments or underpayments
- Faster detection of inaccurate timesheets or payroll inputs
- Reduced manual record-by-record comparison
- Focused exception review
- Opportunity to correct issues before payroll finalization
- Repeatable biweekly control process
- Clear documentation of records requiring investigation

The workflow does not replace the payroll or timekeeping systems. It independently cross-examines their outputs and identifies cases that merit human review.

## 8. Transferability to Other Public Institutions

The methodology is applicable to public universities and other public institutions that operate separate or partially separate timekeeping and payroll processes.

Transferable elements include:

- Multi-source data ingestion
- Text/CSV parsing
- Data cleaning and normalization
- Employee/pay-period matching
- Rule-based conditional calculations
- Leave-category processing
- Cross-system reconciliation
- Exception detection
- Automated highlighting
- Excel exception reporting

Implementation at another institution would require adaptation to its:

- Payroll policies
- Employee classifications
- Leave codes
- Overtime rules
- Timekeeping-system configuration
- Payroll-system configuration
- Pay-period structure
- Exception tolerances
- Internal HR and payroll procedures

The transferable value lies in the **reconciliation architecture, validation logic, exception-detection methodology, and reporting framework**, not in assuming that one institution's payroll configuration can be copied without modification.

## 9. Technologies and Methods

- Oracle PeopleSoft payroll data
- Workforce timekeeping data
- Text/CSV parsing
- Data cleaning and normalization
- Employee/pay-period matching
- Conditional payroll-rule evaluation
- Cross-system reconciliation
- Exception detection
- Excel report generation
- Automated highlighting
- Preventive payroll controls

## Confidentiality Notice

This repository does not contain real employee names, employee IDs, payroll amounts, salary or hourly rates, worked hours, leave histories, source-system credentials, proprietary payroll rules, employer-owned source code, or confidential system configurations.

All examples, identifiers, hours, rates, leave records, payroll values, and report illustrations used in this repository are synthetic or generalized for professional and educational demonstration purposes.
