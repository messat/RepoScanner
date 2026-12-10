# Repo Scanner

A .NET 10 console app that scans every repository in an Azure DevOps organisation for security problems. It runs as two Azure Container Apps jobs, one for the nightly scan and one for the dashboard's "Scan now", and for each scan request on its queue it:

- **clones** the repository's default branch, its latest commit only, with a read-only PAT,
- **scans** it for hard-coded secrets, NuGet packages with known vulnerabilities or deprecated versions, and insecure C# code patterns,
- **saves** the findings in Azure SQL, matched to the ones already there, so a fixed finding is resolved and one that comes back is reopened,
- **logs** a summary of each scan, so a scan that failed can be found in Log Analytics.

It is one part of Code Repo Analysis. The [Enqueuer](https://github.com/messat/Enqueuer) puts one scan request per repository on the nightly queue at 02:00 UTC, and the [Code Repo Analysis Dashboard](https://github.com/messat/Dashboard) shows the findings and lets developers suppress or resolve them. This repository also holds the data library the dashboard shares, and the pipeline that deploys the scanner and the dashboard. The decisions behind it are in [docs/adr](docs/adr/README.md), and each Issue's design is in [docs/design](docs/design).

## Demo

<a href="https://www.youtube.com/watch?v=RfSHf4KlVD0"><img src="https://img.youtube.com/vi/RfSHf4KlVD0/maxresdefault.jpg" alt="Code Repo Analysis Dashboard demo video" width="640"></a>

The scanner has no screen of its own, so the video shows the Code Repo Analysis Dashboard, where its findings appear.

## About this repository

This GitHub repository is a copy of the working repository in Azure DevOps, with its full history: every commit, every feature branch and every pull request merge, from the first commit on 2026-09-23. That's why the docs and commit messages refer to Azure DevOps:

- Numbers such as `#17` or `#100` are work items on the project's Azure Boards. Each Issue is a work item with its own `feature/` branch, named with its number: Issue 1 is `#2` (`feature/2-solution-skeleton-and-host`), and Issue 13 is `#76`.
- `Merged PR 28` and the like are pull requests in Azure DevOps. `develop` holds the finished work from Issues 1 to 13; `main` receives it as a release.
- `ADR-001` to `ADR-030` are this repository's decision records. `DASH-ADR-001` is one of the Dashboard's.

## How it works

![Scanner architecture: enqueuer and scanner Container Apps Jobs, storage queues, Azure DevOps, nuget.org, Key Vault, Azure SQL and the Blazor dashboard](docs/images/scanner-architecture-v2.png)

Scan requests arrive in two lanes, each a queue with its own job: `scan-nightly`, which the enqueuer fills at 02:00 UTC, and `scan-ondemand`, which the dashboard's "Scan now" fills. Each lane also has a poison queue, `scan-nightly-poison` and `scan-ondemand-poison`: a side queue where a message that cannot be processed is put aside, and kept for 30 days for someone to look at, so it does not block the rest.

1. **Starting.** Container Apps checks each queue every 30 seconds and starts that lane's job when a message is waiting, one execution at a time. The scanner starts with its settings from environment variables and the PAT from Key Vault, and takes the messages one at a time until the queue is empty or too little of its 50-minute budget is left for another repository.
2. **Choosing.** A message it cannot read goes straight to its lane's poison queue. A request for a repository another execution is scanning, or one already scanned since the request was queued, is deleted without a scan.
3. **Cloning.** git clones the repository's default branch, latest commit only, into a new folder, which is deleted after the scan. The PAT goes in a header sent only to the organisation.
4. **Scanning.** The secret, package and code-pattern scanners each read the files in turn. A secret is saved only as a masked preview and a hash. If one scanner fails, the others carry on, and the scan run is `PartiallyCompleted`.
5. **Saving.** The findings are matched to the ones already stored by fingerprint: new ones are added, ones no longer found are resolved and ones found again are reopened, each change recorded. Then the message is deleted. A failed scan leaves its message to be tried again, and on its 4th pick-up it is moved to the poison queue.
6. **Reporting.** Each scan ends with one summary line. Every line about it carries the request's correlation ID, made by the enqueuer or the dashboard, so one search follows a request from the app that sent it to the end of its scan (see [Logs](#logs)).

## Tech stack

- .NET 10 console app on the .NET Generic Host, with every setting checked at start-up
- EF Core with the SQL Server provider, for Azure SQL Database or a local SQL Server, and SQLite in memory for the Data tests
- Roslyn (`Microsoft.CodeAnalysis.CSharp`), the C# compiler's parser, for the code-pattern scanner
- nuget.org's vulnerability and package data over HTTP, with `NuGet.Versioning` for floating versions and `Microsoft.Extensions.Http.Resilience` for retries
- git, run as a process, to clone from Azure DevOps
- Azure Storage Queues (`Azure.Storage.Queues`), signed in with a managed identity through `Azure.Identity`, or Azurite locally
- Serilog, writing text in Development and one compact JSON object per line everywhere else
- NUnit, with coverlet enforcing 80% line coverage of Core and Scanner
- Docker: a two-stage image on the .NET 10 runtime with git, running as a non-root user
- Azure Pipelines, Azure Container Apps Jobs, Azure Container Registry, Key Vault, Azure SQL Database and Log Analytics, with App Service for the dashboard

## Quick start

The quickest way to see it work is to scan the pretend repositories in `tests/fixtures`, whose secrets are fake and whose insecure code is there on purpose. It needs only the .NET 10 SDK, SQL Server on your machine (Express is enough) with Windows authentication, and an internet connection for nuget.org.

1. Run the tests. They need no setup:

   ```bash
   dotnet test RepoScanner.sln
   ```

2. Save the database's connection string as a user environment variable. `.\SQLEXPRESS` is SQL Server Express on this machine; change it if yours has another name:

   ```bash
   setx Scanner__Database__ConnectionString "Server=.\SQLEXPRESS;Database=RepoScanner;Trusted_Connection=True;TrustServerCertificate=True"
   ```

3. Open a new terminal, so it sees the variable, and create the database and its tables by applying the migrations, which hold the table schema in `src/RepoScanner.Data/Migrations`. Run the second command again whenever you pull a change that adds a migration:

   ```bash
   dotnet tool restore
   ```

   ```bash
   dotnet ef database update --project src/RepoScanner.Data --startup-project src/RepoScanner.Data
   ```

4. Scan the fake secrets, then the insecure code. Each scan ends with a summary line, such as `Scan run 1 Completed (OnDemand) for Local/secrets-repo ... 9 found, 9 new ...`:

   ```bash
   dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/secrets-repo
   ```

   ```bash
   dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/patterns-repo
   ```

5. See what it found. In SSMS, in the `RepoScanner` database, this lists each finding with its rule, severity, file, line and status:

   ```sql
   SELECT r.Name AS Repository, f.RuleId, f.Severity, f.FilePath, f.LineNumber, f.Status, f.Message
   FROM Findings AS f
   JOIN Repositories AS r ON r.Id = f.RepositoryId
   ORDER BY r.Name, f.FilePath, f.LineNumber;
   ```

Scanning from the queue, as in Azure, also needs Azurite and an Azure DevOps PAT: see [Scan from the queue locally](#scan-from-the-queue-locally).

## Project structure

```text
RepoScanner/
|-- RepoScanner.sln
|-- Dockerfile                 the scanner image, with .env.example for its local settings
|-- azure-pipelines.yml        builds and tests both apps, pushes the image, migrates, deploys both
|-- deploy/                    the deploy scripts the pipeline runs
|-- scripts/                   enqueue-local.ps1 and test-container.ps1, for local runs
|-- docs/                      decision records, one design per Issue, and the scan request contract
|-- src/
|   |-- RepoScanner.Core/      domain types shared by every project, with no dependencies
|   |-- RepoScanner.Data/      EF Core database access and migrations, shared with the dashboard
|   `-- RepoScanner.Scanner/   the console app, one folder per part: Queue, Sources, Secrets, Packages, CodePatterns...
`-- tests/                     NUnit tests per project, and fixtures/: pretend repositories with fake secrets and insecure code
```

References only point towards Core, so the dashboard can use Core and Data without pulling in Azure or Roslyn.

## Build and run

Needs the .NET 10 SDK (pinned in `global.json`) and Git 2.31 or later on PATH. The other tools each section needs are named there.

```bash
dotnet build RepoScanner.sln
```

```bash
dotnet test RepoScanner.sln
```

The tests need no database server: the Data tests use a new in-memory SQLite database for each test. `dotnet test` fails if line coverage of Core or Scanner drops below 80%. A few tests are skipped on Windows unless Developer Mode is on, because they create shortcut-like links to other files and folders. The pipeline runs the same tests on Linux after every merge into `develop`; nothing runs them on a pull request, so run them before completing one.

To run the scanner, start with `--path`, as in [Quick start](#quick-start). On its own, `dotnet run` reads its queue, as the scanner does in Azure, so it first needs the setup in [Scan from the queue locally](#scan-from-the-queue-locally).

## Configuration

Settings come from the appsettings files, then environment variables, then the command line; later sources win. As environment variables, `:` becomes `__`, for example `Scanner__Queue__Name`. The app checks its settings when it starts and refuses to run if any are missing or invalid. These have no default:

| Setting | Needed | Notes |
|---|---|---|
| `Scanner:Database:ConnectionString` | Always | The findings database. Locally a user environment variable, never in an appsettings file |
| `Scanner:Queue:Name` | Queue mode | `scan-nightly` or `scan-ondemand`: the queue says whether a scan is nightly or on demand |
| `Scanner:Queue:ConnectionString` or `Scanner:Queue:ServiceUri` | Queue mode | The connection string locally (Azurite), the service URI with the managed identity in Azure |
| `Scanner:AzureDevOps:OrganizationUrl` | Queue mode | The organisation repositories are cloned from |
| `Scanner:AzureDevOps:Pat` | Queue mode | A PAT with Code (Read) only. Locally a user environment variable, in Azure a Key Vault secret reference, never in an appsettings file (ADR-007) |

`appsettings.Development.json`, which `dotnet run` uses, sets the queue settings for Azurite and the organisation. The rest, such as the time limits, the poison queue's name and the log format, have defaults in the options classes in `src/RepoScanner.Scanner/Configuration`.

## Database and migrations

The findings are stored in a SQL Server database called `RepoScanner`: locally on the SQL Server installed on your machine ([ADR-017](docs/adr/ADR-017-everything-runs-locally-before-azure.md)), in Azure on Azure SQL Database ([ADR-015](docs/adr/ADR-015-azure-sql-basic-in-uk-west.md)). The tables and the reasons for them are in the [Issue 2 design](docs/design/2026-09-24-data-model-and-persistence.md).

The tables come only from the EF Core migrations in `src/RepoScanner.Data/Migrations`. Locally, create or update the database as in steps 2 and 3 of [Quick start](#quick-start); do not create it by hand. After changing an entity in Core or a configuration in `src/RepoScanner.Data/Configurations/`, add a migration, read the generated file, then apply it:

```bash
dotnet ef migrations add <DescriptiveName> --project src/RepoScanner.Data --startup-project src/RepoScanner.Data
```

A change that removes or renames something is done in steps across releases (add the new, move the code over, remove the old later), never in one deployment ([ADR-006](docs/adr/ADR-006-migrations-applied-by-the-pipeline.md)).

### Who applies migrations

- **Locally:** you, with `dotnet ef database update`.
- **Azure:** only the pipeline's Migrate stage, as `id-pipeline`. Its Build stage writes an idempotent script with `dotnet ef migrations script --idempotent`, and Migrate applies it before either app is deployed; if it fails, nothing is deployed ([ADR-030](docs/adr/ADR-030-deploy-to-a-dev-environment-through-azure-pipelines.md)).
- **Never the scanner:** it has no rights to change the schema ([ADR-008](docs/adr/ADR-008-two-privilege-levels.md)).

### For the scanner container

A Linux container cannot use Windows authentication, so the container signs in with its own SQL login, `repo_scanner_local`, with read and write rights only, as the scanner has in Azure. With TCP/IP on port 1433 and mixed-mode authentication turned on for your SQL Server, create it once, and put its password only in `.env` (see [Run in a container](#run-in-a-container)):

```sql
CREATE LOGIN repo_scanner_local WITH PASSWORD = N'<password>', DEFAULT_DATABASE = RepoScanner, CHECK_POLICY = ON;
GO
USE RepoScanner;
GO
CREATE USER repo_scanner_local FOR LOGIN repo_scanner_local;
ALTER ROLE db_datareader ADD MEMBER repo_scanner_local;
ALTER ROLE db_datawriter ADD MEMBER repo_scanner_local;
```

### Database users in Azure

In Azure the database has three users, one per identity, added by hand by the server's Entra admin; no pipeline creates a user or grants a role. Their roles and the reasons are in the [pipelines design](docs/design/2026-10-19-build-and-deployment-pipelines.md). The script:

```sql
CREATE USER [id-scanner] FROM EXTERNAL PROVIDER WITH OBJECT_ID = 'fce27e24-9ffa-40e2-a01e-06415f765586';
ALTER ROLE db_datareader ADD MEMBER [id-scanner];
ALTER ROLE db_datawriter ADD MEMBER [id-scanner];
CREATE USER [id-dashboard] FROM EXTERNAL PROVIDER WITH OBJECT_ID = '8c4068b3-51a9-4c54-b95f-356b9ef4a894';
ALTER ROLE db_datareader ADD MEMBER [id-dashboard];
ALTER ROLE db_datawriter ADD MEMBER [id-dashboard];
CREATE USER [id-pipeline] FROM EXTERNAL PROVIDER WITH OBJECT_ID = 'f7ab4ce3-509a-471d-8233-79987139e26e';
ALTER ROLE db_ddladmin ADD MEMBER [id-pipeline];
ALTER ROLE db_datareader ADD MEMBER [id-pipeline];
ALTER ROLE db_datawriter ADD MEMBER [id-pipeline];
GRANT REFERENCES ON SCHEMA::dbo TO [id-pipeline];
```

## Scan a local folder

With `--path`, the scanner scans a folder on your machine instead of reading the queue, and saves the findings to the database. The three pretend repositories in `tests/fixtures` are there to try it on: `secrets-repo`, `packages-repo` and `patterns-repo`.

```bash
dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/packages-repo
```

- **Secrets:** each finding keeps a masked preview and a SHA-256 hash; the secret itself is never saved or logged ([ADR-023](docs/adr/ADR-023-secret-hash-is-an-unsalted-sha-256.md)).
- **Packages:** reads the `.csproj` and `Directory.Packages.props` files and reports a package version with a known vulnerability (`PKG001`) or one nuget.org marks deprecated (`PKG002`). It needs internet access to `api.nuget.org` ([ADR-026](docs/adr/ADR-026-package-vulnerabilities-from-nuget-org-without-a-restore.md)).
- **Code patterns:** reads each `.cs` file with Roslyn and reports six insecure patterns, each with what to do instead ([ADR-018](docs/adr/ADR-018-code-pattern-rules-from-a-roslyn-syntax-walker-justified-by-analyser-ids.md)):

  | Rule | Reports | Severity |
  |---|---|---|
  | `CP001` | SQL built by joining strings, given to `FromSqlRaw`, `ExecuteSqlRaw`, `SqlQueryRaw`, `new SqlCommand` or `CommandText` | High |
  | `CP002` | `BinaryFormatter`, `LosFormatter`, `NetDataContractSerializer`, `ObjectStateFormatter`, and Newtonsoft.Json's `TypeNameHandling` other than `None` | High |
  | `CP003` | A certificate callback that accepts every certificate | High |
  | `CP004` | MD5, DES and RC2; SHA1 and TripleDES | Medium |
  | `CP005` | `AllowAnyOrigin()`, and `SetIsOriginAllowed` that allows every origin | Medium |
  | `CP006` | A `catch` block with no statements and no comment | Low |

- **A second scan** of the same folder updates the findings already stored instead of adding them again: one no longer found is marked `Resolved`, and one found again is reopened ([ADR-024](docs/adr/ADR-024-fingerprint-per-scanner-without-line-numbers.md)).
- **If one scanner fails**, the others carry on and the run is `PartiallyCompleted` ([ADR-025](docs/adr/ADR-025-auto-resolve-only-for-scanners-that-completed.md)).
- **Skipped:** `.git`, `bin`, `obj`, `node_modules` and similar folders, files over 1 MB, binary files, and any folder with a `.reposcanner-exclude` file, which keeps RepoScanner's own fake test data out of a scan of this repository.

## Scan from the queue locally

Without `--path`, the scanner does what it does in Azure: it takes scan requests from its queue one at a time, clones each repository's latest commit into a new folder in `%TEMP%\reposcanner`, scans it, saves the findings, deletes the message, and exits when the queue is empty ([Issue 7 design](docs/design/2026-09-29-queue-consumer-and-execution-loop.md)). Locally the queue is in [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite), the local storage emulator. It also needs the database from steps 2 and 3 of [Quick start](#quick-start), and the Azure CLI, for `scripts/enqueue-local.ps1`.

### One-off setup

1. Start Azurite. `--location` keeps the queues and messages between restarts:

   ```bash
   azurite --location c:\azurite_data
   ```

2. Create a personal access token in the Azure DevOps organisation with the scope **Code: Read** only and a short expiry, and save it as a user environment variable, never in an appsettings file. Then open a new terminal:

   ```bash
   setx Scanner__AzureDevOps__Pat "<the token>"
   ```

The organisation, `https://dev.azure.com/BlacklightInternalsMo`, is in `appsettings.Development.json`. To use your own, set `Scanner__AzureDevOps__OrganizationUrl`, and give `enqueue-local.ps1` your own `-ProjectName` and `-RepositoryName`. The scanner never creates queues; the script below creates the four it needs the first time (see [The storage queues](#the-storage-queues)).

### Add a scan request and run it

```bash
.\scripts\enqueue-local.ps1 -RepositoryName victim-repo
```

```bash
dotnet run --project src/RepoScanner.Scanner
```

`-Queue scan-ondemand` puts the request on the on-demand queue, which the scanner reads only with `Scanner__Queue__Name` set to `scan-ondemand`, `-ProjectName` names another project, and `-Malformed` sends a message the scanner cannot read, to try the poison queue. The message format is in [docs/contracts/scan-request.example.json](docs/contracts/scan-request.example.json).

- Each message is deleted once its scan run is saved, and the last line counts what the run did, such as `1 scanned, 0 failed, 0 skipped, 0 already done, 0 poisoned`.
- A failed scan is saved as `Failed`, and its message is tried again after a minute locally (65 in Azure). On its 4th pick-up it is moved to the poison queue.
- A rejected PAT stops the run with exit code 1, since every other repository would fail the same way.
- A request for a repository another run is scanning, or one already scanned since it was queued, is deleted without a scan ([ADR-027](docs/adr/ADR-027-skip-a-repository-being-scanned-take-over-an-abandoned-run.md)).

## Run in a container

The image is what Azure runs ([Issue 9 design](docs/design/2026-10-01-containerisation-and-local-docker-run.md)). The container reaches Azurite and SQL Server on your machine through `host.docker.internal`. It needs Docker Desktop with Linux containers, Azurite running, and the SQL login from [For the scanner container](#for-the-scanner-container).

1. Copy `.env.example` to `.env`, which git ignores, and replace each `<...>`: Azurite's [well-known account key](https://learn.microsoft.com/azure/storage/common/storage-connect-azurite#use-a-well-known-storage-account-and-key), the PAT, and the `repo_scanner_local` password. One `NAME=value` per line, with no quotes. The PAT is then in two places, your user environment variable and `.env`, so a renewed PAT goes in both.
2. Build and run it:

   ```bash
   docker build -t reposcanner:v1 .
   ```

   ```bash
   docker run --rm --env-file .env reposcanner:v1
   ```

The container takes every message on the queue, then stops, with the scanner's exit code. `.\scripts\test-container.ps1` checks the image, its connections and a real scan end to end, and exits 0 when every check passes.

## Deployment

The scanner and the dashboard are deployed to the dev environment, the resource group `RepoAnalysis-dev` in UK West, by this repository's pipeline, [azure-pipelines.yml](azure-pipelines.yml) ([ADR-030](docs/adr/ADR-030-deploy-to-a-dev-environment-through-azure-pipelines.md)). They were first deployed in Issue 12. The enqueuer has its own pipeline in [its own repository](https://github.com/messat/Enqueuer). Every setting, and the reason for it, is in the [pipelines design](docs/design/2026-10-19-build-and-deployment-pipelines.md).

A merge into `develop`, here or in the [Dashboard repository](https://github.com/messat/Dashboard), runs:

1. **Build:** both apps are built and tested on a Microsoft-hosted Linux agent, each with its 80% line coverage gate, and the migration script is written.
2. **Image:** the scanner's image is pushed to `enqreposcannerdev`, tagged with the build ID, never `latest` ([ADR-005](docs/adr/ADR-005-immutable-image-tags.md)).
3. **Migrate:** the migration script is applied to Azure SQL. If it fails, nothing is deployed.
4. **Deploy the scanner:** `deploy/Deploy-ScannerJob.ps1` creates or updates both scanner jobs and puts every setting back.
5. **Deploy the dashboard:** `deploy/Deploy-Dashboard.ps1` checks Easy Auth is on, puts the web app's settings back and deploys the app.

A change only to docs runs nothing, and nothing runs on a pull request: the build validation policies the pipeline's comments describe were never added in Azure DevOps. The pipeline signs in through the service connection `sc-reposcanner-dev` as `id-pipeline`, so Azure DevOps holds no secret. To roll back, run the deploy stages of an earlier run again.

### The storage queues

The two lanes' queues and their poison queues (see [How it works](#how-it-works)) are in the storage account `strreposcannerdev`, created by hand like the rest of the dev environment. Neither the pipeline nor the scanner creates queues: the scanner stops with exit code 2 if one is missing. To create them, signed in with a role that may create queues, such as Storage Queue Data Contributor:

```powershell
foreach ($q in 'scan-nightly', 'scan-ondemand', 'scan-nightly-poison', 'scan-ondemand-poison') { az storage queue create --account-name strreposcannerdev --name $q --auth-mode login }
```

The apps sign in to the queues with their managed identities, never an account key. Each role is given on one queue, not the whole storage account ([ADR-014](docs/adr/ADR-014-two-runtime-identities.md)). Each role's full name starts `Storage Queue Data`:

| Queue | `id-scanner` (the enqueuer and both scanner jobs) | `id-dashboard` |
|---|---|---|
| `scan-nightly` | Message Sender, Message Processor, Reader | None |
| `scan-ondemand` | Message Processor, Reader | Message Sender |
| `scan-nightly-poison` | Message Sender | None |
| `scan-ondemand-poison` | Message Sender | None |

Message Sender adds messages, Message Processor takes and deletes them, and Reader lets a job's scale rule see how many are waiting.

### The scanner's jobs

`job-scanner-nightly-dev` and `job-scanner-ondemand-dev` run in the Container Apps environment `code-reposcanner-dev` as `id-scanner`, which also pulls their image and reads the PAT from Key Vault. Each is started by a message on its queue, checked every 30 seconds, runs at most one execution at a time with 1 vCPU and 2 GiB, and stops after 3,600 seconds. A failed message is retried by the queue, not the job. The PAT is the secret `azure-devops-pat` in `kv-reposcanner-dev`, referenced without a version, so a renewed PAT added there as a new version is picked up without a deployment.

To start one execution by hand:

```bash
az containerapp job start --name job-scanner-ondemand-dev --resource-group RepoAnalysis-dev
```

### The dashboard

The web app `app-reposcanner-dashboard-dev` runs on a Linux App Service plan as `id-dashboard` ([ADR-003](docs/adr/ADR-003-app-service-linux-for-the-blazor-dashboard.md)). The pipeline deploys it after the scanner, so the migration it needs is always there first, and puts its settings back on every run, so a change made in the portal does not last.

### Easy Auth (once, by hand)

Easy Auth signs in anyone in the organisation's Entra tenant, using `id-dashboard` as a federated credential, so there is no client secret ([ADR-007](docs/adr/ADR-007-managed-identity-throughout.md)). Turning it on creates an app registration, which the pipeline cannot do, so it is done once, before the first deployment:

1. In the web app, **Authentication**, **Add identity provider**, **Microsoft**: a new app registration, current tenant only, requiring authentication.
2. In that app registration, **Certificates & secrets**, **Federated credentials**: add the managed identity `id-dashboard`.
3. In the web app, add the setting `OVERRIDE_USE_MI_FIC_ASSERTION_CLIENTID` with `id-dashboard`'s client ID, and set it as the Microsoft provider's **Client secret setting name**.
4. Once a sign-in works, delete `MICROSOFT_PROVIDER_AUTHENTICATION_SECRET` and the client secret in the app registration.

## Logs

The scanner writes its log to the console: readable text with `dotnet run`, and one JSON object per line everywhere else, the container and Azure included, so Log Analytics can search any field ([ADR-028](docs/adr/ADR-028-json-log-lines-on-stdout-outside-development.md)). For each repository it logs the message it took, the clone, a line per scanner, a line per new, reopened or resolved finding, and one summary line last, such as `Scan run 7 Completed (Nightly) for Kudos Wall/victim-repo ... 14 found, 0 new, ...`. Every one of these lines carries the request's `CorrelationId`, `ProjectName` and `RepositoryName`, and the correlation ID is also saved as `ScanRuns.CorrelationId`.

### Searching in Log Analytics

Container Apps keeps each line in the `Log` column of `ContainerAppConsoleLogs` as text, so a search first unpacks it with `parse_json`.

One scan, every line, with the ID from the enqueuer's `Queued` line or a scan's summary line:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e.CorrelationId) == "<id>"
| project Time = todatetime(e["@t"]), Level = coalesce(tostring(e["@l"]), "Information"), Message = tostring(e["@m"])
| order by Time asc
```

Scans that did not complete, in the last day:

```kusto
ContainerAppConsoleLogs
| where TimeGenerated > ago(1d)
| extend e = parse_json(Log)
| where isnotempty(tostring(e.ScanRunStatus)) and tostring(e.ScanRunStatus) != "Completed"
| project TimeGenerated, Repository = tostring(e.RepositoryName), Status = tostring(e.ScanRunStatus), Error = tostring(e.ErrorMessage), CorrelationId = tostring(e.CorrelationId)
```

### Alerts

There are no alert rules: the two planned in Issue 12 were never created. These two searches find what they would have, and tests fail if a line they rely on changes.

A message moved to a poison queue:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e["@l"]) == "Warning" and isnotempty(tostring(e.PoisonQueueName))
| project TimeGenerated, ContainerGroupName, Message = tostring(e["@m"])
```

A rejected PAT, which stops the run. The enqueuer logs the same first words, so this finds both apps:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e["@l"]) == "Fatal" and tostring(e["@m"]) startswith "Azure DevOps refused the token"
| project TimeGenerated, ContainerGroupName, Message = tostring(e["@m"])
```

## Known limitations

- **Only the latest commit of the default branch is scanned.** A secret committed and later removed stays in history and is not found, and other branches are not scanned ([ADR-016](docs/adr/ADR-016-shallow-single-branch-clone-with-the-credential-in-a-header.md)).
- **The package scanner checks only the packages the project files list directly.** A vulnerable package brought in by another package is not reported, as that needs a `dotnet restore`, which the scanner does not run.
- **The code-pattern scanner looks at the shape of the code, not what it means.** A pattern behind a variable or a helper method is missed, and a class of the repository's own called `MD5` is treated like the real one.
- The PAT acts as the person who created it, sees only their repositories, and expires, so it needs renewing. One organisation per scanner deployment.
- A scan that crashes in Azure is tried again only when its message reappears, about an hour later.
- There are no alert rules, so a poisoned message or a rejected PAT is noticed only by running the searches in [Alerts](#alerts).
- Nothing runs the tests on a pull request.
- There is one environment, dev. The storage account still allows its access keys, though no app uses them.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, or nothing to do. Also a run in which some scanners or some repositories failed: each is saved and logged |
| `1` | An unexpected failure, a queue or database that cannot be reached, a rejected PAT, or the run being stopped |
| `2` | Invalid configuration, a `--path` that is not an existing folder, or a missing queue |

## Conventions

The reasons behind the design are recorded as [architecture decision records](docs/adr/README.md).

- Work happens on `feature/<work-item-id>-<short-name>` branches created from `develop`.
- `develop` and `main` only change through pull requests.
- Implicit usings are off: every file lists its own `using` directives.
- No top-level statements: the entry point is `Program.Main`.
