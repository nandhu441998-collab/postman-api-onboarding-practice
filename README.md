# Postman API onboarding practice

This repository is a practice implementation of the Postman Customer Success Engineer case study. The payment/refund API is the one service onboarded to a real Postman workspace. Claims processing is documented as a second-spec adaptation analysis; no claims onboarding run was performed.

## Assessment evidence

| Criterion | Evidence | Status |
| --- | --- | --- |
| Onboard one service to Postman | [Onboarding workflow](.github/workflows/postman-onboarding.yml), [successful GitHub Actions run](https://github.com/nandhu441998-collab/postman-api-onboarding-practice/actions/runs/50866215156), Postman workspace, and exported assets | Onboarding run completed; inspect the workspace and exports to confirm generated artifacts. This does not prove a live payment API was tested. |
| Provide the source spec and generated assets | [Payment spec](payment-refund-api-openapi.yaml), [Postman exports](postman/), and [.postman resource map](.postman/resources.yaml) | Present |
| Analyze a second, meaningfully different spec | [Claims processing adaptation analysis](docs/claims-processing-adaptation.md) and [claims OpenAPI spec](specs/claims-processing-api-openapi.yaml) | Analysis only; no claims workflow was run |
| Explain setup, operations, trade-offs, and AI use | This README and the adaptation analysis | Documented |
| Present and discuss | Assessment asks for a presentation and discussion | Prepare separately |

## How onboarding works

The workflow in [.github/workflows/postman-onboarding.yml](.github/workflows/postman-onboarding.yml) calls Postman's onboarding orchestrator. Its bootstrap action creates or updates the Postman workspace, adds the OpenAPI definition to Spec Hub, generates baseline, smoke, and contract collections, and associates an environment. Its repo-sync action exports generated collections and resource references to this repository and can create supporting CI, mock-server, monitor, and workspace-link assets.

GitHub Actions is the runner. It checks out this repository, downloads the configured raw OpenAPI file, and calls the actions. Postman stores the workspace and generated resources. Repository files preserve the source spec, workflow, exported JSON, and resource IDs for review and later sync.

The working onboarding run used the payment/refund spec. Its source is [payment-refund-api-openapi.yaml](payment-refund-api-openapi.yaml). The claims spec at [specs/claims-processing-api-openapi.yaml](specs/claims-processing-api-openapi.yaml) is included for analysis and is not wired into the existing workflow.

## CI and live API boundary

[.github/workflows/ci.yml](.github/workflows/ci.yml) logs the Postman CLI in and resolves exported Smoke and Contract collection IDs from .postman/resources.yaml. It runs service tests only when repository variable CI_BASE_URL is set to a real, reachable API URL supplied by the service or platform owner. That variable is not configured, so the current workflow skips live API tests.

An earlier experiment sent requests to a generated Postman mock server and received a saved 503 example for the create-refund request. That showed the collection and CLI path only. It did not test the payment service and is not proof of live behavior. No mock-specific response selector or forced 201 response has been added. The provided example.com service URLs are placeholders. This exercise supplies no customer endpoint, AWS access, internal network route, or service credentials. Live testing requires those inputs, approved authentication, and safe test data from the service owner.

## What is shared and what changes per service

The repeatable onboarding steps are to version the OpenAPI spec, create the Postman workspace and Spec Hub definition, generate and review collections and environments, export artifacts and IDs, then connect collection execution to the team's CI system.

Each service needs its own base URL, environment values, auth setup and secrets, network access, rate limits, test data, business rules, and CI integration. The payment pilot describes Lambda/API Gateway and GitHub Actions. The claims spec spans Lambda and ECS, and the assessment describes GitLab CI for that group. See the [claims adaptation analysis](docs/claims-processing-adaptation.md) for the differences and the inputs needed before implementation.

## What generated checks can prove

OpenAPI-generated collections provide requests and basic checks based on declared response codes and data shapes. They are a starting point for review. A spec alone cannot verify business outcomes such as refund eligibility, idempotency, claim filing windows, adjudication correctness, permissions, or settlement behavior. Those checks need service-owner knowledge, approved test data, and explicit assertions. A mock response verifies mock and collection plumbing; it does not establish real service behavior.

## Run and configure

### Onboarding

1. Keep the selected spec in this repository and point the onboarding workflow's spec-url input at its raw GitHub URL. The payment spec URL is https://raw.githubusercontent.com/nandhu441998-collab/postman-api-onboarding-practice/main/payment-refund-api-openapi.yaml.
2. Store POSTMAN_API_KEY and POSTMAN_ACCESS_TOKEN as GitHub Actions secrets. Never put secret values in repository files or issue comments. The API key supports Postman API/CLI access; the access token supports workspace linking and related features and may expire.
3. Review the upstream action requirements and token permissions. GitHub's default token may not have permission to commit generated files or workflow changes.
4. Run onboarding from the repository's Actions tab. Review the workflow result, Postman workspace, Spec Hub definition, collections, environment, and exported JSON. Before rerunning, check which assets the action updates to avoid stale or duplicate resources.

### Live collection CI

1. Add repository variable CI_BASE_URL only after the service owner supplies an actual reachable endpoint. Add CI_ENVIRONMENT if the collection needs a non-default environment label.
2. Keep Postman credentials in Actions secrets. Add service-auth secrets only after the real service and collection have a reviewed auth setup. Do not commit credentials.
3. Push a change or manually dispatch the CI workflow. Without CI_BASE_URL, it skips smoke and contract execution. With it, those collections receive the real service URL as baseUrl.
4. Review the CLI output and service responses. A green job is live API evidence only when it used the real service with valid auth and test data.

## Validation notes

- The onboarding workflow completed against a real Postman workspace; the linked run and generated assets are the relevant evidence.
- Repo-sync produced mock-server support. The first CI experiment used that mock and exposed a saved 503 example. CI was changed to remove the hard-coded mock URL and skip service tests until CI_BASE_URL is supplied.
- The provided service URLs are fictional placeholders. No customer AWS, internal repository, gateway, or service credentials are available in this exercise.
- The claims document is a design review of a second spec, not evidence of a second onboarding run.

## Presentation and AI use

The assessment asks for a PDF or PPTX presentation and discussion. Cover the operational problem and any time-saving assumptions; demonstrate the real Postman workspace, spec, collections, environments, and monitors; explain what generated assets prove; compare payment onboarding with claims and GitLab; and describe a credible 60-day approach for roughly 50 services, failure handling, platform-team ownership, and Day-90 handoff. Label the mock experiment clearly and state assumptions.

AI assistance was used to explain the workflow, review criteria, draft adaptation analysis, and revise repository documentation and CI configuration. The user supplied account setup and initiated the real onboarding workflow. Verify generated assets and run outcomes directly in GitHub and Postman. AI did not validate a live customer API, and claims was not executed.
