# Claims processing: adaptation analysis

## Purpose and scope

This is a design review of the assessment's claims-processing OpenAPI definition, compared with the payment/refund service already onboarded in this practice repository. The claims service has not been onboarded to Postman or tested. No claims endpoint, credentials, network route, or approved test data were supplied.

- Assessment source: [claims-processing-api-openapi.yaml](https://github.com/postman-cs/cse-case-study-exercise/blob/main/specs/claims-processing-api-openapi.yaml)
- Local copy for review: [specs/claims-processing-api-openapi.yaml](../specs/claims-processing-api-openapi.yaml)
- Working pilot: [payment-refund-api-openapi.yaml](../payment-refund-api-openapi.yaml)

## What can be reused

The onboarding pattern stays the same: put the reviewed OpenAPI spec under version control, point the onboarding process at its raw URL, create or update the Postman workspace and Spec Hub definition, generate baseline/smoke/contract collections, associate an environment, export the resources, and retain their IDs. Review generated requests and checks with the service owner before treating them as meaningful tests.

The existing GitHub Actions workflow is configured for the payment/refund spec. It does not automatically discover every spec in this repository and it does not onboard claims. A separate run would need an explicit spec URL and a deliberate workspace/resource naming choice. Avoid blindly rerunning against the same workspace until the action's update and duplicate behavior is understood.

## What changes for claims

| Area | Payment/refund pilot | Claims processing implications |
| --- | --- | --- |
| Service architecture | Described as Lambda/API Gateway | Assessment describes a mix of Lambda and ECS. Confirm ownership and runtime boundaries with the service/platform teams. |
| Team CI | GitHub Actions is used in this practice repo | Assessment says this group deploys with GitLab CI. The Postman onboarding workflow's GitHub runner does not itself configure that GitLab pipeline. |
| Authentication | Must be confirmed for the real payment endpoint | Claims spec describes more than one security scheme, including OAuth 2.0 bearer access and an API key. Confirm which operations require which scheme, token acquisition, scopes, rotation, and safe secret storage. |
| Environments | Example hosts are placeholders; CI base URL is intentionally unset | Claims example hosts are also placeholders. Obtain actual environment URLs and decide which environment is safe for smoke/contract checks. |
| Business checks | Refund rules need service-owner assertions | Claim filing, adjudication, and settlement need domain-specific assertions, role/permission checks, and approved records. Generated schema/status checks alone do not prove those outcomes. |
| Network and test data | A reachable endpoint and safe test records are missing | Confirm route to each Lambda/ECS-backed service, gateway/WAF behavior, test identities, claim fixtures, cleanup, and rate limits. |

The assessment's example.com values are documentation placeholders. Do not use them as real CI targets or infer that AWS access is available from the architecture description.

## Suggested implementation sequence

1. Ask the claims service owner for a real non-production base URL, environment name, network path, and service contact. Confirm which claims operations are safe for automation and how created records will be cleaned up.
2. Review the spec with the API owner. Validate paths, request/response schemas, status codes, OAuth scopes, API-key requirements, and any operation-specific security overrides. Ask about idempotency, filing windows, adjudication transitions, settlement behavior, and negative cases that the schema does not describe.
3. In Postman, onboard the claims spec to a clearly named workspace or a deliberately chosen existing workspace. Keep the generated Spec Hub definition and collections identifiable as claims assets. Do not imply that payment collections or environments cover claims.
4. Set environment values only from approved service-owner inputs. Keep tokens and API keys in Postman/GitLab secret stores, not in the spec, exported collection, README, or Git history. Use least-privilege non-production credentials.
5. Review generated requests and checks. Add explicit assertions for business outcomes with owner-approved test data. Check cleanup and avoid destructive or financially consequential operations unless the service owner approves them.
6. Connect collection execution to the team's GitLab CI pipeline. Have the GitLab owner provide a protected-variable plan and runner connectivity. The pipeline can call Postman CLI or another approved runner, but its configuration, secrets, network access, and failure policy belong in GitLab and need to follow that team's controls.
7. Run first in a safe environment, inspect request/response evidence, and agree on expected failures and ownership. Only report live API validation after a run targets the real claims service with valid auth and approved data.

## Inputs still required

- Reachable non-production base URL(s), environment names, and network/runner access
- OAuth issuer/token flow, scopes, API-key provisioning, rotation, and secret ownership
- Service owner contacts and approved test users/claims/fixtures
- Safe operations, cleanup behavior, rate limits, and data-retention expectations
- GitLab runner type, protected variables, pipeline permissions, artifact retention, and failure notifications
- Business acceptance criteria for filing, adjudication, settlement, authorization, and negative scenarios

## Assessment boundary

This file demonstrates that the second spec was reviewed and that the onboarding approach was adapted to a different architecture, authentication model, and CI system. It is analysis only. It does not claim that a claims workspace, collection, monitor, GitLab pipeline, or live API test has been created or passed.
