

1) Ο κώδικας έχει αλλάξει για να μπορεί να δουλέψει η βάση μας. 

2) Το VM θα ανοίγει το πρωί και 23:00 κλείνει αυτόματα για καλύτερη διαχείριση των credits 

3) Ο κάθε ένας πρέπει να κατεβάσει τις νέες αλλαγές στον υπολογιστή του και να το τρέξει το project  

4) Εργαλεία προς εγκατάσταση Visual studio installer ---> Visual Studio comminity. Επίσης το .NET SDK 8 , το PostgreSQL και pgAdmin 4 

5) Σύνδεση στον PostgreSQL server, με Host : localhost, port: 5432 , username: postgres , password (ότι βάλατε στην εγκατάσταση)  

6) Δημιουργία νέας βάσης , στο pgAdmin  δεξί κλικ στο Databases , Create , Database όνομα ptixiaki_db , save 

7) Ρυθμίζουμε το appsettings.json (το ανοίγουμε με VS code) .Πάμε File → Open → Project/Solution PtixiakiReservations.csproj ( αν θυμάμαι καλά) και στο Solution Explorer βρίσκουμε το appsettings.json και κανουμε κλικ για να ανοίξει. 

8) Αφού έχουμε εκτελέσει τα βήματα ψάχνουμε μέσα στον κώδικα "ConnectionStrings": { 
  "DefaultConnection": "..." 
} 

Και το αλλάζουμε σε 					"ConnectionStrings": { 
  "DefaultConnection": "Host=localhost;Port=5432;Database=ptixiaki_db;Username=postgres;Password=(yourpassword)" 
} 

 

9) Η βάση και οι πίνακες δημιουργούνται με mirgations, για να γίνει αυτό πρέπει μέσα στο project να βρούμε το .csproj , στην δικιά μας περίπτωση βρίσκεται μέσα στο PtixiakiReservations οπότε μέσα απο το cmd πηγαίνουμε στο φάκελο του project στον οποίον είναι μέσα .csproj και μετα τρέχουμε την εντολή dotnet ef database update 


Σύνδεσμος Αρχείου==> https://1drv.ms/w/c/6190e8dc979b9528/IQDDdne_gxNySY4NqZTUfdUNAZBaJfBMywHCZwFtpCA5jhc?e=r1a1CO