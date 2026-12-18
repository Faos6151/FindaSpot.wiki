Purpose: Detail the structure and components of the app, both frontend and backend.

Architecture Diagram. Visual representation of the system architecture, showing the interaction between different components.

Frontend Architecture. Overview of the frontend structure, major components, and libraries used.

Backend Architecture.  Overview of the backend structure, including the server, database, and third-party services.

FindaSpot uses a client-to-cloud architecture. The FlutterFlow application provides the user interface, and Firebase supplies managed backend services. This separation allows users to interact with the same shared parking reports without requiring the team to maintain a dedicated application server.

flowchart TD
    U["URI driver"] --> C["FlutterFlow / Flutter client"]
    C --> A["Firebase Authentication"]
    A -->|"Auth state and UID"| C
    C -->|"Read and write app records"| D[("Cloud Firestore")]
    C -->|"Show map and lot markers"| M["Google Maps"]
    C -->|"Profile images"| S["Firebase Storage"]
    C -->|"Callable: getAverageParkingStatus"| F["Cloud Functions"]
    D -->|"Report creation / user changes"| F
    F -->|"Read reports; write aggregates; delete stale reports"| D
    T["Hourly scheduled trigger"] --> F
    F -->|"Matching recipients"| P["Firebase Cloud Messaging"]
    P -->|"Parking report notification"| C
    C -->|"Usage events"| N["Firebase Analytics"]
    R["Remote Config / A/B Testing"] -->|"Welcome text variant"| C

</p><h2>Frontend Architecture</h2>
The application is developed visually in FlutterFlow and runs as a Flutter/Dart client. The interface is divided into reusable screens and user actions, rather than a collection of separate applications.


</div></div></div><p>The bottom navigation bar provides access to the map, community feed, lot statistics and profile. FlutterFlow actions connect controls to navigation, Firebase Authentication, Firestore queries/writes and callable functions. Form fields, the report slider, dropdowns, selected lot and filter state are managed in the client. The Google Maps widget displays lot coordinates documented as <code dir="ltr">lotLocations.cords</code>.</p><h2>Backend architecture</h2><ul><li><strong>Firebase Authentication:</strong> Authenticates users and associates activity with a unique account identifier.</li><li><strong>Cloud Firestore:</strong> Stores <code dir="ltr">users</code>, <code dir="ltr">userReport</code>, <code dir="ltr">lotLocations</code>, <code dir="ltr">mapInteractions</code>, <code dir="ltr">notifications</code> and documented metrics collections. Reports reference their author with <code dir="ltr">userRef</code>.</li><li><strong>Cloud Functions:</strong> JavaScript server-side functions calculate onboarding completion and NPS, compute average parking status, send alerts when reports are created, and periodically remove reports that are more than two hours old.</li><li><strong>Cloud Messaging:</strong> Delivers notifications to registered device tokens based on lot and time preferences.</li><li><strong>Cloud Storage:</strong> Supports image storage for user profiles.</li><li><strong>Analytics / Remote Config / A/B Testing:</strong> Support measurement and the documented welcome-screen text experiment.</li></ul>