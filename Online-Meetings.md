 ###  20/3/2026 Meeting Notes

* Targeting analysis, system knowledge, and discussion of additions and improvements to the existing UX.
* A more detailed breakdown of roles and a list of sample tasks, subtasks, and features. 

###  27/3/2026 Meeting Notes

* The system should support event management with links to destinations, the ability to add external links and banner images, as well as detailed event information such as dates and time frames (start/end times). Additionally, it should include an authentication mechanism with a focus on improved UX and 2FA support, along with a simple forgot password flow.

* At the structural level, a core Event Instances table must be implemented, containing fields such as event ID, start date and time, and end date and time. Additionally, the system must support sub-areas and stage management with sub-layers and VIP categories, as well as the ability to have multiple sub-areas per event.

* Finally, a history view of events and a home dashboard with statistics should be provided to offer an overview and allow monitoring of system activity.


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
* Update Database ( New Array Event Types- Venues)
* Reserving Isuues Sub-Events & Master Events (solved)
* UX issues (view-create)

### 13/5/26 Meeting Notes 
* By Default open SearchBar
* Event search By Date (most recent)
* Parametric pagination
* Filter within the search results





