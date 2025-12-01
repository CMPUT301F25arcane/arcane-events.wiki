# Meeting Minutes

---

## Meeting — October 28, 2025  
**Duration:** 5 hours  
**Focus:** Addressing TA feedback and preparing for implementation phase  

### Discussion Points
- Reviewed TA feedback from Part 2:
  - CRC Cards required clearer relationships and role separation.  
  - UML diagram needed corrected associations and method visibility.  
  - Figma mockups needed improved user flow between screens.  
- Planned transition from design (Part 2) to implementation (Part 3).  
- Confirmed Firebase as the backend for authentication and database management.  
- Established plan to start with authentication pages and event-related fragments.  

### Decisions Made
- Revise **CRC Cards**, **UML**, and **Figma** before beginning implementation.  
- Begin Part 3 development by completing the remaining UI components and integrating Firebase.  

### Action Items
- Update UI mockups, CRC, and UML diagrams based on TA feedback.  
- Prepare Firebase configuration and connect it with the app.  
- Begin implementing authentication and navigation structure.  
- Update documentation to reflect transition to Part 3.  

---

## Meeting — November 5, 2025  
**Duration:** 14 hours  
**Focus:** Implementing database structure and connecting UI with backend  

### Discussion Points
- Reviewed revised UML and CRC diagrams.  
- Finalized Firestore collections for Users, Events, Organizers, Waitlists, and Notifications.  
- Discussed data interactions between collections to support Entrant, Organizer, and Admin roles.  
- Planned implementation of core UI fragments and event-related functionality.  

### Decisions Made
- Approved finalized Firestore schema and entity relationships.  
- Confirmed modular fragment-based navigation.  
- Decided to connect all major UI pages to Firestore before adding additional features.  

### Action Items
- Connect authentication and event fragments to Firestore.  
- Implement Create Event, Global Events, My Events, and Profile pages.  
- Update backlog and schema documentation.  
- Prepare for integration testing in the next sprint.  

---

## Meeting — November 6, 2025  
**Duration:** 10 hours  
**Focus:** Implementing new Part 3 requirements and testing setup  

### Discussion Points
- Completed remaining UI pages and validated navigation flow.  
- Implemented:
  - Lottery system  
  - Notifications for selection results  
  - Invitation acceptance and rejection  
  - Waitlist join/leave functionality  
- Updated UML and CRC Cards to reflect implemented logic.  
- Began writing JUnit and Intent tests for critical features.  

### Decisions Made
- Approved final versions of UML, CRC, and Figma after feedback revisions.  
- Confirmed that all new Part 3 requirements were addressed in implementation.  
- Scheduled final testing and documentation for the next sprint.  

### Action Items
- Finalize testing for lottery, notifications, and waitlist functions.  
- Verify consistency between documentation and code implementation.  
- Continue writing and executing JUnit and Intent tests.  
- Prepare documentation updates for submission.  

---

## Meeting — November 7, 2025  
**Duration:** 7 hours  
**Focus:** Final testing, documentation, and submission preparation  

### Discussion Points
- Reviewed all implemented Part 3 features (lottery, notifications, invites, waitlists).  
- Conducted final testing phase using JUnit and Intent tests.  
- Organized and verified documentation for GitHub Wiki submission:
  - UML Diagram  
  - CRC Cards  
  - Figma Mockups  
  - Sprint Log  
  - Meeting Minutes  
- Confirmed repository readiness for submission.  

### Decisions Made
- All Part 3 features verified through testing.  
- Documentation finalized and linked on the Wiki.  
- Repository approved for final submission.  

### Action Items
- Perform one final functional verification.  
- Ensure all documentation and design files are included on the Wiki.  
- Prepare presentation materials and finalize submission package.  


## Sprint 5 Meeting — November 19, 2025

**Date:** November 19, 2025  
**Duration:** 8 hours  
**Attendees:** All team members

### Agenda

1. Review sprint objectives and priorities
2. Assign tasks for admin functionality
3. QR code scanning implementation
4. Notification system architecture
5. Event management features

### Key Discussions

#### Admin Functionality
- **Decision:** Implement comprehensive admin views including Browse Events, Browse Users, and Gallery management
- **Discussion:** Need for admin-specific toolbars and navigation flows
- **Action Items:**
  - Jai Ohri: Implement Browse Events and Browse Users views with filtering
  - Mihir Mukhi: Create gallery fragment adapter and implement admin deletion features
  - Tanush Das: Implement search filters for events pages

#### QR Code System
- **Decision:** Implement QR code generation and camera scanning for event check-in
- **Discussion:** Need for accurate scanning and proper navigation flow for organizers
- **Action Items:**
  - Avreet Kaurha: Implement QR code generation and camera scanning functionality
  - Aditya Anoop Nair: Create QR code testing suite

#### Notification System
- **Decision:** Build comprehensive notification infrastructure with opt-out capability
- **Discussion:** Privacy-first approach - notifications OFF by default
- **Action Items:**
  - Devansh Artwani: Build notification system infrastructure and model classes
  - Devansh Artwani: Wire notification display in Event Detail Fragment
  - Devansh Artwani: Implement organizer notification methods

#### Event Management
- **Decision:** Add CSV export functionality and lottery guidelines
- **Action Items:**
  - Devansh Artwani: Implement CSV export for enrolled entrants
  - Devansh Artwani: Create lottery guidelines dialog

#### User Management
- **Decision:** Implement delete profile functionality and user login retention
- **Action Items:**
  - Tanush Das: Implement delete profile functionality for entrants
  - Jai Ohri: Add user login retention feature

### Decisions Made

1. **Notification Default:** Notifications will be OFF by default (opt-out = true) for privacy
2. **Admin Features:** Prioritize admin views and deletion capabilities
3. **QR Code:** Focus on accuracy and user experience for scanning
4. **Testing:** Include testing for critical features (QR codes, navigation)

### Action Items

- [x] Implement admin Browse Events and Users views
- [x] Create gallery management for admins
- [x] Implement QR code generation and scanning
- [x] Build notification system infrastructure
- [x] Add CSV export functionality
- [x] Implement delete profile feature
- [x] Create QR code tests

### Next Steps

- Continue with UI improvements
- Fix any critical bugs discovered
- Prepare for next sprint planning

---

## Sprint 6 Meeting — November 20-21, 2025

**Date:** November 20-21, 2025  
**Duration:** 12 hours  
**Attendees:** All team members

### Agenda

1. UI/UX improvements and bug fixes
2. Event end date bug resolution
3. Profile management completion
4. Lottery system enhancements
5. Testing coverage expansion

### Key Discussions

#### UI/UX Improvements
- **Issue:** EntrantsFragment had duplicate heading and status bar spacing issues
- **Decision:** Fix all UI inconsistencies and improve overall user experience
- **Action Items:**
  - Pranav Shanker: Fix EntrantsFragment duplicate heading and status bar spacing
  - Pranav Shanker: Make EditEventFragment toolbar non-scrollable (fixed at top)
  - Pranav Shanker: Add light blue background tint to organizer action buttons
  - Pranav Shanker: Improve font sizes and text styling across event detail pages
  - Avreet Kaurha: Complete edit profile functionality with picture upload
  - Avreet Kaurha: Fix event end date bug

#### Critical Bug Fixes
- **Issue:** Event end date was resetting to start date
- **Decision:** Add separate eventEndDate field to Event model
- **Action Items:**
  - Avreet Kaurha: Fix event end date bug
  - Avreet Kaurha: Add eventEndDate field to Event model
  - Avreet Kaurha: Fix EditEventFragment to properly load and save end date

#### Event Features
- **Decision:** Implement maxEntrants limit and category system
- **Action Items:**
  - Tanush Das: Implement maxEntrants limit enforcement
  - Tanush Das: Add "Waitlist Full" button display
  - Tanush Das: Add category field to Event model with dropdown
  - Mihir Mukhi: Implement number of entrants display
  - Mihir Mukhi: Fix join waitlist bug

#### Lottery System
- **Decision:** Implement auto rerun and redraw functionality
- **Action Items:**
  - Tanush Das: Implement auto rerun lottery when winner declines
  - Jai Ohri: Add redraw lottery functionality

#### Testing
- **Decision:** Expand test coverage for notifications and lottery
- **Action Items:**
  - Aditya Anoop Nair: Add notification tests
  - Aditya Anoop Nair: Add lottery tests for EventService

### Decisions Made

1. **UI Consistency:** Standardize button styling with light blue background tint
2. **Event Dates:** Separate start and end dates are required
3. **Waitlist Limits:** Enforce maxEntrants limit with clear UI feedback
4. **Categories:** Add category system for better event organization
5. **Lottery:** Auto rerun when winner declines to improve user experience

### Action Items

- [x] Fix all UI/UX issues identified
- [x] Fix event end date bug
- [x] Complete profile management with picture upload
- [x] Implement maxEntrants limit enforcement
- [x] Add category system to events
- [x] Implement auto rerun lottery
- [x] Expand testing coverage

### Next Steps

- Plan geolocation feature implementation
- Review and test all UI improvements
- Prepare for geolocation sprint

---

## Sprint 7 Meeting — November 24-26, 2025

**Date:** November 24-26, 2025  
**Duration:** 10 hours  
**Attendees:** All team members

### Agenda

1. Geolocation feature planning
2. Google Maps SDK integration
3. Location capture and storage strategy
4. Map visualization requirements
5. Privacy and permissions handling

### Key Discussions

#### Geolocation Foundation
- **Decision:** Implement comprehensive geolocation system with Google Maps integration
- **Discussion:** Privacy-first approach - location tracking disabled by default, user must opt-in
- **Action Items:**
  - Pranav Shanker: Add location permissions to AndroidManifest
  - Pranav Shanker: Integrate Google Maps SDK, Location Services, and Places SDK
  - Pranav Shanker: Add joinLocation field to WaitingListEntry model
  - Pranav Shanker: Add locationTrackingEnabled preference to Users model
  - Pranav Shanker: Create LocationPermissionHelper utility class
  - Pranav Shanker: Create LocationService utility class

#### Session Location Management
- **Decision:** Auto-capture location on login without interrupting user flow
- **Discussion:** Store location in session, clear on logout for privacy
- **Action Items:**
  - Pranav Shanker: Implement auto-capture location on login (no dialog)
  - Pranav Shanker: Create SessionLocationManager for session-based storage
  - Pranav Shanker: Update EventService to use session location on waitlist join
  - Pranav Shanker: Implement location clearing on logout

#### Event Creation with Location
- **Decision:** Add address autocomplete and geolocation toggle for events
- **Action Items:**
  - Pranav Shanker: Add address autocomplete using Google Places SDK
  - Pranav Shanker: Enable/disable geolocation toggle in event creation
  - Pranav Shanker: Handle legacy events without location data (show "Unknown")

#### Map Visualization
- **Decision:** Create interactive maps showing entrant locations and event venue
- **Discussion:** Use different marker colors to distinguish entrants (blue) from event (red)
- **Action Items:**
  - Pranav Shanker: Create EntrantsMapFragment with interactive Google Maps
  - Pranav Shanker: Add map navigation from EntrantsFragment
  - Pranav Shanker: Implement map marker display logic
  - Pranav Shanker: Add embedded map view to event detail page
  - Pranav Shanker: Add location chip/tag to event cards

#### Documentation
- **Decision:** Create comprehensive documentation for geolocation feature
- **Action Items:**
  - Pranav Shanker: Create geolocation implementation progress documentation
  - Pranav Shanker: Add API key setup instructions
  - Pranav Shanker: Create debugging and setup guide
  - Pranav Shanker: Document requirements changes

### Decisions Made

1. **Privacy First:** Location tracking disabled by default, user must opt-in
2. **Session-Based:** Location captured on login, stored in session, cleared on logout
3. **No Interruption:** Auto-capture location without dialog to improve UX
4. **Legacy Support:** Handle events without location data gracefully
5. **Visual Distinction:** Use color-coded markers (blue for entrants, red for event)

### Action Items

- [x] Integrate Google Maps SDK and Location Services
- [x] Implement location capture and storage
- [x] Create map visualization features
- [x] Add address autocomplete for event creation
- [x] Create comprehensive documentation
- [x] Test geolocation features thoroughly

### Next Steps

- Merge geolocation feature into main branch
- Fix any integration issues
- Add testing for geolocation features
- Finalize documentation

---

## Sprint 8 Meeting — November 30, 2025

**Date:** November 30, 2025  
**Duration:** 8 hours  
**Attendees:** All team members

### Agenda

1. Geolocation feature integration and merge
2. Critical bug fixes
3. Testing coverage expansion
4. Documentation finalization
5. New feature implementations

### Key Discussions

#### Geolocation Integration
- **Status:** 22 commits ready for merge into main branch
- **Decision:** Merge geolocation maps feature (PR #138)
- **Issues Found:**
  - CSV export and map display functionality needed fixes
  - Location tag bug discovered
  - Event status bug related to geolocation toggle
- **Action Items:**
  - Pranav Shanker: Merge geolocation maps feature into main
  - Devansh Artwani: Fix CSV export and show map functionality
  - Jai Ohri: Fix location tag bug
  - Mihir Mukhi: Fix event status bug

#### Bug Fixes
- **Priority:** Fix critical bugs affecting user experience
- **Issues Identified:**
  - Notification bug for entrants
  - Lottery re-run functionality broken
  - New entry after lottery drawal bug
  - Event status bug (multiple iterations needed)
- **Action Items:**
  - Tanush Das: Fix notification bug for entrants
  - Tanush Das: Fix lottery re-run functionality
  - Devansh Artwani: Fix new entry after lottery drawal bug
  - Mihir Mukhi: Fix event status bug (multiple iterations)

#### New Features
- **Decision:** Implement cancel entrant functionality and admin delete user
- **Action Items:**
  - Tanush Das: Implement cancel entrant invitation functionality
  - Tanush Das: Add cancel button to entrant card layout
  - Jai Ohri: Implement admin delete user functionality
  - Jai Ohri: Add UI registration form improvements

#### Testing
- **Decision:** Expand test coverage for all new features
- **Action Items:**
  - Aditya Anoop Nair: Add notification tests
  - Aditya Anoop Nair: Add lottery tests for EventService
  - Aditya Anoop Nair: Add geolocation-based tests

#### Documentation
- **Decision:** Finalize all documentation including Javadocs, UML, and CRC
- **Action Items:**
  - Avreet Kaurha: Create Javadocs for remaining classes
  - Aditya Anoop Nair: Update UML source file and diagram
  - Aditya Anoop Nair: Update CRC source file and image file

### Decisions Made

1. **Merge Strategy:** Merge geolocation feature first, then fix integration issues
2. **Bug Priority:** Critical bugs affecting core functionality take priority
3. **Feature Scope:** Cancel entrant and admin delete user are high priority
4. **Testing:** All new features must have test coverage
5. **Documentation:** Complete all documentation before sprint end

### Action Items

- [x] Merge geolocation feature into main branch
- [x] Fix all critical bugs identified
- [x] Implement cancel entrant functionality
- [x] Implement admin delete user functionality
- [x] Add comprehensive test coverage
- [x] Complete all documentation

### Pull Requests Merged

- PR #138: Feature/geolocation maps (Blackruffians)
- PR #139: fix csv and show map (Devansh8321)
- PR #140: Delete user functionality (jaiohri, mihir1708)
- PR #141: Bugs/locationtag (Tanushdas22, jaiohri)
- PR #142: Lottery tests added (AdityaAnoop3)
- PR #143: UML source file and Diagram file updated (AdityaAnoop3)
- PR #144: Created javadocs for remaining classes (avreet-14)
- PR #145: Added ui registration form (jaiohri)
- PR #146: Notification bug fixed (Tanushdas22)
- PR #147: CRC source file and Image file updated (AdityaAnoop3)
- PR #148: fix new entry after lottery drawal (Devansh8321)
- PR #149: Re run fixed (Tanushdas22)
- PR #150: Feature/cancelentrant (Tanushdas22, mihir1708)
- PR #151: geolocation based tests added (AdityaAnoop3)

### Next Steps

- Final testing of all integrated features
- Code review and cleanup
- Prepare for project submission
- Document any remaining issues

---

## Summary of All Sprints (November 19-30, 2025)

### Overall Achievements

1. **Admin Functionality:** Complete suite of admin features including event/user browsing, gallery management, and deletion capabilities
2. **QR Code System:** Full QR code generation and scanning functionality with testing
3. **Notification System:** Comprehensive notification infrastructure with privacy-first opt-out
4. **UI/UX Improvements:** Major improvements to user interface consistency and user experience
5. **Geolocation System:** Complete geolocation and map visualization system with Google Maps integration
6. **Event Management:** Enhanced event features including categories, limits, and lottery improvements
7. **Testing:** Expanded test coverage for critical features
8. **Documentation:** Complete documentation including Javadocs, UML, and CRC diagrams

### Key Metrics

- **Total Sprints:** 4
- **Total Duration:** 38 hours
- **Total Pull Requests:** 15+ merged
- **Total Commits:** 50+ commits
- **Features Delivered:** 20+ major features
- **Bugs Fixed:** 15+ critical bugs

### Team Collaboration

- **Code Reviews:** Managed by Jai Ohri and Tanush Das
- **PR Management:** Coordinated through GitHub with proper review process
- **Documentation:** Distributed across team members
- **Testing:** Led by Aditya Anoop Nair
- **Feature Development:** Distributed based on expertise and availability

### Lessons Learned

1. **Privacy First:** User privacy should be prioritized (notifications and location tracking opt-in)
2. **Testing Early:** Comprehensive testing prevents integration issues
3. **Documentation:** Good documentation helps with feature integration and maintenance
4. **Code Reviews:** Proper PR review process catches bugs early
5. **Iterative Fixes:** Some bugs require multiple iterations to fully resolve

---

**Document Prepared By:** Team Arcane  
**Last Updated:** November 30, 2025

