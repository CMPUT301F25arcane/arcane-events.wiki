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

---

## Summary

Over these three sprints, the team delivered:

- Complete admin functionality suite
- QR code generation and scanning
- Comprehensive notification system
- Major UI/UX improvements and bug fixes
- Full geolocation and map visualization system
- Enhanced event management features
- Improved testing coverage

**Total estimated effort:** 30 hours across 3 sprints


