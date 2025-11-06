# How We Met the Requirements:

## Passwordless Login:

• We built a login system that automatically identifies users by their unique device ID (Settings.Secure.ANDROID_ID).
• This ID acts as the "key" to access a user's profile and notifications, completely removing the need for usernames and passwords.

## Reducing Tight Coupling:

• We created a central FirebaseService class that handles all communication with the Firebase database.
• Instead of having code for database access scattered across different classes (like User, Event, etc.), all database tasks are now delegated to FirebaseService. This makes the code cleaner and easier to manage.