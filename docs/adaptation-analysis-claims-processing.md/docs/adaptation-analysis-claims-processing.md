# Adaptation analysis: claims processing

## Purpose and scope

This is the assessment's second-spec analysis. The working onboarding implementation remains the payment/refund service. This document evaluates how the same onboarding pattern would apply to the provided claims service. It does not claim that the claims API was deployed, reachable, or tested.

## What stays the same

The Postman onboarding steps are service independent:

1. Fetch the version-controlled OpenAPI file from a raw HTTPS URL.
2. Use the onboarding orchestrator to call the bootstrap action and then the repository sync action.
3. Create or update the Postman workspace and Spec Hub definition, generate baseline, smoke, and contract collections, and associate an environment.
4. Export generated collections and resource IDs to the service repository.
5. Review generated requests and tests with the service owner, then add business-specific assertions before treating them as meaningful coverage.

The reusable pieces are the workflow structure, Postman credentials, resource export convention, review checklist, and handoff process. Each service still needs its own inputs, secrets, network route, environment values, and business review.

## What changes for claims

| Area | Payment pilot | Claims analysis |
| --- | --- | --- |
| Runtime / ingress | Lambda behind API Gateway | Mixed Lambda and ECS behind the customer's routing layer; confirm whether ALB/API Gateway or another route fronts each operation |
| CI/CD | GitHub Actions pilot | GitLab CI is stated for claims deployments; use the platform team's supported GitLab runner/template for live service tests |
| Base URL | Payment spec uses example.com placeholders | Choose the correct dev, staging, or production claims URL from the spec, then replace it with the customer's real endpoint |
| Authentication | Validate payment service auth with its owners | Spec declares both an API key (X-API-Key) and OAuth2 client credentials; confirm which routes require which scheme, token URL reachability, scopes, and key rotation |
| Traffic | Payment endpoints / limits are service-specific | Claims spec states 150 requests/minute standard and 20 requests/minute for file upload; CI must avoid load-like behavior |
| Domain logic | Refund/payment states and outcomes | Claim filing, duplicate detection, 90-day filing window, adjudication, denial, and settlement lifecycle need domain-owner assertions |

The OpenAPI file gives three example server URLs under example.com. They are documentation placeholders, not real targets. Its top-level security declares API key and OAuth2 as alternatives; the customer must confirm actual enforcement and whether both credentials are needed for particular operations.

## Platform team inputs needed

- Real, reachable service endpoints for each environment and a decision about which environment CI may call.
- GitLab project access and the approved shared pipeline template/runner; runner network access to the service and OAuth token issuer.
- Protected, masked CI variables for the Postman API key, any required Postman access token, OAuth client credentials, and X-API-Key. Keep application credentials separate from Postman credentials and never print them in logs.
- Auth ownership: token audience, scopes, expiry/refresh expectations, key rotation, and whether health checks are intentionally unauthenticated.
- Service owners for safe test data, idempotency/cleanup, rate limits, and expected 409, 404, and lifecycle behavior.
- Approval and ownership model for changes to the API spec, generated collections, environments, and CI template.
- Runtime routing map for the mixed Lambda/ECS service, including any per-operation host differences, private DNS, certificates, or allowlists.

## What generated checks can and cannot establish

Generated requests and schema checks can establish that the spec can be represented as Postman assets and can provide a starting point for request/response shape checks. They can check declared response codes, fields, types, formats, and enums when the request is pointed at an actual service and the generated assertions cover them.

They cannot establish that a policy is active, a claim is within 90 days, duplicate detection is correct, an adjuster is authorized, a settlement is financially correct, or a workflow transition is valid unless those rules are explicitly implemented as tests with safe fixtures and trusted expected outcomes. A mock response only exercises the Postman collection path and must not be represented as evidence of live service behavior.

## Proposed adaptation steps

1. Keep the reusable onboarding action pattern and change spec-url to this repo's raw claims spec URL.
2. Use a separate service workspace/environment and confirm Postman workspace ownership and permissions.
3. Generate/export the three collections, inspect auth inheritance and generated requests, and map each operation to the correct actual environment host.
4. Collaborate with the platform team to place the Postman CLI run in its GitLab template, inject protected variables, and establish network access.
5. Begin with safe read-only health/list checks; add claim creation/adjudication/settlement tests only after fixtures, cleanup, idempotency, and business expected results are approved.
6. Document CI ownership, token/key rotation, spec drift review, rate-limit handling, and failure triage.

## Assessment boundary

This is analysis only, as requested for the second spec. No claims workflow has been run and no fictional endpoint or generated mock is presented as a live service result.
