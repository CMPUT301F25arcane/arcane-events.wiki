## Sprint 1 — October 28, 2025 (5 Hours)
### Objective
Establish foundational project setup and authentication flow.

### Accomplishments
- Implemented base **Login** and **Signup** pages.  
- Integrated **Firebase Authentication** with the Android codebase.  
- Conducted initial **project planning** and milestone definition.  
- Created the **My Events** page skeleton for both user and organizer views.
- We also made most of the base UI fragments

---

## Sprint 2 — November 5, 2025 (14 Hours)
### Objective
Build the full UI structure and establish database architecture.

### Accomplishments
- Developed and integrated all **UI fragments** across the app.  
- Held a detailed **team discussion** on database design and data flow.  
- Finalized **Firebase Firestore collections** and defined relationships between entities (Users, Events, Organizers, Waitlists, Notifications).  
- Integrated the database into the app and implemented key features:  
  - **Events Page**  
  - **Profile Page**  
  - **Login/Signup functionality**  
  - **Create Event**  
  - **My Events** (for both Users and Organizers)  
  - **Global Events Page** for users  
- Conducted **next sprint planning** to outline upcoming development priorities.

---

## Sprint 3 — November 6, 2025 (10 Hours)
### Objective
Complete all UI components, core logic, and begin the testing phase.

### Accomplishments
- Finalized all **remaining UI pages** and improved overall UX consistency.  
- Designed a comprehensive **UML class diagram** for system architecture.  
- Created **CRC (Class–Responsibility–Collaborator) cards**, addressing feedback from Project Part 2.  
- Refined **Figma UI mockups** based on TA (Reza)’s feedback.  
- Implemented key backend functionalities:  
  - **Event Description Cards**  
  - **Waitlist System** (join/abandon functionality)  
  - **Lottery System** for event selection  
  - **Status System** for users who won/lost the lottery.  
  - **Invite Management** (accept/decline invites)  
- Initiated the **testing phase** with:  
  - **JUnit unit tests**  
  - **Intent tests** for activity and fragment validation

---

## Sprint 4 — November 7, 2025 (7 Hours)
### Objective
Finalize documentation, complete testing, and prepare for submission.

### Accomplishments
- Completed all **project documentation** on GitHub, ensuring clarity and completeness.  
- Updated the **GitHub Wiki** with progress details, including links to:  
  - UML Diagrams  
  - CRC Cards  
  - Figma Mockups  
  - Other project resources  
- Completed **comprehensive testing** for Project Part 3, ensuring feature stability and overall app reliability.
---

# Sprint Log 2

## Sprint 5 — November 19, 2025 (8 Hours)

**Objective**

Enhance admin functionality, implement QR code scanning, and add core features for event management.

**Accomplishments**

- **QR Code & Navigation:**
  - Implemented QR code generation and camera scanning functionality
  - Added QR code navigation for organizers
  - Improved scanning accuracy and user experience
  - Created QR code testing suite

- **Admin Features:**
  - Implemented Browse Events view for admins with custom toolbar
  - Added Browse Users view with filtering capabilities
  - Created gallery fragment adapter and navigation
  - Added admin image deletion feature from gallery
  - Implemented admin event deletion with subcollection cleanup
  - Added notification logs view for admins

- **Event Management:**
  - Implemented search filter for global and my events pages
  - Added CSV export functionality for enrolled entrants
  - Created lottery guidelines dialog shown before joining waitlist
  - Fixed event navigation intent tests

- **Notifications:**
  - Built comprehensive notification system infrastructure
  - Created Notification model class structure
  - Added notification opt-out field to Users model
  - Wired notification display in Event Detail Fragment
  - Implemented organizer notification methods in EventService

- **User Management:**
  - Implemented delete profile functionality for entrants
  - Added user login retention feature

**Team Member Contributions**

- **Avreet Kaurha (avreet-14):**
  - Implemented QR code generation and camera scanning functionality
  - Added QR code navigation for organizers
  - Improved scanning accuracy and user experience
  - Created QR code front-end features

- **Jai Ohri (jaiohri):**
  - Implemented Browse Events view for admins with custom toolbar
  - Added Browse Users view with filtering capabilities
  - Created notification logs view for admins
  - Added user login retention feature
  - Managed PR reviews and merges

- **Mihir Mukhi (mihir1708):**
  - Created gallery fragment adapter and navigation
  - Added gallery icon toolbar
  - Fixed gallery back navigation
  - Implemented admin event deletion with subcollection cleanup
  - Added admin image deletion feature from gallery

- **Tanush Das (Tanushdas22):**
  - Implemented search filter for global and my events pages
  - Implemented delete profile functionality for entrants
  - Managed PR reviews and merges

- **Devansh Artwani (Devansh8321):**
  - Built comprehensive notification system infrastructure
  - Created Notification model class structure
  - Added notification opt-out field to Users model
  - Wired notification display in Event Detail Fragment
  - Implemented organizer notification methods in EventService
  - Added CSV export functionality for enrolled entrants
  - Created lottery guidelines dialog

- **Aditya Anoop Nair (AdityaAnoop3):**
  - Fixed event navigation intent tests
  - Created QR code testing suite

---

## Sprint 6 — November 20-21, 2025 (12 Hours)

**Objective**

Complete UI improvements, fix critical bugs, and implement remaining core features.

**Accomplishments**

- **UI/UX Enhancements:**
  - Fixed EntrantsFragment duplicate heading and status bar spacing issues
  - Made EditEventFragment toolbar non-scrollable (fixed at top)
  - Added light blue background tint to organizer action buttons (Send Notification, QR Code, Entrants, Draw Lottery, Edit buttons)
  - Improved font sizes and text styling across event detail pages
  - Enhanced profile and account creation UI consistency
  - Fixed padding issues in fragments (removed weird space at top)

- **Event Features:**
  - Fixed critical event end date bug (end date no longer resets to start date)
  - Added eventEndDate field to Event model
  - Fixed EditEventFragment to properly load and save end date
  - Implemented maxEntrants limit enforcement when users join waiting list
  - Added "Waitlist Full" button display when waiting list reaches capacity
  - Implemented number of entrants display for event view
  - Added category field to Event model with dropdown in create/edit forms
  - Show category tags in EventCardAdapter
  - Fixed join waitlist bug

- **Profile Management:**
  - Completed edit profile functionality with picture upload
  - Enhanced profile editing for both users and organizers
  - Improved phone and pronouns field handling in profile

- **Lottery System:**
  - Implemented auto rerun lottery when winner declines
  - Added redraw lottery functionality

- **Testing:**
  - Added notification tests
  - Added lottery tests for EventService
  - Fixed and improved existing test coverage

**Team Member Contributions**

- **Avreet Kaurha (avreet-14):**
  - Completed edit profile functionality with picture upload
  - Enhanced profile editing for both users and organizers
  - Major UI changes and improved navigability
  - Fixed event end date bug
  - Minor changes for editing profile
  - Font size adjustments

- **Jai Ohri (jaiohri):**
  - Fixed admin views bugs (removed weird checkmark from user cards)
  - Added filters in all users view
  - Added notification logs
  - Implemented user login retention
  - Added redraw lottery functionality
  - Managed PR reviews and merges

- **Mihir Mukhi (mihir1708):**
  - Implemented number of entrants display for event view
  - Implemented admin event deletion with subcollection cleanup
  - Added admin image deletion feature
  - Fixed join waitlist bug
  - Cleanup user registeredEventIds

- **Tanush Das (Tanushdas22):**
  - Implemented maxEntrants limit enforcement when users join waiting list
  - Added "Waitlist Full" button display when waiting list reaches capacity
  - Added category field to Event model with dropdown in create/edit forms
  - Show category tags in EventCardAdapter
  - Implemented auto rerun lottery when winner declines
  - Completed delete profile functionality
  - Managed PR reviews and merges

- **Devansh Artwani (Devansh8321):**
  - Wired notification system
  - Created lottery guidelines dialog
  - Completed CSV export functionality

- **Aditya Anoop Nair (AdityaAnoop3):**
  - Added notification tests
  - Added lottery tests for EventService
  - Fixed and improved existing test coverage

- **Pranav Shanker (Blackruffians):**
  - Fixed EntrantsFragment duplicate heading and status bar spacing issues
  - Made EditEventFragment toolbar non-scrollable (fixed at top)
  - Added light blue background tint to organizer action buttons
  - Improved font sizes and text styling across event detail pages
  - Enhanced profile and account creation UI consistency
  - Fixed padding issues in fragments (removed weird space at top)

---

## Sprint 7 — November 24-26, 2025 (10 Hours)

**Objective**

Implement comprehensive geolocation and map visualization features.

**Accomplishments**

- **Geolocation Foundation:**
  - Added location permissions to AndroidManifest (ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION)
  - Integrated Google Maps SDK, Location Services, and Places SDK
  - Added joinLocation field to WaitingListEntry model
  - Added locationTrackingEnabled preference to Users model
  - Created LocationPermissionHelper utility class
  - Created LocationService utility class for device location retrieval

- **Session Location Management:**
  - Implemented auto-capture location on login (no dialog interruption)
  - Created SessionLocationManager for session-based location storage
  - Updated EventService to use session location when users join waitlist
  - Implemented location clearing on logout

- **Event Creation with Location:**
  - Added address autocomplete feature using Google Places SDK
  - Enabled/disabled geolocation toggle in event creation
  - Fixed legacy event handling (show "Unknown" location for events without location data)

- **Map Visualization:**
  - Created EntrantsMapFragment with interactive Google Maps
  - Added map navigation from EntrantsFragment
  - Implemented map marker display logic:
    - Blue markers for entrant join locations
    - Red marker for event location
    - Automatic map centering to show all markers
  - Added embedded map view to event detail page
  - Added location chip/tag to event cards indicating geolocation-enabled events
  - Completed maps rendering with proper bounds and padding

- **Documentation:**
  - Created comprehensive geolocation implementation progress documentation
  - Added API key setup instructions
  - Created debugging and setup guide
  - Documented requirements changes

- **Total Features Completed:**
  - 22 commits for geolocation feature
  - Full map rendering and visualization
  - Location capture and storage workflow
  - Address autocomplete integration
  - Legacy event compatibility

**Team Member Contributions**

- **Pranav Shanker (Blackruffians):**
  - Added location permissions to AndroidManifest
  - Integrated Google Maps SDK, Location Services, and Places SDK
  - Added joinLocation field to WaitingListEntry model
  - Added locationTrackingEnabled preference to Users model
  - Created LocationPermissionHelper utility class
  - Created LocationService utility class for device location retrieval
  - Implemented auto-capture location on login
  - Created SessionLocationManager for session-based location storage
  - Updated EventService to use session location when users join waitlist
  - Implemented location clearing on logout
  - Added address autocomplete feature using Google Places SDK
  - Enabled/disabled geolocation toggle in event creation
  - Fixed legacy event handling (show "Unknown" location for events without location data)
  - Created EntrantsMapFragment with interactive Google Maps
  - Added map navigation from EntrantsFragment
  - Implemented map marker display logic (blue markers for entrants, red for event)
  - Added embedded map view to event detail page
  - Added location chip/tag to event cards
  - Completed maps rendering with proper bounds and padding
  - Created comprehensive geolocation implementation progress documentation
  - Added API key setup instructions
  - Created debugging and setup guide
  - Documented requirements changes

---

## Sprint 8 — November 30, 2025 (8 Hours)

**Objective**

Complete geolocation feature integration, fix critical bugs, add testing coverage, and finalize documentation.

**Accomplishments**

- **Geolocation Integration:**
  - Merged geolocation maps feature into main branch (22 commits)
  - Fixed CSV export and map display functionality
  - Fixed location tag bug and relocation issues
  - Fixed event status bug related to geolocation toggle

- **Bug Fixes:**
  - Fixed notification bug for entrants
  - Fixed lottery re-run functionality
  - Fixed new entry after lottery drawal bug
  - Fixed event status bug (multiple iterations)

- **New Features:**
  - Implemented cancel entrant invitation functionality
  - Added cancel button to entrant card layout for INVITED status
  - Added UI registration form improvements
  - Implemented admin delete user functionality

- **Testing:**
  - Added notification tests
  - Added lottery tests for EventService
  - Added geolocation-based tests

- **Documentation:**
  - Created Javadocs for remaining classes
  - Updated UML source file and diagram
  - Updated CRC source file and image file

**Team Member Contributions**

- **Pranav Shanker (Blackruffians):**
  - Merged geolocation maps feature into main branch (PR #138)
  - 22 commits for geolocation feature integration
  - Merged CRC documentation updates (PR #147)

- **Aditya Anoop Nair (AdityaAnoop3):**
  - Added notification tests
  - Added lottery tests for EventService
  - Added geolocation-based tests
  - Updated UML source file and diagram file
  - Updated CRC source file and image file
  - Reviewed and merged Javadocs PR (#144)

- **Devansh Artwani (Devansh8321):**
  - Fixed CSV export and show map functionality (PR #139)
  - Fixed new entry after lottery drawal bug (PR #148)

- **Jai Ohri (jaiohri):**
  - Implemented delete user functionality for admins
  - Fixed location tag bug (reverted file)
  - Added UI registration form improvements (PR #145)
  - Fixed notification bug (merged PR #146)
  - Merged multiple PRs and managed code reviews

- **Mihir Mukhi (mihir1708):**
  - Implemented admin delete user functionality (PR #140)
  - Fixed event status bug (multiple iterations)
  - Merged cancel entrant PR (#150)

- **Tanush Das (Tanushdas22):**
  - Implemented auto rerun lottery when winner declines
  - Fixed location tag bug (merged with main)
  - Fixed notification bug for entrants
  - Fixed lottery re-run functionality (PR #149)
  - Implemented cancel entrant invitation functionality:
    - Added cancel button to entrant card layout for INVITED status
    - Updated EntrantAdapter to show/hide cancel button
    - Added cancel invitation functionality to EntrantsFragment
    - Added cancelEntrantInvitation method to EventService

- **Avreet Kaurha (avreet-14):**
  - Created Javadocs for remaining classes (PR #144)

---

## Summary

Over these four sprints, the team delivered:

- Complete admin functionality suite
- QR code generation and scanning
- Comprehensive notification system
- Major UI/UX improvements and bug fixes
- Full geolocation and map visualization system
- Enhanced event management features
- Improved testing coverage

**Total estimated effort:** 38 hours across 4 sprints



