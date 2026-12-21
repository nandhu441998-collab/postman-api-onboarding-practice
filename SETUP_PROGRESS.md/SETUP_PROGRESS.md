# Setup progress

## What we have done

- Created the public GitHub repository [`postman-api-onboarding-practice`](https://github.com/nandhu441998-collab/postman-api-onboarding-practice).
- Added the payment OpenAPI spec at the repository root: [`payment-refund-api-openapi.yaml`](https://github.com/nandhu441998-collab/postman-api-onboarding-practice/blob/main/payment-refund-api-openapi.yaml).
- Added the workflow [`postman-onboarding.yml`](.github/workflows/postman-onboarding.yml) under `.github/workflows/`. GitHub looks in this folder for workflow files.
- Configured the workflow to run manually from the GitHub Actions tab (`workflow_dispatch`).
- Configured it to check out this repo, request a Postman service access token, then call `postman-cs/postman-api-onboarding-action@v3`.
- Set the action's spec URL to the raw URL for the payment spec in this repository.

## What the workflow is meant to do

The OpenAPI spec describes the payment API. The GitHub workflow passes that spec to Postman's onboarding action. When the workflow runs successfully, the action is expected to set up Postman assets and sync generated artifacts to this repository. The spec file does not itself run or connect to the real payment service.

## Current status

The repo-to-workflow wiring is in place: the workflow references both the spec and the Postman action. The workflow has **not** been run, so we have not yet confirmed a successful connection to Postman or checked any generated assets.

At the time of setup, this repository had no GitHub Actions repository secrets. Before running, add a repository secret named `POSTMAN_API_KEY` containing the Postman service account API key. Never put the key in this file or commit it to the repository.

## Next steps

1. Add `POSTMAN_API_KEY` under the repository's **Settings → Secrets and variables → Actions**.
2. Open **Actions → Postman API onboarding → Run workflow**.
3. Review the run logs and verify the resulting workspace and generated assets in Postman. A successful workflow status alone does not prove that all generated tests passed.
4. Record the actual run result and any fixes here after validation.
