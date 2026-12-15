# Accelerator-pipelines voor Azure DevOps

Omzetting van de Accelerator-workflows uit `.github/workflows/` naar Azure
Pipelines. De Configurator-workflows (`configurator-*`, `validate-configurator`,
`assistant-live`) zijn niet omgezet.

| Azure DevOps-pipeline | GitHub-origineel | Trigger |
| --- | --- | --- |
| `accelerator-validate.yml` | `validate.yml` (Accelerator-jobs) | PR, push naar `main`, handmatig |
| `accelerator-verify-deployment.yml` | `verify-deployment.yml` | Handmatig |
| `accelerator-publish-release.yml` | `publish-release.yml` | Handmatig, alleen `main` |
| `accelerator-validate-stackit-flavors.yml` | `validate-stackit-flavors.yml` | Ma 05:17 UTC, handmatig |
| `templates/verify-deployment-job.yml` | `workflow_call` van `verify-deployment.yml` | Gebruikt door de twee hierboven |

## Eenmalige inrichting

1. **Pipelines aanmaken**: *Pipelines → New pipeline → Existing Azure Pipelines
   YAML file*, één per bestand hierboven (niet voor `templates/`).
2. **STACKIT-extensie** installeren: *STACKIT Service Connection*
   ([marketplace](https://marketplace.visualstudio.com/items?itemName=SchwarzDigits.stackit-service-connection),
   [bron](https://github.com/stackitcloud/azure-devops-stackit-service-connection-extension)).
   Die levert de taak `StackitAuthenticate@1`.
3. **Service connection** `stackit-landing-zone-test` van het type STACKIT,
   methode *Workload Identity Federation*, voor het test-serviceaccount.
4. **Federated identity provider** op dat STACKIT-serviceaccount (vervangt de
   GitHub-issuer `token.actions.githubusercontent.com`):
   - Issuer: `https://vstoken.dev.azure.com/<ORGANIZATION_ID>` (instanceId uit
     `https://dev.azure.com/<org>/_apis/connectionData`)
   - `aud` equals `api://AzureADTokenExchange`
   - `sub` equals `sc://<org>/<project>/stackit-landing-zone-test`

   Bij de Accelerator zelf kan dat via `federated_identity_providers` in de tfvars.
5. **Environment** `terraform-plan` (*Pipelines → Environments*) met:
   - een **Approval**-check (vervangt de GitHub environment protection),
   - een **Exclusive Lock**-check (vervangt de `concurrency: landing-zone-test`).
6. **Variable group** `landing-zone-test` (*Pipelines → Library*):

   | Variabele | GitHub-origineel | Geheim |
   | --- | --- | --- |
   | `LZ_TEST_ORGANIZATION_ID` | `vars.TF_VAR_ORGANIZATION_ID` | nee |
   | `LZ_TEST_REGION` | `vars.TF_VAR_REGION` | nee |
   | `LZ_TEST_STATE_BUCKET` | `vars.TF_STATE_BUCKET` | nee |
   | `LZ_TEST_STATE_ACCESS_KEY_ID` | `secrets.AWS_ACCESS_KEY_ID` | ja |
   | `LZ_TEST_STATE_SECRET_ACCESS_KEY` | `secrets.AWS_SECRET_ACCESS_KEY` | ja |

   `STACKIT_SERVICE_ACCOUNT_EMAIL` hoort hier niet in: die komt uit de service
   connection. De namen beginnen bewust niet met `TF_VAR_`, omdat Azure DevOps
   niet-geheime variabelen automatisch als omgevingsvariabele exporteert.
7. **Rechten** geven aan pipelines *Verify Deployment* en *Publish Release* op
   de service connection, de environment en de variable group.
8. **Tag pushen (Publish Release)**: geef de *Build Service*-identiteit van het
   project **Contribute** en **Create tag** op de repository.
9. **PR-validatie (alleen Azure Repos)**: het `pr:`-blok werkt alleen voor GitHub-
   en Bitbucket-repos. Voeg bij Azure Repos `accelerator-validate` toe als
   *Build validation* in de branch policy van `main`.

## Verschillen met GitHub Actions

- **Change scope**: Azure DevOps kent geen "vorige SHA" van een push. CI- en
  handmatige runs voeren daarom altijd alle checks uit. PR's vergelijken met de
  merge-base van de doelbranch, zoals voorheen.
- **Niet omgezet**: `dependency-review` (GitHub-actie; alternatief is
  `AdvancedSecurity-Dependency-Scanning@1` als je GHAzDO-licenties hebt) en
  `workflow-docs` (controleert de inventaris van `.github/workflows`).
- **Publish Release**: er bestaan geen GitHub Releases. De pipeline pusht de tag
  en publiceert de broncode-archieven (`tar.gz`, `zip`), `RELEASE_NOTES.md`,
  `SHA256SUMS` en een **ongetekende** `provenance.json` als pipeline-artifact
  `release-<versie>`. Dat is zwakker dan de Sigstore-attestatie van GitHub.
  Blijft de repo op GitHub, dan kun je dit vervangen door `GitHubRelease@1`.
- **Verify Deployment** checkt altijd de commit van de run uit. De input `ref`
  vervalt daarmee.
- **Timeout**: de cycle mag 120 minuten duren. Op het gratis Microsoft-hosted
  niveau (privéproject) is de grens 60 minuten. Daarvoor heb je een betaalde
  parallel job of een self-hosted agent nodig.
- **TFLint**: `tflint --init` haalt plugins anoniem van GitHub. Bij rate limits
  zet je in die stap de env `GITHUB_TOKEN` met een read-only token.
