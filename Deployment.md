Installing tools with winget

## Optional: Install Git, .NET 9 SDK, Node LTS, PostgreSQL
winget install --id Git.Git -e --source winget
winget install --id Microsoft.DotNet.SDK.9 -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
winget install --id PostgreSQL.PostgreSQL -e --source winget

Checks for global.json, .sln, TargetFramework, and tools (PowerShell-friendly)

## Is global.json present?
if (Test-Path .\global.json) { "GLOBAL_JSON_FOUND"; Get-Content .\global.json } else { "NO_GLOBAL_JSON" }

## Is the solution file present?
if (Test-Path .\PtixiakiReservations.sln) { "SOLUTION_FOUND" } else { "NO_SOLUTION_FILE" }

## Read TargetFramework from the .csproj
if (Test-Path .\PtixiakiReservations.csproj) {
  Get-Content .\PtixiakiReservations.csproj | Select-String -Pattern "TargetFramework|TargetFrameworks"
} else {
  "NO_CSPROJ_FOUND"
}

## Check for installed tools (PowerShell-safe)
if (Get-Command git -ErrorAction SilentlyContinue) { git --version } else { "GIT_NOT_FOUND" }
dotnet --info
if (Get-Command node -ErrorAction SilentlyContinue) { node --version } else { "NODE_NOT_FOUND" }
if (Get-Command npm -ErrorAction SilentlyContinue) { npm --version } else { "NPM_NOT_FOUND" }
if (Get-Command docker -ErrorAction SilentlyContinue) { docker --version } else { "DOCKER_NOT_FOUND" }

IF NPM DOESN'T RUN, THEN WE NEED TO RUN IT (Fix the Execution Policy blocking npm.ps1)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force


Install/update dotnet-ef and add the Npgsql provider
(Run from the folder containing PtixiakiReservations.csproj.)

## dotnet-ef global tool
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

## Add the Npgsql provider (if it doesn't already exist)
dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL


Download the latest version of PostgreSQL and follow the steps

After downloading, open it, go to where it says "postgres," right-click, and select "Query Tool"
CREATE DATABASE "ReservationProject";

Updated appsettings.json and appsettings.Development.json

"ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",
    "SqlServerConnection": "Server=192.168.4.246;Database=ReservationProject;User Id=sa;Password=1234;Trusted_Connection=False;MultipleActiveResultSets=true;TrustServerCertificate=True"
}


and for appsettings.Development.json

"DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",


(the above uses my credentials, so replace them with your own


Verifying the connection string in the Project

From PowerShell, navigate to the Project and run 

## View the user-secrets in the project
dotnet user-secrets list

If it differs from what you set in the project, then 

dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true"

## Verify that it was saved
dotnet user-secrets list


Check connectivity to PostgreSQL
(PowerShell) Test-NetConnection -ComputerName localhost -Port 5432

Install the provider and EF tools (do this again as a precaution)
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL



Then, navigate through your computer’s file system to the Project folder, locate the migration file, and delete it


Create the initial migration

dotnet ef migrations add InitialCreate --project .\ PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Apply migrations to the database

dotnet ef database update --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Build and run the application

dotnet restore .\PtixiakiReservations.csproj
dotnet build .\PtixiakiReservations.csproj -c Debug
dotnet run --project .\PtixiakiReservations.csproj














Install tools with Winget

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)

