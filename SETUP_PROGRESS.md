# Setup progress

This note now points to the assessment-aligned documentation in [README.md](README.md), which is the source of truth for what ran, what the artifacts establish, and what remains.

## Completed in this repository

- Payment/refund OpenAPI spec and Postman onboarding workflow are checked in.
- The onboarding action completed against a real Postman workspace; see the successful run linked in the README.
- Generated collections, environment, and resource references are exported under postman/ and .postman/.
- Claims processing is included as the second provided spec, with analysis in docs/adaptation-analysis-claims-processing.md. It was not run as a second onboarding.
- CI no longer targets the generated mock. It runs Smoke and Contract collections only when a real service URL is provided as CI_BASE_URL.

## Current validation boundary

The latest CI run completed the CLI login and resource ID lookup, then skipped live Smoke and Contract runs because CI_BASE_URL is not configured. This is an honest setup result, not a live API test pass. The previous mock-server run returned a saved 503 example and is documented as mock-only evidence in the README.

## Remaining assessment work

Prepare the required PDF/PPTX presentation and 30-minute walkthrough plus 15-minute discussion. Include value assumptions, live Postman asset demo, second-spec adaptation, scaling to about 50 services in 60 days, failure handling, and platform-team handoff. See the official assessment README linked from the repository README.
