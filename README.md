# یادآور دوا · Dawa Reminder

یک برنامه ساده و آفلاین (PWA) به زبان دری برای یادآوری وقت مصرف دوا. بخشی از پروژه‌های متن‌باز Nextcare.ai.

An offline, Dari-first medication reminder PWA by Nextcare.ai. No account, no server: all data stays on the phone.

## Features
- Today's doses as a tap-to-check list (morning / noon / evening / night icons)
- Persian digits and Solar Hijri dates (Afghan month names)
- **Calendar export (.ics):** adds daily alarms to the phone's own calendar, which ring even when the app is closed and offline
- Notifications while the app is open
- Works offline after the first visit (service worker cache)

## Run locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
Service workers need `localhost` or HTTPS.

## Deploy
GitHub repo → Settings → Pages → deploy from the `main` branch, root folder.

## Known limits
Browsers can't reliably fire scheduled notifications when a PWA is closed, especially on iPhone. Use the calendar export for dependable alarms.

## Roadmap
- Import a schedule from the Nextcare prescription reader (نسخه‌خوان)
- Pashto interface
- Weekly adherence view

## Disclaimer
For reminders only. Always take medicine as your doctor or pharmacist instructed. This app does not suggest doses.
