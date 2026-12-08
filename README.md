# FixIt Campus: Student Maintenance Help Desk

A simple web app where students report campus maintenance problems (broken fans, leaking taps, Wi-Fi issues and so on), track the status of their complaint, and where the maintenance office can assign, update, reject or close complaints.

Made for the **Innovation & Design Thinking Lab (AID151)**, Department of Applied Sciences, GNIOT.

**Live demo:** _add your GitHub Pages link here after you turn on Pages_

## Features

- **Report a problem**: choose the zone (Main Block, Library, Hostels, Canteen, Lab Complex and more), room, floor and category (Electrical, Plumbing, Furniture, Cleaning, Wi-Fi / IT, Other). Priority is suggested automatically from words like "spark", "leak" or "short circuit".
- **Track status**: look up a complaint by its ID (for example CMP-1001) and see every stage: Registered, Assigned, In progress, Resolved or Rejected, with a timeline.
- **Campus board**: public list of complaints where students can upvote the issues that affect many people.
- **Maintenance office**: staff sign in with a staff ID and access code, assign work to a team (Electrician, Plumber, Carpenter, Housekeeping, IT Support, Civil Works), update progress, reject with a reason, or reopen.
- Light and dark mode, works on phone and desktop.

## How to run

No installation needed. It is a single file.

1. Download `index.html`.
2. Double-click it to open in any browser.

## Demo staff accounts

For the Maintenance office tab (these are demo accounts only):

| Staff ID | Access code |
|----------|-------------|
| STF101   | 1234        |
| STF102   | 2468        |
| STF103   | 1357        |

Use the **Reset demo data** button in the Maintenance office to restore the sample complaints.

## Tech

- HTML, CSS and JavaScript in one file, no frameworks and no backend
- Complaints are stored in the browser's `localStorage`, so data stays on your own device
- Fonts: Lora and Source Sans 3 from Google Fonts

## Team

_Add your team members' names here._
