### BugID: #01

Found on: Dec/01/2023

Description: I'm logged in with my account but all of the sudden, it goes to Boss553's account (which was the illegitimate user). I suspect it's an account timeout thing. Or maybe because firestore couldn't handle so many requests that it aborts the connection. It only happens whenever I have the app open for a long time.

Status: fixed.

Debuggers: Binh.

Solution: removed the code “this.username = “Boss553””, which was a test piece of code in the onCreate method of AppContext.

### BugID: #02

Found on: Dec/01/2023

Description: The app crashes when you double click the date filter.

Status: fixed.

Debuggers: Binh.

Solution: The cause of the error was that we didn’t create a new instance of date picker every time the button was clicked, and this led to the app showing the same date picker twice. This is illegal. I added an attribute called “datePickerShown” to indicate whether or not the date picker is mounted, removed the null check when clicking on openCalendarButton.

### BugID: #03

Found on: Dec/01/2023

Description: The username field in the login and sign up screen did not have any constraints on the maximum number of characters to be entered.

Status: fixed.

Debuggers: Binh.

Solution: set max lengths for them.

### BugID: #04

Found on: Dec/01/2023

Description: The add tags field in the create/view/edit screen did not have any constraints on the maximum number of characters to be entered.

Status: fixed.

Debuggers: Binh.

Solution: set max lengths for them.

### BugID: #05

Found on: Dec/01/2023

Description: Username becomes null when the app loses internet connection.

Status: fixed.

Debuggers: Binh.

Solution: logs the user out automatically when there is no internet connection.
