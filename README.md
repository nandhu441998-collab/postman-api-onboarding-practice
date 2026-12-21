# Postman API onboarding practice

This repository is a practice implementation for the Postman Customer Success Engineer case study. It uses the payment/refund spec for the working onboarding run and documents claims processing as the second-spec adaptation analysis.

## Assessment status

| Criterion | Evidence in this repository | Status |
| --- | --- | --- |
| One service onboarded end to end to a real Postman workspace | Payment onboarding workflow and [successful onboarding run](https://github.com/nandhu441998-collab/postman-api-onboarding-practice/actions/runs/50866215156) | Completed; inspect the workspace and exported assets as well as the job result |
| OpenAPI source and generated assets | [Payment spec](payment-refund-api-openapi.yaml), [Postman exports](postman/), and [.postman resource map](.postman/resources.yaml) | Present |
| Second meaningfully different spec analysis | [Claims processing adaptation analysis](docs/adaptation-analysis-claims-processing.md) and [provided claims spec](claims-processing-api-openapi.yaml) | Documented; no claims workflow was run |
| Explain actions, checks, operations, run instructions, trade-offs, AI use | This README | Documented |
| Presentation and discussion | Required 30-minute presentation plus 15-minute discussion | Still to prepare separately; see final section |

## What the onboarding workflow does

The workflow in [.github/workflows/postman-onboarding.yml](.github/workflows/postman-onboarding.yml) calls the public Postman onboarding orchestrator. The orchestrator chains two actions:

1. The bootstrap action creates or updates the Postman workspace, uploads the OpenAPI definition to Spec Hub, generates baseline, smoke, and contract collections, and associates an environment.
2. The repo-sync action exports the generated collections and resource references to this repository and can create supporting CI, mock-server, monitor, and workspace-link assets.

The workflow points to the raw payment spec in this repository. GitHub Actions is the runner that downloads the spec and calls these actions. Postman is where the workspace and generated assets live. The repository stores the source spec, workflow, exported JSON, and IDs so later runs can sync the same assets.

The actual onboarding run used the user's Postman credentials and a real Postman workspace. A successful action run is evidence that the workspace onboarding path completed; inspect the Postman workspace and exported JSON to confirm the generated artifacts. It is not evidence that a live payment API was tested.

## CI workflow and live API boundary

[.github/workflows/ci.yml](.github/workflows/ci.yml) logs Postman CLI in, resolves the exported Smoke and Contract collection IDs from .postman/resources.yaml, then runs them only when the repository variable CI_BASE_URL is set. That variable must contain a real, reachable API URL supplied by the service/platform owner. CI_BASE_URL is currently not configured. Therefore the current workflow skips live API tests and cannot be described as passing live API validation.

An earlier run sent requests to a generated Postman mock server and received a saved 503 example for the create-refund request. That run demonstrated the collection/CLI path only. It was not a test of the payment service and is not assessment proof of live behavior. No mock-specific response selector or forced 201 has been added.

The provided example.com service URLs are placeholders. Do not point CI at them or the mock server as if they were the real API. The assessment does not provide AWS access or a real customer endpoint, so live service testing needs customer-side endpoint, network, authentication, and safe test-data inputs.

## What is universal and what varies

Universal: fetching a version-controlled OpenAPI spec, creating the Postman workspace/spec/collections/environment, exporting assets, retaining resource IDs, and putting collection execution into the team's CI system.

Per service: base URL, environment values, auth scheme and secrets, network route, rate limits, test data, business rules, and CI integration. The payment pilot is Lambda/API Gateway with GitHub Actions. The claims spec is mixed Lambda/ECS and the assessment says the claims group deploys with GitLab CI. See the [claims adaptation analysis](docs/adaptation-analysis-claims-processing.md) for the detailed differences and platform inputs.

## What generated checks mean

From an OpenAPI description, generated collections can provide requests and basic checks against declared response codes and data shapes. They are a useful baseline and starting point for review.

A spec cannot by itself verify business outcomes such as refund eligibility, idempotency, claim filing windows, adjudication correctness, user permissions, or settlement behavior. Those need service-owner knowledge, approved test data, and explicit assertions. A mock response verifies the mock and collection plumbing; it does not establish real service behavior.

## Run and configure

### Onboarding

1. Keep the chosen spec in the repository and set the workflow spec-url input to its raw GitHub URL. For this repository the payment spec URL is https://raw.githubusercontent.com/nandhu441998-collab/postman-api-onboarding-practice/main/payment-refund-api-openapi.yaml.
2. Configure GitHub Actions secrets POSTMAN_API_KEY and POSTMAN_ACCESS_TOKEN. The API key is used for Postman API/CLI access; the access token supports workspace linking and related features and can expire. Never paste secret values into the repository or issue comments.
3. Review the upstream action requirements and token permissions. The default GitHub token can lack permission for commits or generated workflow writes.
4. Run the onboarding workflow from the GitHub Actions tab. Review the run, Postman workspace, Spec Hub definition, generated collections/environments, and exported JSON. If rerunning, review what the action updates and check for duplicate or stale assets.

### Live collection CI

1. Add a repository variable named CI_BASE_URL only after a service owner supplies an actual reachable endpoint. Add CI_ENVIRONMENT if the collection needs a non-default environment label.
2. Keep Postman credentials in GitHub Actions secrets. Add service authentication secrets only when the real service and collection have a reviewed auth setup. Do not commit credentials.
3. Push or manually dispatch the CI workflow. Without CI_BASE_URL it explicitly skips smoke and contract execution; with it set, those collections receive the real URL as baseUrl.
4. Review the CLI output and service responses. A green job is meaningful as live API evidence only if the configured URL was a real service and its required auth/test-data setup was valid.

## Validation notes and issues encountered

- The onboarding workflow completed successfully against a real Postman workspace; see the linked run above and review the corresponding generated assets.
- The repo-sync generated assets included mock-server support. The first CI experiment used that mock and exposed a saved 503 example. This was not a live API test. The CI workflow was changed to remove the hard-coded mock URL and to skip service tests until a real CI_BASE_URL is supplied.
- The provided OpenAPI specs use fictional example.com hosts, and no customer AWS, internal repository, gateway, or service credentials are available in this exercise. The customer platform team must supply those before live service execution.
- The claims analysis is a design review of a second spec only. It does not claim a second onboarding run.

## Presentation still required

The assessment also requires a PDF or PPTX deck for a 30-minute presentation and 15-minute discussion. Cover the operational problem and assumed time savings; demo the real Postman workspace, spec, collections, environments, and monitors; explain what the generated assets prove; compare the payment pilot with claims and GitLab; describe a credible 60-day path for roughly 50 services, failure handling, platform-team ownership, and Day-90 handoff. State assumptions and keep the mock run clearly labeled as non-live evidence.

## AI use

AI assistance was used to explain the workflow, review the assessment criteria, draft the adaptation analysis, and revise repository documentation and CI configuration. The user supplied the Postman/GitHub account setup and initiated the real onboarding workflow; generated assets and run outcomes should be checked directly in GitHub and Postman. AI did not validate a live customer API, and the claims service was not executed.
