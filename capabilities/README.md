---
type: capability
capability: marginal-analysis
engagement: perfect-competition
date: 2026-12-02
status: built
---

# Marginal analysis

This capability contains the specification and Excel model for the Perfect Competition farm allocation case.

## Files

- `spec.md` — named inputs, model structure, calculation logic, conventions, validation criteria, outputs, and audit section.
- `model.xlsx` — formula-based workbook with Inputs, Model, Marginal Cost, and Checks sheets.

## Exercised in

Perfect Competition — Stage 2: Spec, Build, Audit; Stage 3: Analysis + Prompt Log.

## Important status note

The workbook's underlying formulas and published optimum have been independently cross-checked against the case equations. The required desktop Excel audit is not yet complete: run Solver from 0/0/0 and 20/0/0 using GRG Nonlinear with integer decision variables, inspect named ranges/formulas, compare at least one intermediate marginal-cost value with the Farm Profit Lab, and append actual findings to the Audit findings section of `spec.md`. Do not describe those checks as completed until you perform them.
