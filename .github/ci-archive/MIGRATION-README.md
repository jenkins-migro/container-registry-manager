# Jenkins to GitHub Actions Migration Report

## Summary

Migrated the repository Jenkins configurations to GitHub Actions and archived the original Jenkins sources under `.github/ci-archive/`.

## Source Jenkins pipelines

| Original path | Archived path | Pipeline type | Migrated workflow |
| --- | --- | --- | --- |
| `Jenkinsfile` | `.github/ci-archive/Jenkinsfile` | Scripted Jenkins pipeline using external workspace management | `.github/workflows/external-workspace-maven.yml` |
| `toolsagents/Jenkinsfile` | `.github/ci-archive/toolsagents/Jenkinsfile` | Declarative Jenkins pipeline with per-stage tools/agents | `.github/workflows/tools-agents-maven.yml` |
| `softwareclusterpipeline/Jenkinsfile` | `.github/ci-archive/softwareclusterpipeline/Jenkinsfile` | Declarative Jenkins pipeline backed by `acp3_shared_library` | `.github/workflows/software-cluster-release.yml` |

## Workflow mapping

### External Workspace Maven CI

- Jenkins `node('linux')` build/package stages map to the `build-and-package` job on `ubuntu-latest`.
- Jenkins `node('test')` unit and integration stages map to the `tests` job.
- `archiveArtifacts` and `publishTestResults` map to uploaded workflow artifacts for jars and XML reports.
- Jenkins external workspace sharing maps to separate GitHub-hosted runner workspaces with explicit checkout/setup in each job.

### Tools Agents Maven CI

- Jenkins `agent { label 'linux' }` stages map to `ubuntu-latest` build and test jobs.
- Jenkins Maven/JDK tool declarations map to `actions/setup-java` using Temurin JDK 11 and Maven cache.
- Jenkins `stash`/`unstash` maps to upload/download artifact steps.
- Jenkins Sonar credentials binding maps to the `SONAR_TOKEN` GitHub Actions secret.

### Software Cluster Release

- Jenkins parameters map to `workflow_dispatch` inputs. GitHub Actions has a practical limit on top-level manual inputs, so less frequently changed Jenkins parameters are accepted through the `parameters_json` input.
- Jenkins pipeline environment variables are represented in workflow-level `env` values.
- Jenkins stage conditions map to job/step `if:` expressions.
- Jenkins parallel image preparation and production package branches map to independent jobs and conditional steps.
- Calls to unavailable `acp3_shared_library` routines are represented as inline shell expansion points that create the same workspace/output directories and preserve the execution order for repository-local migration. To perform production packaging, replace those expansion points with the corresponding shell commands or checked-in scripts from the original shared library implementation.

## Required secrets and variables

| Jenkins credential or environment | GitHub Actions replacement | Used by |
| --- | --- | --- |
| `credentials('sonar-token')` | `SONAR_TOKEN` repository or organization secret | `.github/workflows/tools-agents-maven.yml` |
| Artifactory service URL from `CredentialManager.DevZoneService.E_ARTIFACTORY_WRN` | `ARTIFACTORY_URL` workflow environment value; add Artifactory credential secrets if uploads are enabled | `.github/workflows/software-cluster-release.yml` |
| Jenkins labels `linux`, `test`, `docker`, `shared_lib`, `sonar` | `ubuntu-latest` GitHub-hosted runner by default; replace with self-hosted runner labels if the same specialized tooling is required | All migrated workflows |

## Action security

The workflows use GitHub-owned actions pinned to immutable commit SHAs:

- `actions/checkout` v4.2.2: `11bd71901bbe5b1630ceea73d27597364c9af683`
- `actions/setup-java` v4.7.1: `c5195efecf7bdfc987ee8bae7a71cb8b11521c00`
- `actions/upload-artifact` v4.6.2: `ea165f8d65b6e75b540449e92b4886f43607fa02`
- `actions/download-artifact` v4.3.0: `d3f86a106a0bac45b974a628896c90dbdf5c8093`

The GitHub Advisory Database check tool was invoked for the added Actions dependencies, but the runtime reported that a GitHub token was required. No advisory result was available from that tool in this environment.

## Validation

- `actionlint` was installed outside the repository with `go install github.com/rhysd/actionlint/cmd/actionlint@latest`.
- `actionlint .github/workflows/*.yml` completed successfully.
- No repository test suite exists beyond workflow syntax validation.

## Follow-up for production parity

The `softwareclusterpipeline` Jenkinsfile imports `acp3_shared_library`, but that shared library source is not present in this repository. The migrated workflow therefore preserves parameters, control flow, stage ordering, environment variables, and artifact boundaries, while marking each shared-library routine as an inline shell expansion point. Production users should port the shared library implementations into repository scripts or reusable workflows before enabling release uploads.
