Purpose: Detail the structure and components of the app, both frontend and backend.

Architecture Diagram. Visual representation of the system architecture, showing the interaction between different components.

Frontend Architecture. Overview of the frontend structure, major components, and libraries used.

Backend Architecture.  Overview of the backend structure, including the server, database, and third-party services.

FindaSpot uses a client-to-cloud architecture. The FlutterFlow application provides the user interface, and Firebase supplies managed backend services. This separation allows users to interact with the same shared parking reports without requiring the team to maintain a dedicated application server.

Frontend architecture
The application is developed visually in FlutterFlow and runs as a Flutter/Dart client. The interface is divided into reusable screens and user actions, rather than a collection of separate applications.

<div><div><div>
creen / component | Responsibility
-- | --
Welcome, Create Account, Sign In | Entry point and authentication
Profile Setup | Collects name, parking pass type and alert preferences before registration is completed
Map Screen | Displays campus lot markers with a report action
Report panel | Accepts a lot selection and an observed fullness percentage
Community Feed | Lists user reports, timestamps, lot names and community feedback; includes a lot filter
Lot Statistics | Displays occupancy estimates by lot and a favorites control
Update Profile | Manages profile details, parking pass selection, notifications and sign-out
Public Profile | Displays another user's reliability and recent reported spots

</div></div></div><p>The bottom navigation bar provides access to the map, community feed, lot statistics and profile. FlutterFlow actions connect controls to navigation, Firebase Authentication, Firestore queries/writes and callable functions. Form fields, the report slider, dropdowns, selected lot and filter state are managed in the client. The Google Maps widget displays lot coordinates documented as <code dir="ltr">lotLocations.cords</code>.</p><h2>Backend architecture</h2><ul><li><strong>Firebase Authentication:</strong> Authenticates users and associates activity with a unique account identifier.</li><li><strong>Cloud Firestore:</strong> Stores <code dir="ltr">users</code>, <code dir="ltr">userReport</code>, <code dir="ltr">lotLocations</code>, <code dir="ltr">mapInteractions</code>, <code dir="ltr">notifications</code> and documented metrics collections. Reports reference their author with <code dir="ltr">userRef</code>.</li><li><strong>Cloud Functions:</strong> JavaScript server-side functions calculate onboarding completion and NPS, compute average parking status, send alerts when reports are created, and periodically remove reports that are more than two hours old.</li><li><strong>Cloud Messaging:</strong> Delivers notifications to registered device tokens based on lot and time preferences.</li><li><strong>Cloud Storage:</strong> Supports image storage for user profiles.</li><li><strong>Analytics / Remote Config / A/B Testing:</strong> Support measurement and the documented welcome-screen text experiment.</li></ul>