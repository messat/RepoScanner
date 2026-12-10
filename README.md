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

The rest of this README covers each part in full: [Scan a local folder](#scan-a-local-folder) explains the scanners and the rules, and [Database and migrations](#database-and-migrations) the database.

Beyond this, two things need more than your own machine:

- **Scanning from the queue**, as in Azure, also needs Azurite and an Azure DevOps organisation with a PAT that can read its code: see [Scan from the queue locally](#scan-from-the-queue-locally). The settings name `BlacklightInternalsMo`, the organisation the scanner was built for. To use your own, set the `Scanner__AzureDevOps__OrganizationUrl` user environment variable, which wins over `appsettings.Development.json`, and give `enqueue-local.ps1` your own project and repository names.
- **Deploying** needs an Azure subscription with the resources in [Deployment](#deployment).

## Project structure

```text
RepoScanner/
|-- RepoScanner.sln
|-- global.json                pins the .NET SDK version
|-- Directory.Build.props      build settings shared by every project
|-- Directory.Packages.props   every NuGet package version, set once (Central Package Management)
|-- .editorconfig              code style rules, enforced during build
|-- .config/                   dotnet-tools.json, which pins the dotnet ef tool version
|-- Dockerfile                 the scanner image: built with the .NET SDK, shipped on the .NET runtime with git
|-- .dockerignore              what the image build may read: only the build files and src/
|-- .env.example               the container's settings, copied to the git-ignored .env and filled in
|-- azure-pipelines.yml        builds and tests both apps, pushes the image, migrates, deploys both
|-- deploy/                    Deploy-ScannerJob.ps1 and Deploy-Dashboard.ps1, run by the pipeline
|-- scripts/
|   |-- enqueue-local.ps1      puts a scan request on a queue in local Azurite
|   `-- test-container.ps1     checks the scanner image, its connections and a real scan end to end
|-- docs/
|   |-- adr/                   decision records (index in docs/adr/README.md)
|   |-- design/                one design per Issue
|   |-- contracts/             the scan request example the enqueuer and the scanner both test against
|   `-- images/                diagrams used in the documentation
|-- src/
|   |-- RepoScanner.Core/      domain types and contracts shared by every project (no dependencies)
|   |-- RepoScanner.Data/      EF Core database access and migrations, shared with the dashboard
|   `-- RepoScanner.Scanner/   the console app
|       |-- Queue/             reads scan requests from the queue, and moves bad ones to the poison queue
|       |-- Sources/           clones each repository into its own folder, and deletes it after
|       |-- Git/               runs git
|       |-- Files/             walks a folder's files, with the skip rules
|       |-- Secrets/           the secret scanner and its rules
|       |-- Packages/          the package scanner and its nuget.org client
|       |-- CodePatterns/      the code-pattern scanner and its rules
|       |-- Reconciliation/    matches findings to the ones already stored, by fingerprint
|       |-- Local/             the --path mode
|       |-- Configuration/     settings, checked when the app starts
|       |-- Logging/           text or JSON log lines, and each scan's log scope
|       |-- ScanOrchestrator.cs      one execution, message by message
|       |-- RepositoryScanRunner.cs  one repository: every scanner, then the findings saved
|       `-- Program.cs         host, start-up checks and exit codes
`-- tests/
    |-- RepoScanner.Core.Tests/     NUnit tests for Core
    |-- RepoScanner.Data.Tests/     NUnit tests for Data
    |-- RepoScanner.Scanner.Tests/  NUnit tests for Scanner
    `-- fixtures/              pretend repositories for the scanners' tests: every secret in them is fake, every package old and every insecure pattern there on purpose
```

## Project dependencies

```
RepoScanner.Scanner ──► RepoScanner.Data ──► RepoScanner.Core
         │                                          ▲
         └──────────────────────────────────────────┘
```

- **Core** depends on nothing, so it can be used by any project (including the dashboard) without pulling in databases, Azure or Roslyn.
- **Data** uses Core's types to store them in SQL.
- **Scanner** uses both.
- References only point towards Core. A reference the other way creates a loop, which the build rejects (`MSB4006: circular dependency`).

## Prerequisites

- .NET 10 SDK (the version is pinned in `global.json`)
- Git 2.31 or later on PATH: queue mode runs it to clone, and gives it the PAT through `GIT_CONFIG_COUNT`. The tests run it too, against repositories on disk, with no network
- SQL Server installed on your machine (Express, Developer or a full edition), reached with Windows authentication. Only needed to create and use the local database; the tests do not need it
- SQL Server Management Studio (optional), to look at the tables
- To scan from the queue locally: [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite), the local storage emulator, installed with npm; the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), for `scripts/enqueue-local.ps1`; and Azure Storage Explorer (optional), to look at the queues
- To run in a container: [Docker Desktop](https://www.docker.com/products/docker-desktop/), with Linux containers, to build and run the scanner image; and [sqlcmd](https://learn.microsoft.com/sql/tools/sqlcmd/sqlcmd-utility), the SQL Server command-line tool, which SQL Server's installer usually adds, for `scripts/test-container.ps1` and to check the container's login

## Build and run

```bash
dotnet build RepoScanner.sln
```

```bash
dotnet test RepoScanner.sln
```

To run the scanner, start with `--path`, as in [Quick start](#quick-start). On its own, `dotnet run` reads its queue, as the scanner does in Azure, so it first needs Azurite, the queues and a PAT: see [Scan from the queue locally](#scan-from-the-queue-locally). Without a PAT it stops at once with exit code 2, naming the missing setting; with one but no Azurite, it cannot reach the queue and exits 1.

`dotnet test` also measures line coverage (coverlet) and fails if Core or Scanner drop below 80%. Data's coverage is reported but not enforced, and leaves out the generated `Migrations/` code. Reports are written to `tests/<project>/TestResults/coverage/coverage.cobertura.xml` (git-ignored).

The tests need no database server: the Data tests use a new in-memory SQLite database for each test.

A few tests are skipped on Windows unless Developer Mode is on, because they create shortcut-like links to other files and folders, which Windows only allows then. The pipeline runs the same tests on Linux after every merge into `develop`, and stops before building the image if they fail (see [Deployment](#deployment)). Nothing runs them on a pull request, so run them before completing one.

The coverage table per project is hidden by the .NET terminal logger in an interactive terminal. To see it, and each test by name:

```bash
dotnet test --tl:off --logger "console;verbosity=normal"
```

## Configuration

Settings are read from `appsettings.json`, then `appsettings.{Environment}.json`, then environment variables, then command-line arguments. Later sources win. `dotnet run` uses the `Development` environment (`Properties/launchSettings.json`), which points at local Azurite.

The app checks its settings when it starts and refuses to run if any are missing or invalid.

| Setting | Required | Default | Notes |
|---|---|---|---|
| `Scanner:Queue:Name` | Yes | | Exactly `scan-nightly` or `scan-ondemand`: the queue is what says whether a scan is nightly or on demand ([Issue 7 design](docs/design/2026-09-29-queue-consumer-and-execution-loop.md)) |
| `Scanner:Queue:ConnectionString` | One of these two | | Local only: `UseDevelopmentStorage=true` (Azurite) |
| `Scanner:Queue:ServiceUri` | One of these two | | Azure only, used with managed identity |
| `Scanner:Queue:PoisonQueueName` | | `<Name>-poison` | Where failing messages are moved. One per lane, e.g. `scan-nightly-poison` (ADR-013) |
| `Scanner:Queue:MaxDequeueCount` | | `3` | Attempts before a message is moved to the poison queue (ADR-013) |
| `Scanner:Queue:PoisonMessageTimeToLiveDays` | | `30` | How long a poisoned message is kept, 1 to 365 days. Azure's own default is 7 |
| `Scanner:Execution:MaxRunDurationMinutes` | | `50` | One run's time budget. No repository is started unless `ScanTimeoutPerRepoMinutes` still fits in what is left, so the run stops before the job's 60-minute limit |
| `Scanner:Execution:ScanTimeoutPerRepoMinutes` | | `15` | One repository's scan is stopped, and its run marked `Failed`, after this long. Plus 5 minutes, a `Running` scan run counts as abandoned ([ADR-027](docs/adr/ADR-027-skip-a-repository-being-scanned-take-over-an-abandoned-run.md)) |
| `Scanner:Execution:VisibilityTimeoutMinutes` | | `65`, and `1` in `Development` | How long a taken message is hidden from other runs. In Azure, the job's 60-minute limit plus 5 (ADR-013); 1 minute locally, so a retry can be watched |
| `Scanner:AzureDevOps:OrganizationUrl` | Yes, in queue mode | `https://dev.azure.com/BlacklightInternalsMo` in `Development` | The organisation repositories are cloned from: an `https` URL with no user name in it, one per scanner deployment ([Issue 8 design](docs/design/2026-10-01-repository-acquisition.md)) |
| `Scanner:AzureDevOps:Pat` | Yes, in queue mode | | A personal access token with Code (Read) only, shared with the enqueuer. Locally, the `Scanner__AzureDevOps__Pat` user environment variable; in Azure, a Key Vault secret reference. Never in an appsettings file (ADR-007) |
| `Scanner:AzureDevOps:CloneTimeoutMinutes` | | `8` | A clone still going after this long is stopped and its scan run marked `Failed` (ADR-016). `ScanTimeoutPerRepoMinutes` still covers the clone and the scan together |
| `Scanner:Database:ConnectionString` | Yes | | The findings database. Locally, the `Scanner__Database__ConnectionString` user environment variable (see [Database and migrations](#database-and-migrations)); never in an appsettings file (ADR-007) |
| `Scanner:Logging:Format` | | `Text` in `Development`, `Json` elsewhere | `Text` or `Json`, in any case: one JSON object per line for Log Analytics, or readable text ([ADR-028](docs/adr/ADR-028-json-log-lines-on-stdout-outside-development.md)) |

With `--path`, only the database setting is needed: the queue, execution and Azure DevOps settings are for queue mode.

As environment variables, `:` becomes `__`, for example:

```powershell
$env:Scanner__Queue__Name = "scan-ondemand"
```

The scanner and the `dotnet ef` tool read the same database connection string: see [Database and migrations](#database-and-migrations).

## Database and migrations

The findings are stored in a SQL Server database called `RepoScanner`: locally, on the SQL Server installed on your machine (not in Docker, [ADR-017](docs/adr/ADR-017-everything-runs-locally-before-azure.md)); in Azure, on Azure SQL Database ([ADR-015](docs/adr/ADR-015-azure-sql-basic-in-uk-west.md)). Both use the same EF Core SQL Server provider, so only the connection string differs. The tables and the reasons for them are in the [Issue 2 design](docs/design/2026-09-24-data-model-and-persistence.md).

### One-off setup

1. Install the pinned `dotnet ef` tool (from `.config/dotnet-tools.json`):

   ```bash
   dotnet tool restore
   ```

2. Save the connection string as a Windows user environment variable. It uses Windows authentication, so it holds no password, and it is never stored in the repository:

   ```bash
   setx Scanner__Database__ConnectionString "Server=.\SQLEXPRESS;Database=RepoScanner;Trusted_Connection=True;TrustServerCertificate=True"
   ```

   Change `.\SQLEXPRESS` if your SQL Server has another name (the name at the top of SSMS Object Explorer; `.` means this computer). `TrustServerCertificate=True` accepts the self-signed certificate of a local SQL Server and is for local use only.

3. Open a new terminal (and restart Visual Studio): programs that were already running do not see a new environment variable.

### Create or update the database

```bash
dotnet ef database update --project src/RepoScanner.Data --startup-project src/RepoScanner.Data
```

The first run creates the `RepoScanner` database and its tables; later runs apply any new migrations. Do not create the database by hand: building it from the migrations alone is how we know a fresh database can always be stood up.

### For the scanner container

Only needed to [run in a container](#run-in-a-container). A Linux container cannot use Windows authentication, so the container signs in with a SQL login of its own, `repo_scanner_local`. It holds db_datareader and db_datawriter only, the same rights as the scanner in Azure ([ADR-008](docs/adr/ADR-008-two-privilege-levels.md)), so it can read and write rows but not change tables; `dotnet ef` keeps using Windows authentication. Once, after the database exists:

1. **TCP/IP on port 1433.** In SQL Server Configuration Manager, SQL Server Network Configuration, Protocols for SQLEXPRESS: set TCP/IP to Enabled. In its properties, IP Addresses tab, under IPAll: TCP Dynamic Ports empty and TCP Port `1433`. Restart the SQL Server (SQLEXPRESS) service. The container connects by port, as `host.docker.internal,1433`, since an instance name such as `.\SQLEXPRESS` only works on this machine.
2. **SQL Server and Windows Authentication mode.** In SSMS, right-click the server, Properties, Security. Restart the service if you changed it. Leave the `sa` login disabled.
3. **A password.** Letters and digits only, since `;`, `=` or a quote would break the connection string. This makes a 64-character one and copies it to the clipboard without showing it:

   ```powershell
   ([guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N').ToUpper()) | Set-Clipboard
   ```

4. **The login.** In SSMS, a new query: paste this, replace `<password>` with the clipboard, run it, then close the tab without saving, so the password is not left in a file:

   ```sql
   CREATE LOGIN repo_scanner_local
       WITH PASSWORD = N'<password>',
            DEFAULT_DATABASE = RepoScanner,
            CHECK_POLICY = ON;
   GO
   USE RepoScanner;
   GO
   CREATE USER repo_scanner_local FOR LOGIN repo_scanner_local;
   ALTER ROLE db_datareader ADD MEMBER repo_scanner_local;
   ALTER ROLE db_datawriter ADD MEMBER repo_scanner_local;
   ```

5. **The password goes only in `.env`**, after `Password=` in `Scanner__Database__ConnectionString` (see [Run in a container](#run-in-a-container)). Never in the repository.
6. **Check it.** The first asks for the password and shows `repo_scanner_local   RepoScanner`; the second is refused with `CREATE TABLE permission denied`:

   ```powershell
   sqlcmd -S localhost,1433 -U repo_scanner_local -d RepoScanner -C -Q "SELECT SUSER_NAME(), DB_NAME()"
   ```

   ```powershell
   sqlcmd -S localhost,1433 -U repo_scanner_local -d RepoScanner -C -Q "CREATE TABLE dbo.ShouldFail (Id int)"
   ```

No Windows Firewall rule is needed: Docker Desktop passes `host.docker.internal` to this machine's own 127.0.0.1. To start again, for a new password, remove the login first, then repeat steps 3 to 6:

```sql
USE RepoScanner;
DROP USER repo_scanner_local;
DROP LOGIN repo_scanner_local;
```

### Change the model

After changing an entity in Core or a configuration in `src/RepoScanner.Data/Configurations/`, add a migration, read the generated file, then apply it:

```bash
dotnet ef migrations add <DescriptiveName> --project src/RepoScanner.Data --startup-project src/RepoScanner.Data
```

A change that removes or renames something follows expand/contract across releases (add the new, move the code over, remove the old later), never in one deployment ([ADR-006](docs/adr/ADR-006-migrations-applied-by-the-pipeline.md)).

### Who applies migrations

- **Locally:** you, with `dotnet ef database update` as above.
- **Azure:** only the pipeline's Migrate stage, as `id-pipeline`. Its Build stage writes an idempotent script with `dotnet ef migrations script --idempotent`, and Migrate applies it before either app is deployed; if it fails, nothing is deployed ([ADR-006](docs/adr/ADR-006-migrations-applied-by-the-pipeline.md), [ADR-030](docs/adr/ADR-030-deploy-to-a-dev-environment-through-azure-pipelines.md)).
- **Never the scanner:** it has no rights to change the schema ([ADR-008](docs/adr/ADR-008-two-privilege-levels.md)), so it never calls `Migrate()` or `EnsureCreated()`.

If `dotnet ef` says `Scanner__Database__ConnectionString` is not set, repeat step 2 of the setup and open a new terminal.

### Database users in Azure

The Azure SQL database, `RepoScanner` on `sql-reposcanner-dev`, has three users, added by hand by the server's Entra admin. No pipeline creates a user or grants a role ([ADR-030](docs/adr/ADR-030-deploy-to-a-dev-environment-through-azure-pipelines.md)). Each is created by its identity's object ID, because a spike-era `id-scanner` shares the name in Entra ID.

| User | Roles and permissions | Why |
|---|---|---|
| `id-scanner` | db_datareader, db_datawriter | Reads and writes data, never the schema ([ADR-008](docs/adr/ADR-008-two-privilege-levels.md)) |
| `id-dashboard` | db_datareader, db_datawriter | The same; it writes for triage |
| `id-pipeline` | db_ddladmin, db_datareader, db_datawriter, REFERENCES on `dbo` | Applies the migrations; REFERENCES lets it create foreign keys |

The script, run in the database from the portal's Query editor, signed in with Entra:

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

To see who has what, the users with their roles, then their other permissions:

```sql
SELECT u.name AS [user], u.type_desc, r.name AS [role]
FROM sys.database_principals AS u
LEFT JOIN sys.database_role_members AS m ON m.member_principal_id = u.principal_id
LEFT JOIN sys.database_principals AS r ON r.principal_id = m.role_principal_id
WHERE u.type IN ('E', 'X')
ORDER BY u.name, r.name;

SELECT USER_NAME(p.grantee_principal_id) AS [user], p.permission_name, p.class_desc
FROM sys.database_permissions AS p
WHERE p.grantee_principal_id IN (SELECT principal_id FROM sys.database_principals WHERE type IN ('E', 'X'));
```

To rebuild the database, as on 2026-10-19:

1. Delete it, then create it again, empty, with the same settings:

   ```bash
   az sql db delete --resource-group RepoAnalysis-dev --server sql-reposcanner-dev --name RepoScanner --yes
   ```

   ```bash
   az sql db create --resource-group RepoAnalysis-dev --server sql-reposcanner-dev --name RepoScanner --service-objective Basic --backup-storage-redundancy Local
   ```

2. Run the script above in the new database.
3. Run the pipeline. Its Migrate stage builds every table.

A deleted database can be restored from the server's Deleted databases page for 7 days.

## Scan a local folder

The scanner can scan a folder on your machine instead of reading the queue. It runs the secret scanner, then the package scanner, then the code-pattern scanner, and saves the findings to the database in `Scanner:Database:ConnectionString`:

```bash
dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/secrets-repo
```

```bash
dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/packages-repo
```

```bash
dotnet run --project src/RepoScanner.Scanner -- --path tests/fixtures/patterns-repo
```

To see the findings, use the query in step 5 of [Quick start](#quick-start).

- The folder is saved in `Repositories` with the project name `Local`, and each scan as a row in `ScanRuns`, with one `ScannerResults` row per scanner.
- Each secret finding has a masked preview and a SHA-256 hash of the secret. The secret itself is never saved or logged ([ADR-023](docs/adr/ADR-023-secret-hash-is-an-unsalted-sha-256.md)).
- The package scanner reads the `.csproj` and `Directory.Packages.props` files, and reports each package version with a known vulnerability as a `PKG001` finding, with the advisory's severity and link. A floating version such as `12.0.*` is checked at the version a build would get. A version set centrally is reported once, on its `Directory.Packages.props` line ([Issue 5 design](docs/design/2026-09-27-nuget-vulnerability-scanner.md)).
- It also reports each version nuget.org marks deprecated, whose author has stopped maintaining it, as a `PKG002` finding: High for critical bugs, Low for legacy or other reasons, with the package nuget.org suggests instead, if any, and the version's nuget.org page as its link.
- The package scanner needs internet access to `api.nuget.org`: it downloads nuget.org's list of known vulnerabilities, and each package's metadata, once per run, and keeps them in memory only ([ADR-026](docs/adr/ADR-026-package-vulnerabilities-from-nuget-org-without-a-restore.md)). Nothing is written to the scanned folder.
- Running the same folder again updates the findings already stored rather than adding them twice: each keeps its row, with its line and last-seen time updated. A finding no longer found is marked `Resolved`, one found again after that is reopened, and a suppressed one stays suppressed until its date passes. Each change is recorded in `FindingEvents`, and the counts in the run's `ScanRuns` row ([Issue 4 design](docs/design/2026-09-27-findings-reconciliation.md)).
- The code-pattern scanner reads each `.cs` file with Roslyn, the C# compiler's parser, and reports six insecure patterns. Each finding's message says what to do instead and ends with the Microsoft guidance it follows ([ADR-018](docs/adr/ADR-018-code-pattern-rules-from-a-roslyn-syntax-walker-justified-by-analyser-ids.md), [Issue 6 design](docs/design/2026-09-28-code-pattern-scanner.md)):

  | Rule | Reports | Severity | Reference |
  |---|---|---|---|
  | `CP001` | SQL built by joining strings, given to `FromSqlRaw`, `ExecuteSqlRaw`, `SqlQueryRaw`, `new SqlCommand` or `CommandText` | High | CA2100 |
  | `CP002` | `BinaryFormatter`, `LosFormatter`, `NetDataContractSerializer`, `ObjectStateFormatter`, and Newtonsoft.Json's `TypeNameHandling` other than `None` | High | CA2300, CA2305, CA2310, CA2315, CA2326 |
  | `CP003` | A certificate callback that accepts every certificate, and `DangerousAcceptAnyServerCertificateValidator` | High | CA5359 |
  | `CP004` | MD5, DES and RC2; SHA1 and TripleDES | Medium | CA5351; CA5350 |
  | `CP005` | `AllowAnyOrigin()`, and `SetIsOriginAllowed` with a check that allows every origin | Medium | Enable CORS page |
  | `CP006` | A `catch` block with no statements and no comment | Low | related to CA1031 |

- A code-pattern finding keeps its identity when code above it moves or the file is reformatted: its fingerprint comes from its class, method and code, not its line ([ADR-024](docs/adr/ADR-024-fingerprint-per-scanner-without-line-numbers.md)). The two empty catches in two methods of one file are two findings.
- If one scanner fails, for example the package scanner because nuget.org cannot be reached, the other scanners carry on and their findings are saved. The run is then `PartiallyCompleted`: `ScanRuns.ErrorMessage` names the scanner that failed and why, and its `ScannerResults` row is `Failed`. A scanner that failed never resolves its own findings, so they keep their last status until it runs again ([ADR-025](docs/adr/ADR-025-auto-resolve-only-for-scanners-that-completed.md)). If every scanner fails, the run is `Failed`.
- Folders named `.git`, `bin`, `obj`, `node_modules`, `packages`, `.vs` and `TestResults`, files over 1 MB, binary files, shortcut-like links to other files or folders, and files that cannot be opened are skipped.
- So is any folder below the scanned one that contains a `.reposcanner-exclude` file. RepoScanner's own test data has one, so its fake secrets and old packages are not reported when this repository is scanned.
- `tests/fixtures/secrets-repo`, `tests/fixtures/packages-repo` and `tests/fixtures/patterns-repo` are pretend repositories, for trying the scanners out: every secret in them is fake, the packages are old versions on purpose, and the insecure code is on purpose too.

## Scan from the queue locally

Without `--path`, the scanner does what it does in Azure: it takes scan requests from its queue one at a time, scans each repository, saves the findings, deletes the message, and exits when the queue is empty ([Issue 7 design](docs/design/2026-09-29-queue-consumer-and-execution-loop.md)). Locally the queue is in Azurite, outside Docker, as the storage account is outside the Container Apps environment in Azure. Each repository's latest commit is cloned from Azure DevOps into a new folder in `%TEMP%\reposcanner`, which is deleted after the scan ([Issue 8 design](docs/design/2026-10-01-repository-acquisition.md)).

### One-off setup

1. Install and start Azurite. `--location` keeps the queues and messages between restarts:

   ```bash
   npm install -g azurite
   ```

   ```bash
   azurite --location c:\azurite_data
   ```

2. Create a personal access token in BlacklightInternalsMo, where `victim-repo` is: **User settings**, then **Personal access tokens**, then **New Token**. Choose the organisation **BlacklightInternalsMo** (not "All accessible organizations"), the scope **Code: Read** and nothing else, and a short expiry.

3. Save it as a Windows user environment variable. Never put it in an appsettings file:

   ```bash
   setx Scanner__AzureDevOps__Pat "<the token>"
   ```

4. Open a new terminal. In VS Code, restart VS Code, since its new terminals copy its own environment; or copy the saved variable into the terminal you are in, without typing the token:

   ```powershell
   $env:Scanner__AzureDevOps__Pat = [Environment]::GetEnvironmentVariable("Scanner__AzureDevOps__Pat", "User")
   ```

The organisation, `https://dev.azure.com/BlacklightInternalsMo`, is in `appsettings.Development.json`, since it is not a secret.

The scanner never creates queues: in Azure it may only use them (see [The storage queues](#the-storage-queues)). The script below creates the four it needs, `scan-nightly`, `scan-ondemand`, `scan-nightly-poison` and `scan-ondemand-poison`, the first time; or create them in Storage Explorer.
### Add a scan request

With the script, which needs the Azure CLI:

```bash
.\scripts\enqueue-local.ps1 -RepositoryName victim-repo
```

- `-Queue scan-ondemand` puts it on the on-demand queue instead, which `dotnet run` reads when `Scanner__Queue__Name` is `scan-ondemand`.
- `-Malformed` sends `{ "hello": 1 }`, to try the poison queue.
- `-ProjectName` and `-DefaultBranch` default to `Kudos Wall` and `main`, where `victim-repo` is.
- The repository's Azure DevOps ID is made from its project and name, so the same repository always lands on the same `Repositories` row. `-RepositoryId <guid>` uses another, such as the real one, as the enqueuer will send it: `az repos show --org https://dev.azure.com/BlacklightInternalsMo --project "Kudos Wall" --repository victim-repo --query id -o tsv`. A different ID is a different `Repositories` row, so the same findings then appear under both.
- `-CorrelationId <guid>` sets the message's correlation ID, which its scan run keeps; a new one by default. `test-container.ps1` uses it to find its scan run.
- If PowerShell refuses to run scripts, run it as `powershell -ExecutionPolicy Bypass -File scripts\enqueue-local.ps1 -RepositoryName victim-repo`.

Or by hand in Storage Explorer: open the queue, **Add Message**, paste the message, and untick **Encode message body in Base64**, or the scanner cannot read it:

```json
{ "schemaVersion": 1, "correlationId": "eb7ff9f4-5926-4be3-bfde-a580db4deb5d", "repositoryId": "f4f1da55-68ba-41b2-a7ac-5f6a0d1d2059", "projectName": "Kudos Wall", "repositoryName": "victim-repo", "defaultBranch": "main" }
```

| Field | Rule |
|---|---|
| `schemaVersion` | `1` |
| `correlationId` | Any GUID. Saved as `ScanRuns.CorrelationId`, to follow one request through the logs |
| `repositoryId` | The repository's Azure DevOps GUID; any GUID locally. Keep the same one for the same repository |
| `projectName`, `defaultBranch` | Not empty, and the project not `.` or `..`. The branch is `main`, not `refs/heads/main` |
| `repositoryName` | The repository to clone. No `\`, `/` or `..` |

### Run it

```bash
dotnet run --project src/RepoScanner.Scanner
```

- Each message is scanned in turn, and deleted once its scan run is saved. The last line says why the run stopped and counts what it did: `Stopped taking messages from scan-nightly: queue empty. 1 scanned, 0 failed, 0 skipped, 0 already done, 0 poisoned`.
- **Each repository is cloned** into a new folder in `%TEMP%\reposcanner`, with only its latest commit, and the folder is deleted after the scan, whether it passed or failed. The log says `Cloned Kudos Wall/victim-repo main at <commit> in <n> ms; <n> MB free on C:\, <n> before`, and the commit is saved as the scan run's `CommitSha`.
- **A failed scan** is saved as a `Failed` scan run with the reason, and its message is left. It reappears after a minute locally (65 in Azure) and is tried again the next time you run. On its 4th pick-up it is moved to the lane's poison queue. A request for a repository that does not exist shows this, with git's reason: run `.\scripts\enqueue-local.ps1 -RepositoryName ghost`, then the scanner four times, a minute apart.
- **A rejected PAT**, wrong, expired or revoked, stops the run, since every other repository would fail the same way. The scan run is `Failed` with `Azure DevOps refused the token ...`, the log ends `Azure DevOps refused the token, scanner stopped: ...`, the process exits 1, and the message is left for when the token is fixed. No sign-in window opens.
- **A clone still going after 8 minutes** is stopped, and its scan run is `Failed` with `The clone took longer than 8 minutes and was stopped (Scanner:AzureDevOps:CloneTimeoutMinutes)`.
- **A message the scanner cannot read**, such as `-Malformed`, goes straight to the poison queue, with the reason in the log, and gets no scan run.
- **A repository another run is scanning**, with a `Running` scan run 20 minutes old or less, is skipped: the message is deleted and the log says which run is scanning it. A `Running` scan run older than that was left by a run that died: it is marked `Failed` as abandoned, and the repository is scanned ([ADR-027](docs/adr/ADR-027-skip-a-repository-being-scanned-take-over-an-abandoned-run.md)).
- **A request already done**, such as one sent twice, is deleted without a scan: a `Completed` or `PartiallyCompleted` scan run of the same queue started after the message was queued. The log says `Already done` with that scan run's ID, and the last line counts it as `already done`. This is checked before the 4th pick-up, so such a message is never poisoned. A `Failed` scan run does not count, and a nightly scan never stands in for "Scan now" ([ADR-027](docs/adr/ADR-027-skip-a-repository-being-scanned-take-over-an-abandoned-run.md), amended for Issue 13).
- A message in the poison queue is kept for 30 days. To try it again, fix the cause and move it back to its queue with Storage Explorer's **Move**.
- The run stops when the queue is empty, or when less than 15 minutes is left of its 50-minute budget, leaving the rest of the messages for the next run.

## Run in a container

The image is what Azure runs ([Issue 9 design](docs/design/2026-10-01-containerisation-and-local-docker-run.md)). The container holds only the scanner: it reaches Azurite and SQL Server on this machine through `host.docker.internal`, Docker Desktop's name for the machine it runs on, as the storage account and Azure SQL Database are outside the Container Apps environment in Azure. There is no docker-compose. Nothing starts the container when a message arrives, as the job's scale rule does in Azure: you run it.

### One-off setup

1. Install Docker Desktop and start it.
2. Start Azurite as in [Scan from the queue locally](#scan-from-the-queue-locally). It needs no extra flags: Docker Desktop passes `host.docker.internal` to this machine's own 127.0.0.1, where Azurite listens.
3. Set up SQL Server for the container, as in [Database and migrations, For the scanner container](#for-the-scanner-container): TCP/IP on port 1433, mixed-mode authentication and the `repo_scanner_local` login. A Linux container cannot use Windows authentication.
4. Copy `.env.example` to `.env`, which git ignores, and replace each `<...>`. One `NAME=value` per line, with no quotes: Docker keeps quotes as part of the value.

   ```bash
   copy .env.example .env
   ```

   | Setting | Value |
   |---|---|
   | `Scanner__Queue__Name` | `scan-nightly`, or `scan-ondemand` |
   | `Scanner__Queue__ConnectionString` | Azurite's full connection string, with `QueueEndpoint=http://host.docker.internal:10001/devstoreaccount1`. Replace `<azurite-account-key>` with the well-known key in the [Azurite documentation](https://learn.microsoft.com/azure/storage/common/storage-use-azurite#well-known-storage-account-and-key). `UseDevelopmentStorage=true` does not work here: it points at 127.0.0.1, which in the container is the container itself |
   | `Scanner__AzureDevOps__OrganizationUrl` | `https://dev.azure.com/BlacklightInternalsMo` |
   | `Scanner__AzureDevOps__Pat` | The same PAT as your `Scanner__AzureDevOps__Pat` user environment variable |
   | `Scanner__Database__ConnectionString` | `Server=host.docker.internal,1433` with the `repo_scanner_local` login and its password |

**Where settings live.** `dotnet run` and `dotnet ef` read your user environment variables; the container reads only `.env`. The two cannot share one place, because the database connection string differs: Windows authentication for `dotnet ef`, which creates and changes tables, and the read-and-write-only login for the container. **The PAT is in both, so a renewed PAT goes in both.** A `.env` with an old one exits 1 with `Azure DevOps refused the token`.

### Build and run

```bash
docker build -t reposcanner:v1 .
```

```bash
docker rm reposcanner-scan
```

```bash
docker run --name reposcanner-scan --env-file .env reposcanner:v1
```

- The scanner runs as it does in Azure: the `Production` environment, as the non-root user `app`, with every setting from `.env`.
- The stopped container keeps its name and stays, so its log stays in Docker Desktop (see [Logs](#logs)). A name can only be used once, so `docker rm` removes the last run's container first; the first time, Docker says there is no such container, which is harmless.
- One container takes every message on the queue, one after another, then stops. Each `docker run` is a new container.
- Its log is JSON, as in Azure. Add `Scanner__Logging__Format=Text` to `.env` to read it as text.
- The exit code is the scanner's (see [Exit codes](#exit-codes)).
- With no Development settings, a failed scan's message reappears after 65 minutes, not 1. Add `Scanner__Execution__VisibilityTimeoutMinutes=1` to `.env` to change that.

### Check it end to end

```bash
.\scripts\test-container.ps1
```

It stops at the first check that fails, says what to start or fix, and exits 1; it exits 0 when all 13 pass:

- **`.env`:** every line is `NAME=value`, with no quotes, no space at either end of a value, no `<...>` placeholder left, a queue name of `scan-nightly` or `scan-ondemand`, and all five settings there. A problem is named by its line and setting, never its value.
- **The image:** it builds as `reposcanner:v1`, runs as a non-root user, has git 2.31 or later, no .NET SDK and no Development settings, and every base image in the Dockerfile has a tag other than `latest`.
- **The connections:** a container reaches SQL Server on `host.docker.internal:1433` and Azurite on `host.docker.internal:10001`.
- **A real scan:** it sends a request for `victim-repo`, with its own correlation ID, to the queue `.env` names, runs the container, and checks that scan run is `Completed` or `PartiallyCompleted` with a commit ID, and that the container's log is JSON, one object per line, with a summary line carrying that correlation ID. Messages already on that queue are scanned too.
- **An empty queue:** a second run exits 0 and saves no scan run.

`-RepositoryName`, `-Tag`, `-SqlServer` and `-EnvFile` change what it uses. It needs Docker Desktop, Azurite and SQL Server running, the Azure CLI (it sends the request with `enqueue-local.ps1`) and sqlcmd, and reads the scan runs with Windows authentication. If PowerShell refuses to run scripts, run it as `powershell -ExecutionPolicy Bypass -File scripts\test-container.ps1`.

### Image size and caching

Measured on 2026-10-01 with Docker Desktop 29. Content size is what a registry stores and a machine downloads; disk usage is the image unpacked.

| Image | Content size | Disk usage |
|---|---|---|
| `reposcanner:v1` | 141 MB | 543 MB |
| `mcr.microsoft.com/dotnet/runtime:10.0`, its base | 83.2 MB | 300 MB |
| `mcr.microsoft.com/dotnet/sdk:10.0`, used only to build | 351 MB | 1.3 GB |

On top of the runtime, the image adds git and its packages (79 MB unpacked) and the published scanner (106 MB unpacked, most of it Roslyn, EF Core and the Azure SDK). Shipping the runtime rather than the SDK keeps it at less than half the SDK's size.

| Build | Time |
|---|---|
| With no cache (`docker build --no-cache`) | 27 s: restoring packages 14 s and installing git 17 s, side by side, then publishing 6 s |
| After changing one `.cs` file | 13 s: only `COPY src/`, the publish and the final copy run |
| With nothing changed | 2 s |

The project files are copied and restored before the code, so the restore step stays `CACHED` until something copied before it changes: a `.csproj`, `Directory.Packages.props` (the package versions), `Directory.Build.props`, `global.json` or `.editorconfig`. A change to the code alone never re-runs it. Installing git is `CACHED` until the runtime image changes.

## Deployment

The scanner and the dashboard are deployed to the dev environment, the resource group `RepoAnalysis-dev` in UK West, by this repository's pipeline, [azure-pipelines.yml](azure-pipelines.yml) ([ADR-030](docs/adr/ADR-030-deploy-to-a-dev-environment-through-azure-pipelines.md)). They were first deployed on 2026-10-19 (Issue 12). The enqueuer has its own pipeline in [its own repository](https://github.com/messat/Enqueuer). Every setting, and the reason for it, is in the [pipelines design](docs/design/2026-10-19-build-and-deployment-pipelines.md).

What a merge into `develop`, here or in the [Dashboard repository](https://github.com/messat/Dashboard), does:

1. The pipeline checks out this repository and the Dashboard repository's `develop`.
2. **Build:** both apps are restored, built and tested on a Microsoft-hosted Linux agent, each with its 80% line coverage gate. The scanner's job also writes the migration script; the dashboard's zips the app.
3. **Image:** the scanner's image is pushed to `enqreposcannerdev` as `reposcanner:<build ID>`, never `latest` ([ADR-005](docs/adr/ADR-005-immutable-image-tags.md)).
4. **Migrate:** the migration script is applied to Azure SQL as `id-pipeline`. If it fails, nothing is deployed ([Who applies migrations](#who-applies-migrations)).
5. **Deploy the scanner:** `deploy/Deploy-ScannerJob.ps1` creates `job-scanner-nightly-dev` and `job-scanner-ondemand-dev` if they are missing, or updates them to the new image and puts every setting back.
6. **Deploy the dashboard:** `deploy/Deploy-Dashboard.ps1` checks Easy Auth is on, puts the web app's settings back, starts it if it is stopped and deploys the zip.

A change only to `docs` or to Markdown files runs nothing. The pipeline's comments describe build validation policies that would run its Build stage on a pull request into `develop` or `main`, but they were never added in Azure DevOps, so a pull request runs nothing. The pipeline signs in through the service connection `sc-reposcanner-dev` as `id-pipeline`, so Azure DevOps holds no secret ([ADR-007](docs/adr/ADR-007-managed-identity-throughout.md)).

### The storage queues

The four queues are in the storage account `strreposcannerdev`, which, like the rest of the dev environment, was created by hand with the Azure CLI before the first deployment (the [pipelines design](docs/design/2026-10-19-build-and-deployment-pipelines.md), The dev environment). Neither the pipeline nor the scanner creates queues: the scanner may only use them, and stops with exit code 2 if one is missing. Locally, Azurite stands in for the storage account, and `enqueue-local.ps1` creates the same four queues there (see [Scan from the queue locally](#scan-from-the-queue-locally)).

| Queue | Filled by | Read by |
|---|---|---|
| `scan-nightly` | The enqueuer, at 02:00 UTC | `job-scanner-nightly-dev` |
| `scan-ondemand` | The dashboard's "Scan now" | `job-scanner-ondemand-dev` |
| `scan-nightly-poison` | The nightly job, with the messages it cannot process | A person, in Storage Explorer, who fixes the cause and moves them back |
| `scan-ondemand-poison` | The on-demand job, the same | The same |

To create them in a new storage account, signed in with a role that may create queues, such as Storage Queue Data Contributor:

```powershell
foreach ($q in 'scan-nightly', 'scan-ondemand', 'scan-nightly-poison', 'scan-ondemand-poison') { az storage queue create --account-name strreposcannerdev --name $q --auth-mode login }
```

The apps sign in to the queues with their managed identities, never with an account key ([ADR-007](docs/adr/ADR-007-managed-identity-throughout.md)). Each role is given on one queue, not on the whole storage account, so each identity can do only what it needs ([ADR-014](docs/adr/ADR-014-two-runtime-identities.md)). On 2026-12-10 Azure listed these:

| Queue | `id-scanner` (the enqueuer and both scanner jobs) | `id-dashboard` |
|---|---|---|
| `scan-nightly` | Message Sender, Message Processor, Reader | None |
| `scan-ondemand` | Message Processor, Reader | Message Sender |
| `scan-nightly-poison` | Message Sender | None |
| `scan-ondemand-poison` | Message Sender | None |

Each role's full name starts `Storage Queue Data`. Message Sender adds messages; Message Processor takes and deletes them; Reader lets a job's scale rule see how many are waiting, which Message Processor does not allow. To give one, for example:

```bash
az role assignment create --assignee-object-id <identity's object ID> --assignee-principal-type ServicePrincipal --role "Storage Queue Data Message Processor" --scope "<storage account ID>/queueServices/default/queues/scan-nightly"
```

The storage account ID comes from `az storage account show --name strreposcannerdev --resource-group RepoAnalysis-dev --query id --output tsv`, and an identity's object ID from `az identity show --name id-scanner --resource-group RepoAnalysis-dev --query principalId --output tsv`.

### The scanner's jobs

Both run in the Container Apps environment `code-reposcanner-dev` as `id-scanner`, which also pulls their image and reads the PAT from Key Vault ([ADR-014](docs/adr/ADR-014-two-runtime-identities.md)).

| Setting | `job-scanner-nightly-dev` | `job-scanner-ondemand-dev` |
|---|---|---|
| Started by | A message on `scan-nightly`, read as `id-scanner` | A message on `scan-ondemand`, the same |
| Executions | At most one at a time ([ADR-012](docs/adr/ADR-012-maxexecutions-1-raised-on-evidence.md)), the queue checked every 30 seconds | The same |
| Timeout | 3,600 seconds, above the 60-minute `Scanner:Execution:MaxRunDurationMinutes` | The same |
| Retries | None: a failed message is retried by the queue, then poisoned ([ADR-013](docs/adr/ADR-013-delete-after-upsert-poison-queue-after-three-failures.md)) | The same |
| CPU and memory | 1 vCPU, 2 GiB | The same |
| `Scanner__Queue__Name` | `scan-nightly` | `scan-ondemand` |

Both also have `AZURE_CLIENT_ID` (`id-scanner`'s client ID), `Scanner__Queue__ServiceUri` (`https://strreposcannerdev.queue.core.windows.net`), `Scanner__AzureDevOps__OrganizationUrl`, `Scanner__AzureDevOps__Pat` as a Key Vault reference that names no version, so a renewed PAT is picked up without a deployment, and `Scanner__Database__ConnectionString` signing in as `id-scanner`. Every other setting keeps its Production default.

On 2026-12-10 Azure listed `job-scanner-nightly-dev`'s last 20 executions, one a night from 2026-11-21, and `job-scanner-ondemand-dev`'s two, on 2026-12-09, all `Succeeded`, on image `reposcanner:9`.

The jobs are changed only by the pipeline. To roll back, run the deploy stages of an earlier run again: each deploys its own image. The schema is not rolled back, which expand/contract allows for ([ADR-006](docs/adr/ADR-006-migrations-applied-by-the-pipeline.md)).

To start one execution by hand, for example to scan what is waiting on a queue without waiting for the next check:

```bash
az containerapp job start --name job-scanner-ondemand-dev --resource-group RepoAnalysis-dev
```

### The dashboard

The web app `app-reposcanner-dashboard-dev` runs on the App Service plan `dashboard-plan-dev` (Linux B1) as `id-dashboard` ([ADR-003](docs/adr/ADR-003-app-service-linux-for-the-blazor-dashboard.md)). The pipeline deploys it after the scanner, so the migration it needs is always there first. `deploy/Deploy-Dashboard.ps1` deploys nothing unless Easy Auth is set up as below, then puts these settings back on every run, so a change made in the portal does not last:

| Setting | Value |
|---|---|
| WebSockets, Always On, ARR affinity | On |
| HTTPS only, FTPS, minimum TLS | On, disabled, 1.2 |
| Startup command | `dotnet Dashboard.dll` |
| `AZURE_CLIENT_ID` | `id-dashboard`'s client ID |
| `Dashboard__Database__ConnectionString` | `RepoScanner` on `sql-reposcanner-dev`, signing in as `id-dashboard` |
| `Dashboard__Queue__ServiceUri` | `https://strreposcannerdev.queue.core.windows.net` |

It sets those app settings and deletes none, since Easy Auth's set-up adds its own.

### Easy Auth (once, by hand)

Turning Easy Auth on creates an app registration, which the pipeline's identity cannot do, so it is done by hand, once, before the first deployment. It signs in anyone in the Blacklight tenant, and uses `id-dashboard` as a federated credential, so there is no client secret to store or renew ([ADR-007](docs/adr/ADR-007-managed-identity-throughout.md)).

1. In the web app, **Authentication**, **Add identity provider**, **Microsoft**: create a new app registration named `app-reposcanner-dashboard-dev`, for the current tenant only, requiring authentication, with an HTTP 302 redirect for requests that are not signed in.
2. In the Entra admin centre, open that app registration, **Certificates & secrets**, **Federated credentials**, **Add credential**: the managed identity scenario, `id-dashboard`, named `id-dashboard-easy-auth`, with the issuer, subject and audience the portal fills in.
3. In the web app, **Environment variables**: add `OVERRIDE_USE_MI_FIC_ASSERTION_CLIENTID` with `id-dashboard`'s client ID.
4. In the web app, **Authentication**, edit the Microsoft provider: set **Client secret setting name** to `OVERRIDE_USE_MI_FIC_ASSERTION_CLIENTID`.
5. Once a sign-in works, delete the app setting `MICROSOFT_PROVIDER_AUTHENTICATION_SECRET` and the client secret in the app registration, then sign in again in a new private window.

## Logs

The scanner writes its log to the console. `dotnet run`, which uses `Development`, prints readable text; everywhere else, the container and Azure included, each line is one JSON object, because Container Apps sends each line to Log Analytics, which can then search any field ([ADR-028](docs/adr/ADR-028-json-log-lines-on-stdout-outside-development.md), [Issue 10 design](docs/design/2026-10-02-observability-and-run-summary.md)). `Scanner:Logging:Format` (`Text` or `Json`) overrides that.

### What one scan logs

One run takes every message on its queue, one after another, so its log holds many repositories. For each one, in order:

1. `Message ... for Kudos Wall/victim-repo, correlation ..., attempt 1`
2. `Cloned Kudos Wall/victim-repo main at <commit> in ... ms`
3. For each scanner: its own line, saying how many files it read and what it skipped, then one line in the same shape for all three, such as `Package scanner Succeeded in 812 ms: 4 findings`. A scanner that failed has a warning here, with its error.
4. One line per new, reopened and resolved finding.
5. One summary line, last: `Scan run 7 Completed (Nightly) for Kudos Wall/victim-repo at <commit> in 2748 ms: 14 found, 0 new, 0 reopened, 0 resolved, 0 suppressions expired. Scanners: {...}`. It is a warning ending `Error: ...` when the run is `PartiallyCompleted` or `Failed`, whatever made it fail.

Every one of these lines carries the message's `CorrelationId`, `ProjectName` and `RepositoryName`, so one search finds a scan's lines among the rest. The correlation ID comes from the message: the enqueuer makes one per message, the dashboard one per "Scan now", and `enqueue-local.ps1` one per request; `--path` makes its own. It is also saved as `ScanRuns.CorrelationId`. Lines logged before a message is read, or after the run stops, have none: the run's first and last lines, a message the scanner cannot read, and the start-up logger's fatal lines, such as a rejected PAT.

In JSON, `@t` is the time the line was logged, `@m` the finished message, with string values in quotes, `@l` the level (left out for Information), `@x` any exception with its stack trace, and every value in the message is also a field of its own.

### Reading a container's log locally

There is no Log Analytics on this machine. Run the container with a name, as in [Build and run](#build-and-run), then in Docker Desktop open **Containers**, the `reposcanner-scan` container, then **Logs**. Its search box finds a correlation ID; `docker logs reposcanner-scan` prints the same log.

### Searching in Log Analytics

Each line is in the `Log` column of `ContainerAppConsoleLogs` as text, so a search first unpacks it with `parse_json`. Each search here was run against the dev workspace, `log-reposcanner-dev`, on 2026-12-10, when it held the 30 days from 2026-11-11.

One scan, every line. The ID is from a local run; in Azure, use one from the enqueuer's `Queued` line or a scan's summary line. For the last nightly scan's ID it found the enqueuer's `Queued` line and 17 of the scanner's lines:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e.CorrelationId) == "77438d01-1e66-47ae-a0ed-bd5c86c6f446"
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

On 2026-12-10, run over all 30 days, it found nothing. From 2026-11-15 to 2026-12-10 the nightly job completed 130 scans, the 5 repositories of the `Kudos Wall` project every night, and the on-demand job 2, every one `Completed`. From 2026-11-11 to 2026-11-15 nothing was queued, as Azure DevOps refused the enqueuer's PAT (see [Alerts](#alerts)).

Changing the last lines gives other searches. One repository's lines in the last day: `where TimeGenerated > ago(1d) and tostring(e.RepositoryName) == "Kudos-Wall"`. Slow scans: `where toint(e.DurationMs) > 600000`. Each scanner's average time: `summarize avg(toint(e.ScannerDurationMs)) by tostring(e.ScannerType)`.

### Alerts

There are no alert rules. Issue 12 planned two, made from the searches below, checked every 15 minutes and sending an email through one action group, for the pipeline to create once `id-pipeline` had Monitoring Contributor (decision 22 of the [pipelines design](docs/design/2026-10-19-build-and-deployment-pipelines.md)). That step was never done: on 2026-12-10 `RepoAnalysis-dev` had no alert rule and no action group. The two searches still work when run by hand, and tests fail if either line they rely on changes.

A message moved to a poison queue. Only the two poison lines have `PoisonQueueName`, so the search does not depend on their wording. On 2026-12-10 it found nothing in the 30 days kept:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e["@l"]) == "Warning" and isnotempty(tostring(e.PoisonQueueName))
| project TimeGenerated, ContainerGroupName, Message = tostring(e["@m"])
```

A rejected PAT, which stops the run:

```kusto
ContainerAppConsoleLogs
| extend e = parse_json(Log)
| where tostring(e["@l"]) == "Fatal" and tostring(e["@m"]) startswith "Azure DevOps refused the token"
| project TimeGenerated, ContainerGroupName, Message = tostring(e["@m"])
```

On 2026-12-10 it found only the enqueuer's lines, from 2026-11-11 to 2026-11-15, when Azure DevOps refused the PAT the two apps share. The scanner logged none: with nothing on its queue, it never started.

## Known limitations

The queue loop:

- In Azure, a scan that crashes is tried again only when its message reappears, about 65 minutes later. For "Scan now", the dashboard shows the run as `Failed` on the next pick-up, and the user can click again.
- A skipped request is not kept. If the scan it gave way to then fails, the repository waits for the next night or another "Scan now".
- "Scan now" clicked while that repository is being scanned is skipped, even after a push the running scan may have missed. The push waits for the next scan (Issue 14).
- Two runs that check the same repository at the same instant can both scan it. Its findings are not duplicated, but there are two scan runs ([ADR-027](docs/adr/ADR-027-skip-a-repository-being-scanned-take-over-an-abandoned-run.md)).
- A message the scanner cannot read shows only in the log and the poison queue, not in the dashboard.
- A repository renamed since its message was sent is looked for under its old name, so its clone fails; the next nightly message has the new one.

Cloning:

- **Only the latest commit of the default branch is scanned.** A secret committed and later removed stays in history and is not found, and other branches are not scanned ([ADR-016](docs/adr/ADR-016-shallow-single-branch-clone-with-the-credential-in-a-header.md)).
- Files kept in Git LFS are scanned as their small pointer files: their content is never downloaded, since LFS would fetch it from whatever server the repository names, and the PAT is sent only to the organisation.
- One organisation per scanner deployment, since a PAT belongs to one.
- The PAT acts as the person who created it: it sees only their repositories, stops working if their account is removed, and expires within a year, so it needs renewing.
- While git runs, the PAT is in its process's environment, which another program running as the same user can read.
- A rejected PAT is recognised from git's English error text, so a git that prints another language or other wording gives an ordinary failed scan instead.
- If the scanner process is killed outright, its folder in `%TEMP%\reposcanner` is left behind. In Azure the replica's disk goes with it; locally it stays until you delete it.

The package scanner:

- **Checks only the packages the project files list directly.** Packages they depend on (transitive dependencies) are known only after a `dotnet restore`, which the scanner does not run ([ADR-026](docs/adr/ADR-026-package-vulnerabilities-from-nuget-org-without-a-restore.md)). A vulnerable package brought in by another package is not reported.
- Does not read `Directory.Build.props`, `Directory.Build.targets` or imported files, ignores `Condition` attributes, and skips a version written as an MSBuild property, such as `$(JsonVersion)`.
- Checks a package from a private feed only against nuget.org's advisories for a package with the same ID, and skips its floating versions, because nuget.org does not know it.
- Checks a plain version as written. If that version does not exist, a build would use the next one up, which may differ.
- Resolves a floating version from every version nuget.org lists, including unlisted ones that a build would skip.
- Opens a new finding, and resolves the old one, when nuget.org publishes a version that a floating reference then picks; a suppression does not follow it ([ADR-024](docs/adr/ADR-024-fingerprint-per-scanner-without-line-numbers.md)).
- Reports a version set in `Directory.Packages.props` on that file, without naming the projects that use it.
- Leaves package findings as they were while nuget.org cannot be reached.
- Checks deprecation for the exact version in use: nuget.org marks versions one by one, so a package whose author deprecated only older versions gives no `PKG002` for a newer one.
- Names the alternative package nuget.org suggests, but does not check its version range, and does not store the author's own deprecation note; the version's nuget.org page shows it.
- Reads deprecation from nuget.org only, so a package from a private feed is never reported as deprecated.

The code-pattern scanner:

- **Looks at the shape of the code, not what it means** ([ADR-018](docs/adr/ADR-018-code-pattern-rules-from-a-roslyn-syntax-walker-justified-by-analyser-ids.md)). A pattern behind a variable or a helper method is missed, such as SQL built on one line and passed to `FromSqlRaw` on the next, or a certificate callback set to a named method.
- Matches names as written, without knowing their types: a class of the repository's own called `MD5` or `SqlCommand` is treated like the real one, and `"SELECT " + SomeConstant` is flagged although the constant is safe. Such a finding is suppressed with a reason.
- Does not see a type created with `new(...)` without its name, or a certificate callback passed straight to a constructor, such as `new SslStream(stream, false, (a, b, c, d) => true)`.
- Reads files as a plain build with no symbols defined, so code under `#if DEBUG` is not scanned.
- Does not read `.razor` or `.cshtml` files; their `.razor.cs` code-behind files are read.
- Reports weak hashing wherever it is used, including checksums, where it is harmless.
- Skips, with a warning, a file whose parentheses and angle brackets nest more than 200 deep, and one the parser gives up on, because Roslyn's parser can crash the process on very deeply nested code.
- Opens a new finding, and resolves the old one, when the method or class around it is renamed or its code changes; a suppression does not follow it ([ADR-024](docs/adr/ADR-024-fingerprint-per-scanner-without-line-numbers.md)).

The container:

- The base images are tagged `10.0`, so two builds a month apart can have different .NET 10 patches and Ubuntu packages, including git.
- `host.docker.internal` comes with Docker Desktop. A Linux machine, such as a pipeline agent, needs `--add-host=host.docker.internal:host-gateway`.
- The PAT is in two places locally, your user environment variable and `.env`, and both need renewing.
- `.env` holds the PAT and the SQL password in plain text. It is git-ignored and kept out of the image, but anyone who can read the repository folder can read it.
- The image is built for this machine's platform, linux/amd64, which is what Container Apps runs.
- Nothing starts the container when a message arrives; you run it. `--path` is not supported in the container.

Logs:

- Lines logged before a message is read, or after the loop stops, have no correlation ID or repository.
- The file walker logs its `Found ... files` line once per scanner, so three times per scan, because each scanner walks the files itself. It is left as it is: each line says what that walk skipped.
- Text lines, in `Development` or with `Scanner__Logging__Format=Text`, can only be searched by their words.
- The start-up logger reads `Scanner:Logging:Format` from environment variables and the command line only, not from appsettings files.
- In JSON, Information lines have no `@l`, and `@m` puts string values in quotes.
- Tests check the JSON lines the searches rely on, but only running a search in Log Analytics checks the search itself, as on 2026-12-10 (see [Searching in Log Analytics](#searching-in-log-analytics)).
- Field names are part of the searches: renaming one breaks any search that uses it.

Deployment:

- There are no alert rules, so a poisoned message or a rejected PAT is noticed only by running the searches in [Alerts](#alerts).
- Nothing runs the tests on a pull request: the pipeline runs only after a merge into `develop`, as the build validation policies its comments describe were never added in Azure DevOps.
- There is one environment, dev, and no production jobs or dashboard.
- The storage account still allows its access keys, though no app uses them: every app signs in with its identity. Turning them off was left for later.
- The PAT in Key Vault is shared with the enqueuer and has an expiry date. Once Azure DevOps refuses it, the enqueuer queues nothing, so the nightly scan stops too, as from 2026-11-11 to 2026-11-15. A new PAT goes into Key Vault as a new version of `azure-devops-pat`, which the jobs pick up without a deployment.

## Exit codes

The Container Apps Job reads the exit code to decide whether an execution succeeded.

| Code | Meaning |
|---|---|
| `0` | Success, or nothing to do. Also a run in which some scanners failed: it is saved as `PartiallyCompleted` and logged as a warning. In queue mode, also a run in which some repositories failed: each is saved as a `Failed` scan run and its message is tried again |
| `1` | Unexpected failure during the run, logged with the full exception. With `--path`, also when every scanner failed. In queue mode, also when the queue or the database cannot be reached, when Azure DevOps refuses the PAT, or when the run is stopped (Ctrl+C, or Azure stopping the job) |
| `2` | Invalid configuration, a `--path` that does not name an existing folder, or a queue or poison queue that does not exist: logged as one line saying what is wrong, listing every setting that is wrong when there are several |

In a container, the container's exit code is the scanner's.

To see exit code 2 locally, run without the Development settings:

```bash
dotnet run --project src/RepoScanner.Scanner --no-launch-profile
```

## Conventions

The reasons behind the design are recorded as [architecture decision records](docs/adr/README.md).

- Work happens on `feature/<work-item-id>-<short-name>` branches created from `develop`.
- `develop` and `main` only change through pull requests linked to an Azure Boards work item.
- Implicit usings are off: every file lists its own `using` directives.
- No top-level statements: the entry point is `Program.Main`.
