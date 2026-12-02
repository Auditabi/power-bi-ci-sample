# Power BI model audit in CI: a sample PBIP project

A Power BI project (PBIP) whose semantic model is checked on every pull request by [Auditabi](https://auditabi.com), with the `auditabi` command (npm package [`@auditabi/cli`](https://www.npmjs.com/package/@auditabi/cli)).

The model, *Northwind Retail*, is synthetic: it was generated for Auditabi's sample gallery and carries a few defects on purpose (date table not marked, a bidirectional filter, a budget joined on a text column, a source on a personal OneDrive path). It is not anyone's real model. The same model audited in the browser: [auditabi.com/samples/retail](https://auditabi.com/samples/retail).

## What the workflow does

[`.github/workflows/auditabi.yml`](.github/workflows/auditabi.yml):

- on the `main` branch, audits the model and saves the result as the baseline `main`;
- on a pull request that touches a `*.SemanticModel` folder, audits the model again and **fails only on a finding `main` does not have**, or one that got more severe or now covers more objects;
- writes the score, the gate and the new findings to the job summary.

Without an `AUDITABI_TOKEN` secret (in a fork, or in your copy before you add one), the job says so and passes.

## Use it in your repository

1. Copy `.github/workflows/auditabi.yml` and change the folder name to your `*.SemanticModel` folder.
2. Create a token in Auditabi (Team plan, *API tokens* on the Team screen), with the `audit:static` scope for the gate.
3. Add it to the repository's secrets as `AUDITABI_TOKEN`. Never in a file.
4. Keep `pull_request`, not `pull_request_target`: secrets must not reach a workflow that runs code from a fork.

All options of the command: [auditabi.com/docs/ci](https://auditabi.com/docs/ci).

Auditabi uploads the model's metadata (tables, columns, measures, DAX and Power Query code, relationships, report pages), never the data rows: [auditabi.com/privacy](https://auditabi.com/privacy).
