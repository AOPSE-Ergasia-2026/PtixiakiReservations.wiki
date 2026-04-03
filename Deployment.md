
Εγκατάσταση εργαλείων με winget

# Προαιρετικό: εγκατάσταση Git, .NET 9 SDK, Node LTS, PostgreSQL
winget install --id Git.Git -e --source winget
winget install --id Microsoft.DotNet.SDK.9 -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
winget install --id PostgreSQL.PostgreSQL -e --source winget

Έλεγχοι για global.json, .sln, TargetFramework και εργαλεία (PowerShell‑φιλικο)

# Υπάρχει global.json;
if (Test-Path .\global.json) { "GLOBAL_JSON_FOUND"; Get-Content .\global.json } else { "NO_GLOBAL_JSON" }

# Υπάρχει solution file;
if (Test-Path .\PtixiakiReservations.sln) { "SOLUTION_FOUND" } else { "NO_SOLUTION_FILE" }

# Διάβασε TargetFramework από το .csproj
if (Test-Path .\PtixiakiReservations.csproj) {
  Get-Content .\PtixiakiReservations.csproj | Select-String -Pattern "TargetFramework|TargetFrameworks"
} else {
  "NO_CSPROJ_FOUND"
}

# Έλεγχος εγκατεστημένων εργαλείων (PowerShell-safe)
if (Get-Command git -ErrorAction SilentlyContinue) { git --version } else { "GIT_NOT_FOUND" }
dotnet --info
if (Get-Command node -ErrorAction SilentlyContinue) { node --version } else { "NODE_NOT_FOUND" }
if (Get-Command npm -ErrorAction SilentlyContinue) { npm --version } else { "NPM_NOT_FOUND" }
if (Get-Command docker -ErrorAction SilentlyContinue) { docker --version } else { "DOCKER_NOT_FOUND" }

AN TO NPM ΔΕΝ ΤΟΝ ΤΡΕΞΕΙ ΤΟΤΕ ΠΡΕΠΕΙ ΝΑ ΤΡΕΞΟΥΜΕ (Διόρθωση Execution Policy που μπλοκάρει npm.ps1)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force


Εγκατάσταση/ενημέρωση dotnet-ef και προσθήκη Npgsql provider
(Τρέξε από τον φάκελο που περιέχει PtixiakiReservations.csproj.)

# dotnet-ef global tool
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

# Πρόσθεσε Npgsql provider (αν δεν υπάρχει ήδη)
dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL


Κατεβάζεις το postgresql την τελευταια έκδοση και ακολουθας τα βηματα

Αφου κατεβασες ανοίγεις πας εκει που λεει postgres δεξι κλικ και querry tool
CREATE DATABASE "ReservationProject";

Ενημερωμένο appsettings.json και appsettings.Development.json

"ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",
    "SqlServerConnection": "Server=192.168.4.246;Database=ReservationProject;User Id=sa;Password=1234;Trusted_Connection=False;MultipleActiveResultSets=true;TrustServerCertificate=True"
}


και για το appsettings.Development.json

"DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",


(τα παραπανω είναι με δικα μου στοιχεια οποτε βαζεται τα δικα σας


Επαλήθευση connection string στο Project

από powershell μπαινεις μεσα στο Project και τρεχεις 

# Δες τα user-secrets που έχει το project
dotnet user-secrets list

αν είναι διαφορετικο από αυτό που ορισατε στο project τοτε 

dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true"

# Έλεγξε ότι αποθηκεύτηκε
dotnet user-secrets list


Έλεγχος connectivity προς PostgreSQL
(powershell) Test-NetConnection -ComputerName localhost -Port 5432

Εγκατάσταση provider και EF tools (κανε το ξανα προλιπτικα)
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL



Μετα πας μεσα από το filesystem του θπολογιστη σου μπαινεις μεσα στο Project και βρίσκεις το migration και το κανεις delete


Δημιουργία αρχικής migration

dotnet ef migrations add InitialCreate --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Εφαρμογή migrations στη βάση

dotnet ef database update --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Build και εκκίνηση της εφαρμογής

dotnet restore .\PtixiakiReservations.csproj
dotnet build .\PtixiakiReservations.csproj -c Debug
dotnet run --project .\PtixiakiReservations.csproj


































Εγκατάσταση εργαλείων με winget

# Προαιρετικό: εγκατάσταση Git, .NET 9 SDK, Node LTS, PostgreSQL
winget install --id Git.Git -e --source winget
winget install --id Microsoft.DotNet.SDK.9 -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
winget install --id PostgreSQL.PostgreSQL -e --source winget

Έλεγχοι για global.json, .sln, TargetFramework και εργαλεία (PowerShell‑φιλικο)

# Υπάρχει global.json;
if (Test-Path .\global.json) { "GLOBAL_JSON_FOUND"; Get-Content .\global.json } else { "NO_GLOBAL_JSON" }

# Υπάρχει solution file;
if (Test-Path .\PtixiakiReservations.sln) { "SOLUTION_FOUND" } else { "NO_SOLUTION_FILE" }

# Διάβασε TargetFramework από το .csproj
if (Test-Path .\PtixiakiReservations.csproj) {
  Get-Content .\PtixiakiReservations.csproj | Select-String -Pattern "TargetFramework|TargetFrameworks"
} else {
  "NO_CSPROJ_FOUND"
}

# Έλεγχος εγκατεστημένων εργαλείων (PowerShell-safe)
if (Get-Command git -ErrorAction SilentlyContinue) { git --version } else { "GIT_NOT_FOUND" }
dotnet --info
if (Get-Command node -ErrorAction SilentlyContinue) { node --version } else { "NODE_NOT_FOUND" }
if (Get-Command npm -ErrorAction SilentlyContinue) { npm --version } else { "NPM_NOT_FOUND" }
if (Get-Command docker -ErrorAction SilentlyContinue) { docker --version } else { "DOCKER_NOT_FOUND" }

AN TO NPM ΔΕΝ ΤΟΝ ΤΡΕΞΕΙ ΤΟΤΕ ΠΡΕΠΕΙ ΝΑ ΤΡΕΞΟΥΜΕ (Διόρθωση Execution Policy που μπλοκάρει npm.ps1)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force


Εγκατάσταση/ενημέρωση dotnet-ef και προσθήκη Npgsql provider
(Τρέξε από τον φάκελο που περιέχει PtixiakiReservations.csproj.)

# dotnet-ef global tool
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

# Πρόσθεσε Npgsql provider (αν δεν υπάρχει ήδη)
dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL


Κατεβάζεις το postgresql την τελευταια έκδοση και ακολουθας τα βηματα

Αφου κατεβασες ανοίγεις πας εκει που λεει postgres δεξι κλικ και querry tool
CREATE DATABASE "ReservationProject";

Ενημερωμένο appsettings.json και appsettings.Development.json

"ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",
    "SqlServerConnection": "Server=192.168.4.246;Database=ReservationProject;User Id=sa;Password=1234;Trusted_Connection=False;MultipleActiveResultSets=true;TrustServerCertificate=True"
}


και για το appsettings.Development.json

"DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",


(τα παραπανω είναι με δικα μου στοιχεια οποτε βαζεται τα δικα σας


Επαλήθευση connection string στο Project

από powershell μπαινεις μεσα στο Project και τρεχεις 

# Δες τα user-secrets που έχει το project
dotnet user-secrets list

αν είναι διαφορετικο από αυτό που ορισατε στο project τοτε 

dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true"

# Έλεγξε ότι αποθηκεύτηκε
dotnet user-secrets list


Έλεγχος connectivity προς PostgreSQL
(powershell) Test-NetConnection -ComputerName localhost -Port 5432

Εγκατάσταση provider και EF tools (κανε το ξανα προλιπτικα)
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL



Μετα πας μεσα από το filesystem του θπολογιστη σου μπαινεις μεσα στο Project και βρίσκεις το migration και το κανεις delete


Δημιουργία αρχικής migration

dotnet ef migrations add InitialCreate --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Εφαρμογή migrations στη βάση

dotnet ef database update --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Build και εκκίνηση της εφαρμογής

dotnet restore .\PtixiakiReservations.csproj
dotnet build .\PtixiakiReservations.csproj -c Debug
dotnet run --project .\PtixiakiReservations.csproj

















Εγκατάσταση εργαλείων με winget

# Προαιρετικό: εγκατάσταση Git, .NET 9 SDK, Node LTS, PostgreSQL
winget install --id Git.Git -e --source winget
winget install --id Microsoft.DotNet.SDK.9 -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
winget install --id PostgreSQL.PostgreSQL -e --source winget

Έλεγχοι για global.json, .sln, TargetFramework και εργαλεία (PowerShell‑φιλικο)

# Υπάρχει global.json;
if (Test-Path .\global.json) { "GLOBAL_JSON_FOUND"; Get-Content .\global.json } else { "NO_GLOBAL_JSON" }

# Υπάρχει solution file;
if (Test-Path .\PtixiakiReservations.sln) { "SOLUTION_FOUND" } else { "NO_SOLUTION_FILE" }

# Διάβασε TargetFramework από το .csproj
if (Test-Path .\PtixiakiReservations.csproj) {
  Get-Content .\PtixiakiReservations.csproj | Select-String -Pattern "TargetFramework|TargetFrameworks"
} else {
  "NO_CSPROJ_FOUND"
}

# Έλεγχος εγκατεστημένων εργαλείων (PowerShell-safe)
if (Get-Command git -ErrorAction SilentlyContinue) { git --version } else { "GIT_NOT_FOUND" }
dotnet --info
if (Get-Command node -ErrorAction SilentlyContinue) { node --version } else { "NODE_NOT_FOUND" }
if (Get-Command npm -ErrorAction SilentlyContinue) { npm --version } else { "NPM_NOT_FOUND" }
if (Get-Command docker -ErrorAction SilentlyContinue) { docker --version } else { "DOCKER_NOT_FOUND" }

AN TO NPM ΔΕΝ ΤΟΝ ΤΡΕΞΕΙ ΤΟΤΕ ΠΡΕΠΕΙ ΝΑ ΤΡΕΞΟΥΜΕ (Διόρθωση Execution Policy που μπλοκάρει npm.ps1)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force


Εγκατάσταση/ενημέρωση dotnet-ef και προσθήκη Npgsql provider
(Τρέξε από τον φάκελο που περιέχει PtixiakiReservations.csproj.)

# dotnet-ef global tool
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

# Πρόσθεσε Npgsql provider (αν δεν υπάρχει ήδη)
dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL


Κατεβάζεις το postgresql την τελευταια έκδοση και ακολουθας τα βηματα

Αφου κατεβασες ανοίγεις πας εκει που λεει postgres δεξι κλικ και querry tool
CREATE DATABASE "ReservationProject";

Ενημερωμένο appsettings.json και appsettings.Development.json

"ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",
    "SqlServerConnection": "Server=192.168.4.246;Database=ReservationProject;User Id=sa;Password=1234;Trusted_Connection=False;MultipleActiveResultSets=true;TrustServerCertificate=True"
}


και για το appsettings.Development.json

"DefaultConnection": "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true",


(τα παραπανω είναι με δικα μου στοιχεια οποτε βαζεται τα δικα σας


Επαλήθευση connection string στο Project

από powershell μπαινεις μεσα στο Project και τρεχεις 

# Δες τα user-secrets που έχει το project
dotnet user-secrets list

αν είναι διαφορετικο από αυτό που ορισατε στο project τοτε 

dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=ReservationProject;Username=postgres;Password=1234;Include Error Detail=true"

# Έλεγξε ότι αποθηκεύτηκε
dotnet user-secrets list


Έλεγχος connectivity προς PostgreSQL
(powershell) Test-NetConnection -ComputerName localhost -Port 5432

Εγκατάσταση provider και EF tools (κανε το ξανα προλιπτικα)
dotnet tool install --global dotnet-ef --ignore-failed-sources
dotnet tool update --global dotnet-ef --ignore-failed-sources

dotnet add .\PtixiakiReservations.csproj package Npgsql.EntityFrameworkCore.PostgreSQL



Μετα πας μεσα από το filesystem του θπολογιστη σου μπαινεις μεσα στο Project και βρίσκεις το migration και το κανεις delete


Δημιουργία αρχικής migration

dotnet ef migrations add InitialCreate --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Εφαρμογή migrations στη βάση

dotnet ef database update --project .\PtixiakiReservations.csproj --startup-project .\PtixiakiReservations.csproj


Build και εκκίνηση της εφαρμογής

dotnet restore .\PtixiakiReservations.csproj
dotnet build .\PtixiakiReservations.csproj -c Debug
dotnet run --project .\PtixiakiReservations.csproj








































[FinalDocumentation.txt](https://github.com/user-attachments/files/26459827/FinalDocumentation.txt)










