IT 301 - Project 2: JavaScript Database Application
Subscription Tracker
Bill Pek


Subscription Tracker helps people keep track of the subscriptions they pay for,
because charges are small and automatic, they are easy to forget. The app gives users
one place to record each subscription, see when it renews, and see how much they
spend every month and every year.

Intended users: anyone who pays for several subscriptions, especially college
students and young adults on a budget who want to keep their spending under
control.

Main features include:
- Log in with an email and password. Each user only sees their own subscriptions.
- Add a subscription (name, monthly cost, category, renewal day, status).
- View all saved subscriptions. They are loaded from Firestore.
- Edit a subscription (for example, change the price or cancel).
- Delete a subscription.
- Search by service name and filter by category.
- Summary: total monthly cost of active subscriptions, estimated yearly cost, and number of active subscriptions. Each card also shows its own yearly cost.

Firebase database structure:
Firestore collection: subscriptions
Each document is one subscription with these fields:
- name (string): name of the service
- cost (number): monthly cost
- category (string): Streaming, Music, Gaming, Fitness, Technology, or Other
- renewalDay (number): day of the month it renews, 1-31
- status (string): Active or Cancelled
- userId (string): ID of the logged-in user who owns the subscription
Logins are handled by Firebase Authentication (Email/Password).

How to run it:
1. Keep all files in the same folder.
2. Open the folder in Visual Studio Code.
3. Open IT301_Project2_Login.html with Live Preview (or Live Server).
4. Log in with the test account below.
An internet connection is required for Firebase.

For testing:
Email: test@test.com
Password: Test1234
There will be three placeholder subscriptions there, Spotify, Peacock, and Planet Fitness.
