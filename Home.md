# 🎪 FestivAR
 
**Plan the space. Organize the people. Preview it in AR.**
 
FestivAR is a centralized event maker and manager for associations and their volunteers. Organizers lay out the venue on a map, schedule the event and assign roles and tasks. Volunteers see exactly what to set up and where, and can preview parts of the layout in augmented reality.
 
> **Quick links:** [Features](#-features) · [How it works](#-how-it-works) · [Roles & permissions](#-roles--permissions) · [Device sensors](#-device-sensors) · [Offline mode](#-offline-mode) · [Design (Figma)](#-design-figma)
 
---
 
## ✨ Features
 
| | Feature | What it does |
|---|---|---|
| 🗺️ | **Event map** | Organizers open a map of the location and place tables, marquees and every other structure on it. |
| 📅 | **Scheduling** | Plan the event's timeline and activities in one place. |
| 👥 | **Roles & tasks** | Dispatch roles across all volunteers and assign each of them tasks. |
| 🔄 | **Live updates** | Every change to the map or schedule is visible to everyone in real time. |
| 🕶️ | **AR preview** *(secondary feature)* | View parts of the layout in augmented reality, directly on site. |
 
Volunteers always know where each structure goes, and organizers always know who is doing what.
 
---
 
## 🧩 How it works
 
### Cloud-synced (split-app model)
FestivAR uses **Firebase** as its cloud backend:
 
- User accounts, each holding that user's schedules
- The event map and all event information
- Real-time sync, so changes appear on every device without a refresh
 
### Multi-user
Sign-in uses **Google accounts** through Firebase. Several people can work on the same event at once.
 
---
 
## 🔐 Roles & permissions
 
Each user's role in the association decides what they can do:
 
| Access level | Can do |
|---|---|
| **Edit** | Modify the event layout, schedule and assignments |
| **View** | See the layout and their own tasks, without changing them |
 
---
 
## 📡 Device sensors
 
| Sensor | Used for |
|---|---|
| 📷 **Camera** | AR preview and navigation inside the event |
| 📍 **GPS** | More precise AR placement and access to the event map |
| 🧭 **Gyroscope** | Orientation tracking for AR |
 
---
 
## 📴 Offline mode
 
No connection on site? FestivAR still works:
 
- **Tasks and schedules** are cached for organizers
- **The event map** stays accessible
- **The AR layout** is cached
- **Local files:** an event can be loaded from a file on the device
 
---
 
## 🎨 Design (Figma)
 
Both versions live in the same [FestivAR Figma file](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR). In each, the **Userflow** section of the *Screens* page is the current app, and its prototype starts at **Splash**.
 
| Version | Link |
|---|---|
| **M1** | [Open M1 in Figma](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR?version-id=2410647110045029222&node-id=0-1&p=f&viewport=901%2C205%2C0.05&t=StTiqlcjbYU5XPci-0) |
| **M2** *(latest)* | [Open M2 in Figma](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR?version-id=2421086117746163275&node-id=0-1&p=f&viewport=1112%2C188%2C0.04&t=cSqpt8L7O71D6z51-0) |
 