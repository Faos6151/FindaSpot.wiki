<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Metrics</h1>
<h2>1. Metrics Description (HEART Framework)</h2>

HEART category | Goal | Signal | Metric
-- | -- | -- | --
Happiness | Users are satisfied with FindaSpot | Survey score | Net Promoter Score (NPS)
Engagement | Users interact with the map | Marker interactions | Map Click-Through Rate (CTR)
Engagement | Users spend time on community content | Time on the Community Feed | Average Community Feed Session Duration
Adoption | New users get set up | Onboarding started and completed | Onboarding Completion Rate (OCR)
Retention | Users come back | Not yet collected | None yet
Task Success | New users can finish setup | Onboarding completed | OCR (shared with Adoption)


<p>NPS ranges from -100 to 100. It is undefined when there are no responses.</p>
<h3>2.2 Onboarding Completion Rate (Adoption, Task Success)</h3>
<p><strong>Collection:</strong> The <code>onboardingStarted</code> and <code>onboardingCompleted</code> fields in the user's Firebase record store the timestamps for the start and completion of onboarding.</p>
<p><strong>Formula</strong></p>
<p><code>OCR = (totalCompletedOnboarding / totalStartedOnboarding) * 100</code></p>
<p>This is the percentage of users who finish onboarding out of those who started it.</p>
<h3>2.3 Map Click-Through Rate (Engagement)</h3>
<p><strong>Collection:</strong> The app tracks map page loads and interactions with map markers. A cloud function, managed through the Firebase CLI, computes the score and stores it in the Firebase metrics document.</p>
<p><strong>Formula</strong></p>
<p><code>CTR = (totalMarkerInteractions / totalMapPageLoads) * 100</code></p>
<p>This counts marker interactions per 100 map page loads. It can exceed 100% because one page load can include several interactions.</p>
<h3>2.4 Average Community Feed Session Duration (Engagement)</h3>
<p><strong>Collection:</strong> The app records a timestamp when a user enters the Community Feed and another when they exit, using FlutterFlow's <code>dispose()</code> lifecycle method. Durations are stored in Firebase.</p>
<p><strong>Formulas</strong></p>
<p><code>Session Duration = Exit Timestamp - Entry Timestamp</code></p>
<p><code>Average Session Duration = Total Time Spent on Community Feed / Total Number of Community Feed Sessions</code></p>
<p><strong>Limitation:</strong> <code>dispose()</code> runs when the page is removed. It may not run when the app is sent to the background or force-closed, or when another page opens on top of the feed. Some sessions may be missing or too long.</p></body></html><!--EndFragment-->
</body>
</html>