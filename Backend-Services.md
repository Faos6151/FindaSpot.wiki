# Backend Services Documentation
 
## Purpose
 
This document details the configuration and usage of the backend services integrated into the app (Find a Spot). These services include Authentication, Cloud Functions, Database Security, Metrics/Analytics, A/B Testing, Remote Configuration, and Push Notifications.
 
## Table of Contents
 
- [Authentication](#authentication)
- [Cloud Functions](#cloud-functions)
- [Database Security](#database-security)
- [Metrics/Analytics](#metricsanalytics)
- [A/B Testing](#ab-testing)
- [Remote Configuration](#remote-configuration)
- [Other Services](#other-services)
 
---
 
## Authentication
 
**Purpose:** Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.
 
### Configuration
 
Firebase Authentication is used, with FlutterFlow managing the client-side integration.
 
### Authentication Methods
 
- **Email/Password:** Users can register, log in, and manage their accounts with an email address and password.
- **Google:** Users can sign in with their Google account.
 
### Custom Authentication Rules
 
No custom authentication rules are specified beyond the standard Firebase Authentication methods. Authentication state is used by the Firestore and Storage security rules (see [Database Security](#database-security)).
 
---
 
## Cloud Functions
 
**Purpose:** Overview of the Cloud Functions used in the app, including their triggers, code, and deployment.
 
### Summary
 
| Function | Trigger | Purpose |
|---|---|---|
| `calculateAppOCR` | Firestore `onWrite` on `users/{userId}` | Calculates the onboarding completion rate |
| `calculateAppNPS` | Firestore `onWrite` on `users/{userId}` | Calculates the Net Promoter Score |
| `notif` | Firestore `onDocumentCreated` on `userReport/{reportId}` | Sends push notifications for new parking reports |
| `deleteOldUserReports` | Scheduled (Pub/Sub), every 1 hour | Deletes parking reports older than 2 hours |
| `getAverageParkingStatus` | HTTPS callable | Returns the average parking availability for a lot |
 
### Deployment
 
FlutterFlow initializes Firebase Admin automatically, so `admin.initializeApp()` is intentionally omitted from the code below. Functions are deployed through FlutterFlow's Firebase integration.
 
---
 
### 1. `calculateAppOCR`
 
Calculates the **Onboarding Completion Rate (OCR)**.
 
- **Trigger:** Any write (create, update, delete) to a document in `users`
- **Behavior:** Ignores writes that are not a user creation, a user deletion, or a change to `finished_onboarding`. Otherwise counts all users and users with `finished_onboarding == true`, then computes the percentage.
- **Output:** Writes to `app_statistics/onboarding`: `totalUsers`, `totalCompletedOnboarding`, `onboardingCompletionRatePercentage`, `lastUpdated`
 
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
 
// FlutterFlow initializes Firebase Admin automatically.
 
exports.calculateAppOCR = functions.firestore
  .document('users/{userId}')
  .onWrite(async (change, context) => {
 
    // Get document data before and after the change
    const before = change.before.exists ? change.before.data() : null;
    const after = change.after.exists ? change.after.data() : null;
 
    // Extract onboarding completion states
    const oldFinished = before?.finished_onboarding;
    const newFinished = after?.finished_onboarding;
 
    // Check whether a user was created or deleted
    const userCreated = !change.before.exists && change.after.exists;
    const userDeleted = change.before.exists && !change.after.exists;
 
    // Ignore updates unrelated to onboarding completion
    if (
      !userCreated &&
      !userDeleted &&
      oldFinished === newFinished
    ) {
      return null;
    }
 
    // Reference users collection
    const usersCollection = admin.firestore().collection('users');
 
    // Count ALL registered users
    const totalUsersQuery = usersCollection.count();
 
    // Count users who completed onboarding
    const totalCompletedQuery = usersCollection
      .where('finished_onboarding', '==', true)
      .count();
 
    // Execute both counting queries simultaneously
    const [usersSnapshot, completedSnapshot] = await Promise.all([
      totalUsersQuery.get(),
      totalCompletedQuery.get()
    ]);
 
    // Extract counts
    const totalUsers = usersSnapshot.data().count;
    const totalCompleted = completedSnapshot.data().count;
 
    // Calculate onboarding completion percentage
    const onboardingCompletionRate = totalUsers > 0
      ? parseFloat(((totalCompleted / totalUsers) * 100).toFixed(2))
      : 0;
 
    // Store aggregate statistics
    await admin.firestore()
      .collection('app_statistics')
      .doc('onboarding')
      .set({
        totalUsers: totalUsers,
        totalCompletedOnboarding: totalCompleted,
        onboardingCompletionRatePercentage: onboardingCompletionRate,
        lastUpdated: admin.firestore.FieldValue.serverTimestamp()
      });
 
    console.log(
      `OCR updated: ${onboardingCompletionRate}% ` +
      `(Total Users: ${totalUsers}, Completed: ${totalCompleted})`
    );
 
    return null;
  });
```
 
---
 
### 2. `calculateAppNPS`
 
Calculates the app's **Net Promoter Score (NPS)**.
 
- **Trigger:** Any write to a document in `users`
- **Behavior:** Exits early if the user's `NPS` field did not change. Otherwise counts valid responses (0-10), promoters (9-10), and detractors (0-6). Passives (7-8) are derived from the difference.
- **Formula:** `NPS = round(((promoters - detractors) / totalResponses) * 100)` (range -100 to +100)
- **Output:** Writes to `app_statistics/nps`: `promoters`, `passives`, `detractors`, `totalResponses`, `npsScore`, `lastUpdated`
 
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
 
// FlutterFlow initializes Firebase Admin automatically.
 
exports.calculateAppNPS = functions.firestore
  .document('users/{userId}')
  .onWrite(async (change, context) => {
 
    // Get document data before and after the change
    const before = change.before.exists
      ? change.before.data()
      : null;
 
    const after = change.after.exists
      ? change.after.data()
      : null;
 
    // Get the user's NPS score
    const oldScore = before?.NPS;
    const newScore = after?.NPS;
 
    // Ignore changes unrelated to NPS
    if (oldScore === newScore) {
      return null;
    }
 
    // Reference users collection
    const users = admin.firestore().collection('users');
 
    // Count all valid NPS responses (0-10)
    const totalQuery = users
      .where('NPS', '>=', 0)
      .where('NPS', '<=', 10)
      .count();
 
    // Count promoters (9-10)
    const promoterQuery = users
      .where('NPS', '>=', 9)
      .where('NPS', '<=', 10)
      .count();
 
    // Count detractors (0-6)
    const detractorQuery = users
      .where('NPS', '>=', 0)
      .where('NPS', '<=', 6)
      .count();
 
    // Execute queries simultaneously
    const [total, promoters, detractors] = await Promise.all([
      totalQuery.get(),
      promoterQuery.get(),
      detractorQuery.get()
    ]);
 
    // Extract counts
    const totalResponses = total.data().count;
    const promoterCount = promoters.data().count;
    const detractorCount = detractors.data().count;
 
    // Calculate passive responses (7-8)
    const passiveCount =
      totalResponses - promoterCount - detractorCount;
 
    // Calculate overall NPS (-100 to +100)
    const npsScore = totalResponses === 0
      ? 0
      : Math.round(((promoterCount - detractorCount) / totalResponses) * 100);
 
    // Store aggregate statistics in Firestore
    await admin.firestore()
      .collection('app_statistics')
      .doc('nps')
      .set({
        promoters: promoterCount,
        passives: passiveCount,
        detractors: detractorCount,
        totalResponses: totalResponses,
        npsScore: npsScore,
        lastUpdated: admin.firestore.FieldValue.serverTimestamp()
      });
 
    console.log('App NPS updated:', npsScore);
 
    return null;
  });
```
 
---
 
### 3. `notif` (Push Notifications)
 
Sends a push notification to relevant users whenever a new parking report is posted.
 
- **Trigger:** A new document is created in `userReport` (region `us-central1`)
- **Behavior:**
  1. Gathers FCM tokens from every user's `fcm_tokens` subcollection, skipping the report's author.
  2. Loads each user's notification preferences: `lots`, `beginTime`, and `endTime`.
  3. Keeps only users whose preferences match: the report's lot is one of their selected lots (or none are selected), and the current time in `America/New_York` is inside their notification window. Windows that cross midnight are supported.
  4. Builds the message from the report's `location` and `parkingStatus`.
  5. Sends in batches of 500, which is FCM's per-call limit.
- **Output:** A notification titled "New Feed Post!" that opens `LandingScreen`
 
```javascript
const { onDocumentCreated } = require("firebase-functions/v2/firestore");
const { getFirestore } = require("firebase-admin/firestore");
const { getMessaging } = require("firebase-admin/messaging");
 
const TIME_ZONE = "America/New_York";
 
// ---------- Helpers ----------
 
function normalize(value) {
  return String(value ?? "").trim().toLowerCase();
}
 
// Accepts an array of lot names, a single lot name string, or nothing.
function toLotList(lots) {
  if (Array.isArray(lots)) {
    return lots.map(normalize).filter((l) => l.length > 0);
  }
  if (typeof lots === "string" && lots.trim() !== "") {
    return [normalize(lots)];
  }
  return [];
}
 
// Converts a Firestore Timestamp or JS Date to minutes since midnight
// in America/New_York. Only the time of day is used; the date is ignored.
// Returns null if the value is missing or not a date.
function toMinutesOfDay(value) {
  if (!value) return null;
 
  let date;
  if (typeof value.toDate === "function") {
    date = value.toDate();
  } else if (value instanceof Date) {
    date = value;
  } else {
    return null;
  }
 
  if (isNaN(date.getTime())) return null;
  return currentMinutes(date);
}
 
// Minutes since midnight in the parking lot's time zone (defaults to now).
function currentMinutes(date = new Date()) {
  const parts = new Intl.DateTimeFormat("en-US", {
    timeZone: TIME_ZONE,
    hour: "numeric",
    minute: "numeric",
    hourCycle: "h23",
  }).formatToParts(date);
 
  const hours = parseInt(parts.find((p) => p.type === "hour").value, 10) % 24;
  const minutes = parseInt(parts.find((p) => p.type === "minute").value, 10);
  return hours * 60 + minutes;
}
 
// Handles windows that cross midnight, such as 10 PM to 6 AM.
function isWithinWindow(now, begin, end) {
  if (begin === end) return true; // Same start and end: treat as all day
  if (begin < end) return now >= begin && now <= end;
  return now >= begin || now <= end; // Overnight window
}
 
// Decides whether a single user should receive this report.
function shouldNotify(prefs, reportLot, now) {
  const lots = toLotList(prefs.lots);
  if (lots.length > 0 && !lots.includes(reportLot)) return false;
 
  const begin = toMinutesOfDay(prefs.beginTime);
  const end = toMinutesOfDay(prefs.endTime);
  if (begin === null || end === null) return true; // No window set: all times
 
  return isWithinWindow(now, begin, end);
}
 
// ---------- Cloud Function ----------
 
exports.notif = onDocumentCreated(
  {
    document: "userReport/{reportId}",
    region: "us-central1",
  },
  async (event) => {
    const snapshot = event.data;
    if (!snapshot) return null;
 
    const postData = snapshot.data();
    const db = getFirestore();
    const reportLot = normalize(postData.location);
    const authorPath = postData.userRef ? postData.userRef.path : null;
    const now = currentMinutes();
 
    // 1. Group FCM tokens by their owning user, skipping the author
    const tokensSnapshot = await db.collectionGroup("fcm_tokens").get();
    const tokensByUser = new Map();
 
    tokensSnapshot.forEach((doc) => {
      const userRef = doc.ref.parent.parent;
      if (!userRef) return;
      if (authorPath && userRef.path === authorPath) return;
 
      const fcmToken = doc.data()?.fcm_token;
      if (!fcmToken) return;
 
      if (!tokensByUser.has(userRef.path)) {
        tokensByUser.set(userRef.path, { ref: userRef, tokens: [] });
      }
      tokensByUser.get(userRef.path).tokens.push(fcmToken);
    });
 
    if (tokensByUser.size === 0) {
      console.log("No users with FCM tokens found.");
      return null;
    }
 
    // 2. Load each user's preferences (lots, beginTime, endTime)
    const userRefs = [...tokensByUser.values()].map((u) => u.ref);
    const userSnaps = await db.getAll(...userRefs);
    const prefsByPath = new Map(
      userSnaps.map((s) => [s.ref.path, s.exists ? s.data() : {}])
    );
 
    // 3. Keep only tokens belonging to users whose preferences match
    const tokens = new Set();
    for (const [path, entry] of tokensByUser) {
      const prefs = prefsByPath.get(path) || {};
      if (shouldNotify(prefs, reportLot, now)) {
        entry.tokens.forEach((t) => tokens.add(t));
      }
    }
 
    const tokenList = [...tokens];
    console.log(
      `Matched ${tokenList.length} token(s) out of ${tokensByUser.size} user(s).`
    );
 
    if (tokenList.length === 0) return null;
 
    // 4. Build the notification
    const location = postData.location || "Unknown Location";
    const parkingStatus = postData.parkingStatus;
    const notificationBody =
      parkingStatus !== undefined && parkingStatus !== null
        ? `New update at ${location}: ${parkingStatus}% availability.`
        : `Someone just posted a new update at ${location}!`;
 
    // 5. Send in batches of 500 (FCM's per-call limit)
    const messaging = getMessaging();
    for (let i = 0; i < tokenList.length; i += 500) {
      const batch = tokenList.slice(i, i + 500);
      try {
        const response = await messaging.sendEachForMulticast({
          tokens: batch,
          notification: {
            title: "New Feed Post!",
            body: notificationBody,
          },
          data: {
            initialPageName: "LandingScreen",
          },
          android: {
            priority: "high",
            notification: { sound: "default" },
          },
        });
 
        console.log(
          `FCM Result -> Success: ${response.successCount}, Failed: ${response.failureCount}`
        );
        response.responses.forEach((resp, idx) => {
          if (!resp.success) {
            console.error(`Token[${idx}] failed:`, resp.error);
          }
        });
      } catch (error) {
        console.error("Error sending multicast message:", error);
      }
    }
 
    return null;
  }
);
```
 
---
 
### 4. `deleteOldUserReports`
 
Keeps the feed current by removing stale parking reports.
 
- **Trigger:** Scheduled with Pub/Sub, every 1 hour
- **Behavior:** Queries `userReport` for documents whose `timestamp` is more than 2 hours old and deletes them in a single batch
- **Output:** Logs the number of deleted reports
 
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
 
// admin.initializeApp() is omitted because FlutterFlow handles it automatically
 
const db = admin.firestore();
 
exports.deleteOldUserReports = functions.pubsub
  .schedule('every 1 hours')
  .onRun(async (context) => {
    try {
      // Calculate the cutoff time (2 hours ago)
      const twoHoursAgo = new Date(Date.now() - 2 * 60 * 60 * 1000);
 
      // Query for documents older than 2 hours using your 'timestamp' field
      const snapshot = await db.collection("userReport")
        .where("timestamp", "<", twoHoursAgo)
        .get();
 
      if (snapshot.empty) {
        console.log("No expired reports found.");
        return null;
      }
 
      // Delete documents in a batch for efficiency
      const batch = db.batch();
      snapshot.docs.forEach((doc) => {
        batch.delete(doc.ref);
      });
 
      await batch.commit();
      console.log(`Successfully deleted ${snapshot.size} expired reports.`);
      return null;
    } catch (error) {
      console.error("Error deleting old user reports:", error);
      return null;
    }
  });
```
 
---
 
### 5. `getAverageParkingStatus`
 
Returns the average parking availability for a given lot.
 
- **Trigger:** HTTPS callable, called from FlutterFlow with a `location` parameter
- **Behavior:** Queries `userReport` for documents matching `location`, averages their numeric `parkingStatus` values, and normalizes the result to a decimal between `0.0` and `1.0` for use in a progress indicator
- **Returns:** A number from `0.0` to `1.0`, or `0.0` if no location is given or no reports exist
 
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
// To avoid deployment errors, do not call admin.initializeApp() in your code
 
exports.getAverageParkingStatus = functions.https.onCall(async (data, context) => {
  // Extract the location parameter passed from FlutterFlow
  const targetLocation = data.location;
 
  if (!targetLocation) {
    return 0.0;
  }
 
  try {
    // Query Firestore for documents matching the location
    const snapshot = await admin.firestore()
      .collection('userReport')
      .where('location', '==', targetLocation)
      .get();
 
    if (snapshot.empty) {
      return 0.0;
    }
 
    let sum = 0;
    let count = 0;
 
    snapshot.forEach(doc => {
      const reportData = doc.data();
      // Ensure parkingStatus exists and is a number
      if (reportData.parkingStatus !== undefined && reportData.parkingStatus !== null) {
        sum += Number(reportData.parkingStatus);
        count++;
      }
    });
 
    if (count === 0) {
      return 0.0;
    }
 
    // Calculate the raw average (e.g., 85 or 50)
    const average = sum / count;
 
    // Normalize percentage to a decimal between 0.0 and 1.0 for the progress indicator
    const normalizedAverage = average > 1.0 ? average / 100.0 : average;
 
    // Return the normalized decimal average
    return normalizedAverage;
 
  } catch (error) {
    console.error("Error calculating average parking status: ", error);
    return 0.0;
  }
});
```
 
---
 
## Database Security
 
**How/where it is set:** Security rules are written in the Firebase Console (Firestore Database → Rules, and Storage → Rules) and are also managed through FlutterFlow's Firebase integration.
 
### Firestore Rules Summary
 
| Collection | Create | Read | Update | Delete |
|---|---|---|---|---|
| `mapInteractions` | Anyone | Anyone | Anyone | No |
| `userReport` | Anyone | Anyone | Anyone | No |
| `map_interactions` | Authenticated users (`type` must be `view` or `click`) | No | No | No |
| `metrics` | No | Anyone | No | No |
| `notifications` | Anyone | Authenticated | Authenticated | No |
| `users` | Anyone | Authenticated | Authenticated | No |
| `users/{id}/fcm_tokens` | Owner only | Owner only | Owner only | Owner only |
| `lotLocations` | Anyone | Anyone | Anyone | No |
| `ff_user_push_notifications` | Authenticated sender only | No | No | No |
| `ff_push_notifications` | Anyone | No | No | No |
| All other documents | FlutterFlow development account only (`firebase@flutterflow.io`) | | | |
 
**Notes**
 
- `delete` is blocked on every client-facing collection. Old reports are removed only by the scheduled Cloud Function (see [`deleteOldUserReports`](#4-deleteolduserreports)), which runs with Admin privileges and bypasses these rules.
- The Cloud Functions write aggregate results to `app_statistics` using Admin privileges. No client rule is defined for that collection.
- The `fcm_tokens` subcollection is required so FlutterFlow can save each device's push notification token, and it is limited to the owning user.
- The rule for `firebase@flutterflow.io` is a FlutterFlow development bypass.
 
### Firestore Rules
 
```
rules_version = '2';
 
service cloud.firestore {
  match /databases/{database}/documents {
 
    // 1. Map Interactions Collection
    match /mapInteractions/{document} {
      allow create, read, update: if true;
      allow delete: if false;
    }
 
    // 2. User Reports Collection (Fixed to allow updates)
    match /userReport/{document} {
      allow create, read, update: if true;
      allow delete: if false;
    }
 
    // 3. Raw map interactions log
    match /map_interactions/{docId} {
      allow create: if request.auth != null
                    && request.resource.data.type in ['view', 'click'];
      allow read, update, delete: if false;
    }
 
    // 4. Aggregated CTR metrics
    match /metrics/{docId} {
      allow read: if true;
      allow create, update, delete: if false;
    }
 
    // 5. Notifications Collection
    match /notifications/{document} {
      allow create: if true;
      allow read: if request.auth != null;
      allow update: if request.auth != null;
      allow delete: if false;
    }
 
    // 6. FlutterFlow Development Bypass
    match /{document=**} {
      allow read, write: if request.auth != null && request.auth.token.email.matches("firebase@flutterflow.io");
    }
 
    // 7. Users Collection
    match /users/{document} {
      allow create: if true;
      allow read: if request.auth != null;
      allow update: if request.auth != null;
      allow delete: if false;
 
      // REQUIRED: Allows FlutterFlow to save the phone's push notification token
      match /fcm_tokens/{tokenId} {
        allow read, create, update, delete: if request.auth != null && request.auth.uid == document;
      }
    }
 
    // 8. Lot Locations Collection
    match /lotLocations/{document} {
      allow create, read, update: if true;
      allow delete: if false;
    }
 
    // 9. FlutterFlow Push Notification Collections
    match /ff_user_push_notifications/{id} {
      allow read, update, delete: if false;
      allow create: if /databases/$(database)/documents/users/$(request.auth.uid) == request.resource.data.sender;
    }
 
    match /ff_push_notifications/{id} {
      allow read, update, delete: if false;
      allow create: if true;
    }
  }
}
```
 
### Storage Rules
 
Logged-in users can read and write files in Cloud Storage, such as profile photos. Unauthenticated users have no access.
 
```
rules_version = '2';
 
service firebase.storage {
  match /b/{bucket}/o {
    // Allows logged-in users to read/write files (like profile photos)
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
 
---
 
## Metrics/Analytics
 
**Purpose:** Describes how metrics are collected and which backend services produce them.
 
Metrics are collected by the Cloud Functions described above, which recompute aggregate statistics whenever the underlying data changes and store them in the `app_statistics` Firestore collection.
 
| Metric | Source | Stored At | Updated When |
|---|---|---|---|
| Onboarding Completion Rate (OCR) | [`calculateAppOCR`](#1-calculateappocr) | `app_statistics/onboarding` | A user is created or deleted, or `finished_onboarding` changes |
| Net Promoter Score (NPS) | [`calculateAppNPS`](#2-calculateappnps) | `app_statistics/nps` | A user's `NPS` field changes |
 
**Data collected**
 
- **OCR:** total users, users who completed onboarding, and the completion percentage
- **NPS:** promoters (9-10), passives (7-8), detractors (0-6), total responses, and the overall score (-100 to +100)
 
---
 
## A/B Testing
 
**Purpose:** Describes the A/B tests set up for the app, what is being tested, and the metrics used to evaluate them.
 
### Welcome Screen Text Test
 
**What is being tested:** The text shown on the login/welcome screen.
 
| Variant | Description | Welcome Message |
|---|---|---|
| **Control (A)** | The existing welcome message, unchanged | "Real-time availability for students and faculty across all campus zones." |
| **Variation (B)** | A more engaging, informative message designed to encourage users to log in | "Welcome Back! Your Next Experience Starts Here. Log In to Continue!" |
 
**Evaluation:** Results are viewed in the [Firebase A/B Testing results page](https://console.firebase.google.com/project/find-a-spot-fyfy1p/config/experiment/results/abt_1).
 
---
 
## Remote Configuration
 
**Purpose:** Describes the configurations controlled by Firebase Remote Config and when a component would be updated.
 
Remote Config delivers the welcome screen text for the [A/B test](#ab-testing) above, so the message can be changed without publishing a new app version.
 
| Parameter | Condition | Value | Fetch % |
|---|---|---|---|
| `welcomeScreenText` | Baseline | Real-time availability for students and faculty across all campus zones. | 0% |
| `welcomeScreenText` | Variant A | Welcome Back! Your Next Experience Starts Here. Log In to Continue! | 0% |
 
**When it would be updated:** When the welcome message needs to be changed, or when a new variant is added to the experiment. Changes take effect after being published in the Firebase console.
 
---
 
## Other Services
 
### Firebase Cloud Messaging (Push Notifications)
 
Push notifications are delivered with Firebase Cloud Messaging (FCM), triggered by the [`notif`](#3-notif-push-notifications) Cloud Function.
 
- Each device's FCM token is stored in `users/{userId}/fcm_tokens`.
- Users can set notification preferences (`lots`, `beginTime`, `endTime`) that control which reports they are notified about, and when.
- Authors of a report do not receive a notification for their own post.
 
---
 
[Back to Top](#backend-services-documentation)