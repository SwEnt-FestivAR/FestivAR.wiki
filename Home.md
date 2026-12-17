<!-- Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com> -->
<p align="center">
  <a href="https://github.com/SwEnt-FestivAR"><img src="https://raw.githubusercontent.com/SwEnt-FestivAR/.github/d3e5e2115826f56ae90abf732705da616f17810e/profile/banners/festivar.svg" alt="FestivAR, the Android app" width="100%"></a>
</p>

<p align="center"><b>Prepare and run an event with a team of volunteers.</b><br>Welcome to the FestivAR wiki.</p>

<p align="center">
  <a href="#-where-to-find-what">🗺️ Pages</a> ·
  <a href="#-pitch">🎯 Pitch</a> ·
  <a href="#-split-app-model">☁️ Split-app</a> ·
  <a href="#-multi-user-support">👥 Multi-user</a> ·
  <a href="#-sensor-use">📡 Sensors</a> ·
  <a href="#-offline-mode">📴 Offline</a> ·
  <a href="#-figma">🎨 Figma</a>
</p>

---

## 🗺️ Where to find what

| | Page | What it holds |
|:-:|---|---|
| 🛟 | [Use conditions](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Use-conditions) | The Help Center for the users of the app |
| 📊 | [Dashboard](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Dashboard) | Contributors, PRs, reviews, milestones and trends |
| 🎬 | [Preview](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Preview) | The weekly demo: new and changed screens of every sprint |
| 🎥 | [Demos](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Demo) | The demos, week by week |
| 📚 | [Documentation](https://github.com/SwEnt-FestivAR/FestivAR/wiki/FestivAR-documentation) | The code, its dependencies and how each feature works |
| 🏗️ | [Architecture diagram](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Architecture-Diagram) | The current diagram (M3) and the older versions |
| 🤝 | [Contribution](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Contribution) | Branch names, reviews, issues and PRs |
| 🤖 | [AI pipelines](https://github.com/SwEnt-FestivAR/FestivAR/wiki/AI-pipelines) | How each member of the team uses AI |
| 🧭 | [Link your screen to navigation](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Link-your-screen-to-navigation) | A tutorial |
| 📝 | Templates | [Issue](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Issue-template) · [PR](https://github.com/SwEnt-FestivAR/FestivAR/wiki/PR-template) · [Review](https://github.com/SwEnt-FestivAR/FestivAR/wiki/Review-template) |

> [!TIP]
> Every repository of the organization, each with its banner, is on the [organization page](https://github.com/SwEnt-FestivAR).

---
 
## 🎯 Pitch
 
FestivAR is an Android app to prepare and run an event with a team of volunteers.

An organizer creates an event and shares its six character code. Volunteers join with the code, and each member has one role in the event. With the right role, members create tasks, take them and mark them done, publish announcements, talk in chats with text, images and voice notes, and attach a voice note to a task. A member deletes one of their own messages by holding it, and moves through a voice note while it plays. A member who may not delete an event can leave it. The forms search a place by name, and a member who may edit a task can also pin it on a map. The map of an event shows the event and the pins of its tasks. Staff and the roles above them open an AR view: it finds the ground through the camera, and a tap on it anchors the layout of the event. Its structures (stages, tents, tables, bars, barriers) stand as boxes at their place, each with its name. With the right role, a member adds or deletes a structure from the AR view. The structures of an event are stored by area, each area with its own layout and anchor, and the AR view shows one area at a time. A pill at the top of the AR view names the area shown and opens the list of areas: a member chooses one there, and with the right role creates, renames or deletes one.

> [!NOTE]
> Not in the app yet: placing the structures on the map, picking the place of an event on the map, and anchoring the AR layout with the GPS instead of a tap.

The app is in English and in French, with a light and a dark theme.
 
---
 
## ☁️ Split-app model
 
The app has no server of its own. It uses three Firebase services and two map services.

- **Firebase Authentication**: the accounts.
- **Cloud Firestore**: the users, events, tasks, announcements, chats, and the AR areas and structures. The phone keeps a copy of what it read, for the offline mode.
- **Firebase Storage**: the voice notes and the images (event image, profile picture, chat images).
- **Google Maps SDK**: the map tiles.
- **OpenStreetMap Nominatim**: the search of a place by name, in the location field of the forms.

A screen reads its data when it opens or comes back to the front, and the screens of the chats, of the announcements and the list of events read it again when the connection comes back. Only the AR view follows its data live: a structure or an area added by another member shows there at once. Elsewhere, a change made by another member shows the next time the screen reads.
 
---
 
## 👥 Multi-user support
 
A user signs in with a Google account, with an email and a password, or as a guest. A guest can join events but cannot create one, and can turn the guest account into a full one from the profile.

Every member of an event has one role there: visitor, staff, team lead, staff manager, admin or owner. Each role has the rights of the roles below it. A visitor reads the announcements, staff see and take tasks and open the chats and the AR view, a team lead creates tasks and announcements, a staff manager edits the event and changes roles, an admin removes members, and the owner can delete the event. The same user can be owner of one event and visitor of another.

> [!NOTE]
> The roles are checked in the app. The Firestore rules do not check them yet (#949).
 
---
 
## 📡 Sensor use
 
- **Camera**: the AR view, through ARCore. The app asks for the camera only when AR is opened, and it installs on a phone without ARCore, minus the AR.
- **Microphone**: recording a voice note, on a task or in a chat.
- **Compass**: the AR view reads the rotation vector sensor of the phone to turn the layout towards north, and warns when the compass is unsure.

The app asks for no location permission today, so it does not read the GPS: a place is found by its name or pinned by hand on the map. ARCore uses the motion sensors of the phone for its own tracking.
 
---
 
## 📴 Offline mode
 
The app works without a connection on what it loaded before. Firestore keeps what the app read on the phone (up to 250 MB), also after a restart, and offline a screen reads that copy at once. Data never loaded shows a message instead of an endless loading.

Offline, these changes are kept on the phone: creating an event, editing an event, a task, a chat or the profile, creating, taking, giving back and marking done a task, kicking a member or changing a role, and sending a text message. They are sent in order as soon as the connection is back, also after a restart. An action is done again on the latest data of the server, only if it is still possible. An edit is sent only if nobody changed the same item meanwhile.

The actions that need the server are greyed out offline and cannot be tapped: signing in or up, resetting a password, joining an event, the AR view, deleting an event, a task, a chat or a voice note, creating, editing and pinning an announcement, creating a chat, and anything that uploads a file (event image, profile picture, chat image, voice note). A short line under some of them says why.

> [!NOTE]
> Not in the app yet: a banner on the screens saying the phone is offline, and telling the user when a change kept offline could not be sent.
 
---
 
## 🎨 Figma
 
| Version | Description |
|---|---|
| 🟦 **[M1 version](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR?version-id=2410647110045029222&node-id=0-1&p=f&viewport=901%2C205%2C0.05&t=StTiqlcjbYU5XPci-0)** | the "Userflow" section of the Screens page is the current app. Its prototype starts at Splash. |
| 🟪 **[M2 version](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR?version-id=2421086117746163275&node-id=0-1&p=f&viewport=1112%2C188%2C0.04&t=cSqpt8L7O71D6z51-0)** | the "Userflow" section of the Screens page is the current app. Its prototype starts at Splash. |
| 🟩 **[M3 version](https://www.figma.com/design/FR2FGrLHh8KjltNRZPUfCq/FestivAR?version-id=2431511506060735933&node-id=0-1&p=f)** | the "Userflow" section of the Screens page is the current app. Its prototype starts at Splash. The "All screen states" sections show every state in light and dark mode. |
 