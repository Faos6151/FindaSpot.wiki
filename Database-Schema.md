# Database Schema

## Purpose

Documents the Firestore database structure used in the application, detailing the collections, fields, data types, and relationships that manage user information, parking activity, map interactions, notifications, and lot locations.

## Collections and Documents

### UserReport Collection

- **Fields**:
  - `location`: String
  - `timestamp`: DateTime
  - `userRef`: Doc Reference (users)
  - `parkingStatus`: Double
  - `expireAt`: DateTime

### MapInteractions Collection

- **Fields**:
  - `timestamp`: DateTime
  - `type`: String

### Notifications Collection

- **Fields**:
  - `uid`: String
  - `lots`: String
  - `customLotNotifications`: Boolean
  - `beginTime`: String
  - `endTime`: String

### Users Collection

- **Fields**:
  - `email`: String
  - `display_name`: String
  - `photo_url`: Image Path
  - `uid`: String
  - `created_time`: DateTime
  - `phone_number`: String
  - `parking_pass`: String
  - `display_name_last`: String
  - `finished_onboarding`: Boolean
  - `NPS`: Integer
  - `login_count`: Integer
  - `onboardingStarted`: Boolean
  - `map_CTR`: Integer
  - `lots`: String
  - `beginTime`: DateTime
  - `endTime`: DateTime

### LotLocations Collection

- **Fields**:
  - `name`: String
  - `description`: String
  - `cords`: Lat Lng

## Relationships

### UserReport to Users

- One-to-Many relationship (based on the user reference field)
- The `userRef` field references a document in the Users collection.
- Connects parking reports with the user who submitted them.

### Notifications to Users

- The `uid` field stores a String identifier.
- The `lots` field stores a String representing the associated lot information.
- No document reference relationship is explicitly defined in the current schema.

### MapInteractions

- Stores map interaction records.
- Each record contains a timestamp and interaction type.
- No document reference relationship is explicitly defined in the current schema.

### LotLocations

- Stores parking lot location information.
- The `cords` field contains latitude and longitude coordinates.
- Each record includes a name and description for the location.

## JSON Schema

```json
{
  "userReport": {
    "location": "string",
    "timestamp": "datetime",
    "userRef": "reference (users)",
    "parkingStatus": "double",
    "expireAt": "datetime"
  },
  "mapInteractions": {
    "timestamp": "datetime",
    "type": "string"
  },
  "notifications": {
    "uid": "string",
    "lots": "string",
    "customLotNotifications": "boolean",
    "beginTime": "string",
    "endTime": "string"
  },
  "users": {
    "email": "string",
    "display_name": "string",
    "photo_url": "image_path",
    "uid": "string",
    "created_time": "datetime",
    "phone_number": "string",
    "parking_pass": "string",
    "display_name_last": "string",
    "finished_onboarding": "boolean",
    "NPS": "integer",
    "login_count": "integer",
    "onboardingStarted": "boolean",
    "map_CTR": "integer",
    "lots": "string",
    "beginTime": "datetime",
    "endTime": "datetime"
  },
  "lotLocations": {
    "name": "string",
    "description": "string",
    "cords": "lat_lng"
  }
}
```