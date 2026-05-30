 ###  20/3/2026 Meeting Notes

* Targeting analysis, system knowledge, and discussion of additions and improvements to the existing UX.
* A more detailed breakdown of roles and a list of sample tasks, subtasks, and features. 

###  27/3/2026 Meeting Notes

* The system should support event management with links to destinations, the ability to add external links and banner images, as well as detailed event information such as dates and time frames (start/end times). Additionally, it should include an authentication mechanism with a focus on improved UX and 2FA support, along with a simple forgot password flow.

* At the structural level, a core Event Instances table must be implemented, containing fields such as event ID, start date and time, and end date and time. Additionally, the system must support sub-areas and stage management with sub-layers and VIP categories, as well as the ability to have multiple sub-areas per event.

* Finally, a history view of events and a home dashboard with statistics should be provided to offer an overview and allow monitoring of system activity.


 ### 3/4/2026 Meeting Notes

* Discussion regarding separate user roles for VenueManager and EventManager: each manager will be able to create one of the two role types. Display the user’s current role in the top-right corner to avoid confusion.

*  To automatically send emails as notifications, use the Cron Service. (Reminder as a service)

* Conclusion of the discussion on the Functional Requirements section and an in-depth analysis of their implementation.

 ### 22/4/26 Meeting Notes

_Master–Child Events_
* Vaggelis will take charge of moving forward with the implementation.
* Layouts (instead of Sub-areas)
* Ardi will handle the Layouts.
* The concept of sub-areas is completely eliminated (no longer used).
* The previous approach was deemed unhelpful and confusing.
 * New Approach to Space Structure
   *Each space can have multiple Layouts.
 *Layouts:
   *Are directly linked to the space.
   *Express different arrangements of the same space.

 ### 22/4/26 Meeting Notes
* Introduction to the project's final sprint
* Addition of thousands of documents and functionality notes.
* Removal of the term "SUB-AREA" from all instances and replacement with "LAYOUT".
* Renaming "Reservations" to "MyReservations".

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

### 20/5/26 Meeting Notes 
* Finishing touches and bug corrections.
* Url aditions to Venue ( Social Media etc)
* Layout Question for seat number (Seat map )
* Elastic Search in every category (Home, events , venues)
* Emphasize seat number in layouts.
* Editable dates in Event-Creation.

### 27/5/26
* Final Presentation of the Project





