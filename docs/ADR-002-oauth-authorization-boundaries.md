# ADR-002: OAuth Authorization Boundaries

- **Status:** Accepted
- **Date:** 2026-12-02
- **Scope:** Runtime authorization, developer OAuth tooling, and Google Cloud project boundaries
- **Related ADR:** [ADR-001: Container-bound Spreadsheet Runtime](ADR-001-bound-spreadsheet-runtime.md)

## Context

Generator-Werkbon-GAS uses container-bound Google Apps Script projects for Live Production and DEV.

Both environments currently use Apps Script-managed Default Google Cloud projects and expose the same four-scope runtime authorization contract.

A separate Standard Google Cloud project provides Desktop OAuth authorization for maintainer tooling.

The official GitHub Pages website provides public project documentation, Privacy Policy, Terms of Use, and security-reporting information. It does not initiate OAuth authorization or provide hosted receipt processing.

The OAuth architecture and scope audit completed on December 2, 2026, did not establish a current workflow requiring either GAS environment to migrate to a Standard Cloud project.

## Decision

Preserve the separation between application runtime authorization and maintainer tooling authorization.

Retain the existing Default Cloud projects for Live Production and DEV.

Retain the separate Standard Cloud project and its Desktop OAuth client for maintainer tooling, with External audience and Testing publishing status.

Do not migrate either GAS environment to a Standard Cloud project without a demonstrated technical requirement and a separately approved architecture decision.

Do not publish the Desktop OAuth application solely to obtain branded consent-screen presentation.

Treat runtime scope minimization, Desktop OAuth least-privilege authorization, remote Apps Script execution, and future Angular authorization as separate architectural initiatives.

## Runtime authorization contract

The current GAS runtime authorization baseline consists of:

```text
https://www.googleapis.com/auth/spreadsheets
https://www.googleapis.com/auth/drive
https://www.googleapis.com/auth/script.external_request
https://www.googleapis.com/auth/documents
```

The inspected stable and DEV source manifests explicitly declare these scopes.

The same four scopes were observed in the Apps Script Overview of both live environments.

This baseline records the existing authorization contract. It does not establish that the current scopes are the minimum theoretically possible permissions.

No scope reduction is authorized by this decision.

## Developer authorization boundary

Desktop OAuth authorization is independent of GAS runtime authorization.

Maintainer tooling may require permissions for source inspection, controlled source synchronization, and bounded evidence inspection.

Requested OAuth scopes, granted scopes, and effective access must be treated as distinct evidence categories.

Historical authorization requests do not establish current grants.

The capability of a development tool to perform an operation does not establish that the operation is required or authorized for this project.

OAuth credentials and token stores must remain outside the repository.

## Compatibility with ADR-001

This decision complements ADR-001 and does not supersede it.

The following existing contracts remain unchanged:

- Production execution is container-bound.
- Menu-initiated execution remains the canonical production path.
- Active Spreadsheet, sheet, range, and row selection retain their established semantics.
- Execution must fail closed when trusted active-row context is unavailable. Stale cursor state or previously selected rows must not be used as a fallback.
- Editor execution remains a separate test-only context.
- `SPREADSHEET_ID` remains an explicit identity guard and must match the parent bound Spreadsheet.
- Script ID and parent Spreadsheet identity must be verified before source synchronization.
- Script Properties remain deployment configuration.

OAuth authorization does not establish execution-context validity.

Successful source synchronization does not establish runtime compatibility.

Remote function execution must not become an alternative production entry point without a separately approved change to the existing execution architecture.

This decision does not authorize removal of `SPREADSHEET_ID` or any other established deployment configuration requirement.

## Rationale

The current runtime and maintainer workflows do not establish a requirement for a shared Standard Cloud project.

Changing a GAS Cloud project binding introduces authorization and operational risks, including user re-consent and additional API configuration.

Desktop tooling scope requests are independent of the GAS runtime scope contract.

The public website does not require either GAS project or the Desktop OAuth client to change its authorization model.

Preserving these boundaries minimizes unnecessary infrastructure changes and protects the established Production runtime.

## Consequences

- Existing Live Production and DEV authorization models remain unchanged.
- Public website publication does not imply OAuth application publication.
- Desktop authorization can be investigated independently for least-privilege improvements.
- Runtime scope changes require operation-level compatibility evidence and isolated DEV validation.
- A future Standard Cloud project migration requires a demonstrated use case, authorization-impact assessment, validation plan, and separate approval.
- Any future remote execution architecture must explicitly address its relationship to ADR-001.
- A future Angular application must define its own authorization architecture based on its client, backend, resource access, and token-handling requirements.

## Evidence

The OAuth architecture audit established the following baseline on December 2, 2026:

- Both live GAS environments use Default Cloud projects.
- Both live environments display the same four runtime OAuth scopes.
- The inspected stable and DEV source manifests explicitly declare these scopes.
- The separate Standard Cloud project contains a Desktop OAuth client and is configured for Testing.
- Neither live GAS environment is bound to that Standard Cloud project.
- Maintainer source-management and evidence-inspection use cases were identified.
- No successful repository-owned remote function execution workflow was established.
- No current requirement for a shared Standard Cloud project was established.

Current Desktop OAuth grants, narrowed-scope runtime compatibility, and live API executable deployment capabilities were not verified.

The inspected source manifests were not independently proven to be byte-identical to the deployed live manifests.

## Deferred decisions

- Desktop operation-to-scope requirements.
- Separate read-only and write-capable Desktop authorization profiles.
- Current Desktop OAuth grant verification.
- Spreadsheet scope minimization.
- Drive per-file authorization architecture.
- Google Docs least-privilege architecture.
- Remote Apps Script function execution.
- Public OAuth Branding and verification, if required.
- Angular v2.0 authorization architecture.

## Non-goals

This ADR does not authorize:

- Google Cloud project creation, deletion, or rebinding.
- OAuth scope changes.
- OAuth credential or token changes.
- OAuth application publication.
- Branding or verification submission.
- GAS source synchronization or deployment.
- Production runtime changes.
- Modification of the ADR-001 execution contract.
