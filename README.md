# Artifact Promotion and Rollback on Azure

[![Release and rollback flow for archived API and web packages](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[Editable draw.io diagram](docs/diagrams/architecture.drawio)

## Business problem

A team tests a release and approves it for production. If the pipeline rebuilds the API and website afterward, the packages going live can differ from the ones the team tested. Keeping the tested pair gives operators a way to release those exact files and recover a previous pair if a change goes wrong.

## Test locally

With Git and Python 3.10 or later, clone the project and run the tests. They use temporary files, fictional API and web ZIPs, and the Python standard library.

```bash
git clone https://github.com/truthofsource/azure-artifact-promotion-and-release.git
cd azure-artifact-promotion-and-release
python -B -m unittest discover -s tests -v
```

Expect **eight passing tests**. Two show why the process matters:

- **Promote and roll back.** The model selects the second package pair, returns to the first pair, and verifies that the original selection and settings are preserved.
- **Change a package after preparation.** The test replaces the archived API ZIP after preparing the candidate. Execution detects the checksum mismatch and rejects the release.

The other tests cover a changed runtime setting, a database schema conflict, an expired candidate, a busy publication lock, an already-selected target, and a wrong or reused approval. [Read the tests](tests/test_promotion.py)

## How promotion works

1. **Retain the tested files.** Archive the API and web ZIPs together and record their source revision and SHA-256 checksums.
2. **Prepare the candidate.** Select the archived pair, record the current target state, and check schema compatibility. The candidate has its own checksum so approval applies to that specific decision.
3. **Verify before switching.** Recheck the approval, files and target state under a publication lock. For rollback, prepare a fresh candidate from the retained earlier pair and check it against the environment as it stands now.

## Verify promotion and rollback in Azure

Implement and test the target-specific publisher adapter first. Then connect the [release](examples/workflows/release.yml) and [rollback](examples/workflows/rollback.yml) templates to a test environment using the [publisher adapter contract](examples/workflows/README.md). Record the tested API and web ZIP hashes, promote the archived pair, and compare the deployment evidence for both components with those hashes. Check the API and website after promotion. For the rollback rehearsal, select the earlier retained pair and verify its identity, application health and preserved settings again.

Retaining older packages costs storage, and a database change can make an earlier release incompatible. Keep compatibility evidence alongside each retained pair and rehearse recovery before relying on it. [Operations guide](docs/OPERATIONS.md) · [Build the model from scratch](docs/BUILD-YOUR-OWN.md) · [Extended rollback reference](reference/package-rollback/README.md)

## Jira change tracking through production promotion

A staff member reported that the portal chatbot used different colors from the rest of the site and kept white panels in dark mode. The team used one Jira issue to connect the visible defect to the reviewed change, the tested web package and the production result.

| Stage | Evidence recorded |
| --- | --- |
| Define the fix | The issue described the mismatch. The team compared the same panel before and after the change on desktop, on mobile and in dark mode. |
| Review the change | The branch carried the issue key. The linked pull request replaced chatbot-specific colors with shared theme styles and added a browser test that switched themes while the panel was open. |
| Promote the tested build | After CI passed, the team verified the entry page and 29 JavaScript and CSS files in nonproduction. The release promoted that same web package, and its files matched across all three production hostnames. |
| Close the ticket | A signed-in administrator opened the chatbot from the corner button and reopened it from header Help. The team recorded the release link and verification result in Jira before moving the issue to **Done**. |

The file comparison established which build reached production. The signed-in check established that staff could reach the changed feature. This example exercised web promotion; the eight local tests above separately demonstrate the package-pair and rollback logic.
