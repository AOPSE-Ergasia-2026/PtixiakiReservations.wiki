 ###  20/3/2026 Meeting Notes

*  Ανάλυση στόχου, γνώση συστήματος και συζήτηση για προσθήκες και βελτιώσεις του υπάρχοντος UX.
* Διαχωρισμός ρόλων αναλυτικότερα και αναφορά ενδεικτικών tasks, subtasks & features. 

###  27/3/2026 Meeting Notes

* Το σύστημα θα πρέπει να υποστηρίζει διαχείριση events με σύνδεση σε destinations, δυνατότητα προσθήκης external links και banner images, καθώς και αναλυτικά event details όπως ημέρες και χρονικά διαστήματα (start/end time). Επιπλέον, θα πρέπει να περιλαμβάνει μηχανισμό authentication με έμφαση σε βελτιωμένο UX και υποστήριξη 2FA, μαζί με ένα απλό forgot password flow.

* Σε επίπεδο δομής, θα πρέπει να υλοποιηθεί βασικός πίνακας Event Instances με πεδία όπως event ID, start και end date-time. Παράλληλα, το σύστημα θα πρέπει να υποστηρίζει sub-areas και stage management με sub-layers και VIP κατηγορίες, καθώς και δυνατότητα πολλαπλών υποπεριοχών ανά event.

* Τέλος, θα πρέπει να παρέχεται προβολή ιστορικού events και ένα home dashboard με στατιστικά, ώστε να υπάρχει συνολική εικόνα και παρακολούθηση της δραστηριότητας του συστήματος.


 ### 3/4/2026 Meeting Notes

* Συζήτηση για ξεχωριστούς χρήστες για VenueManager και EventManager κάθε Manager θα μπορεί να φτιάχνει μία από τις δύο κατηγορίες τύπου.Προβολή πάνω δεξιά τον τρέχων ρόλο του Χρήστη για να μην υπάρξει σύγχυση.

* Για την αποστολή mail αυτοματοποιημένα ως notification την χρήση Cron Service. (Reminder as a service)

* Tέλος συζήτησης για το κομμάτι των Functional Requirements και εις βάθος ανάλυση για την υλοποίηση τους.

 ### 22/4/26 Meeting Notes

_Master–Child Events_
* Ο Βαγγέλης αναλαμβάνει να προχωρήσει την υλοποίηση.
* Layouts (αντί για Sub-areas)
* Ο Άρντι αναλαμβάνει το θέμα των Layouts.
* Η έννοια των sub-areas καταργείται πλήρως (δεν χρησιμοποιείται πλέον).
* Η προηγούμενη λογική κρίθηκε μη βοηθητική και αποπροσανατολιστική.
 * Νέα Προσέγγιση Δομής Χώρων
   *Κάθε χώρος (space) μπορεί να έχει πολλαπλά Layouts.
 *Τα Layouts:
   *Συνδέονται άμεσα με τον χώρο.
   *Εκφράζουν διαφορετικές διατάξεις του ίδιου χώρου.

 ### 22/4/26 Meeting Notes
* Εισαγωγή στο τελευταίο sprint του project
* Προσθήκη χιλιάδων εγγράφων και παρατηρήσεις λειτουργικότητας.
* Αφαίρεση από παντού του όρου SUB-AREA και αλλαγή σε LAYOUT.
* Αλλαγή Reservations σε MyReservations.

### 6/4/26 Meeting Notes 
* Child Events Creations Ideas (view, delete)
* Update Database ( νεος πίνακας Event Types- Venues)
* Reserving Isuues Sub-Events & Master Events (solved)
* UX issues (view-create)

### 13/5/26 Meeting Notes 
* By Default open SearchBar
* Event search By Date (most recent)
* Parametric pagination
* Filter within the search results





