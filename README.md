# EventEase Blazor App 🎉

## Overview
EventEase is a Blazor WebAssembly app designed to manage events, registrations, and attendance.  
This project was built with the assistance of **Microsoft Copilot** to speed up development, fix routing issues, and implement advanced features.

---

## Features ✅
- **Event Card Component** (Title, Date, Location, Description, two-way binding).
- **Routing** with `<Router>` to navigate between Home, Registration, and Attendance.
- **Registration Form** with validation using DataAnnotations.
- **State Management** via `SessionService` to store user sessions.
- **Attendance Tracker** for participant check-in and check-out.

---

## Copilot’s Assistance 💡
- Generated scaffolding for **EventCard.razor**.
- Suggested routing setup in `App.razor`.
- Optimized input validation using `EditForm` + `OnValidSubmit`.
- Helped implement `SessionService` for state management.
- Assisted in writing README structure and inline comments.

---

## How to Run 🚀
1. Clone the repository:
   ```bash
   git clone https://github.com/dromersheikh/EventEase-Blazor-App.git
   ```
2. Open solution in Visual Studio / VS Code.
3. Run the app with:
   ```bash
   dotnet run
   ```
4. Navigate to `https://localhost:5001` in your browser.

---

## Screenshots 📸
(Add screenshots here of Event Card, Registration Form, and Attendance Page)


---

## Screenshots 📸

### Event Card
![Event Card](Screenshots/event_card.png)

### Registration Form
![Registration Form](Screenshots/registration_form.png)

### Attendance Tracker
![Attendance Tracker](Screenshots/attendance_tracker.png)
