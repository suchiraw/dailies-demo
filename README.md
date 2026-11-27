# Dailies

A personal habit tracker and checklist app for Android. It sends scheduled reminders you can mark **Done**, **Snooze** or **Ignore** right from the notification, tracks the numbers you care about, and shows how consistently you follow through.

### ▶ [Try the live demo](https://dailychecklist.expo.app)

The demo runs in your browser and starts with 60 days of sample data. Anything you change stays in your own browser.

<p>
  <img src="screenshots/today-dark.png" width="240" alt="Today screen, dark mode" />
  <img src="screenshots/insights-light.png" width="240" alt="Insights screen, light mode" />
  <img src="screenshots/log-dark.png" width="240" alt="Log screen with trackers, dark mode" />
</p>

## Features

- **Reminders with actions.** Each reminder has a title, a short instruction, a time and a snooze length. On Android it arrives as a real notification with Done / Snooze / Ignore buttons. Repeat on chosen days of the week, or every X days.
- **One-time reminders** for calls, errands and appointments. They use their own warm colors and never count toward your habit stats.
- **Log anything.** Define your own trackers (weight, ketones, water, sleep…) with a unit, icon and color, and choose whether several entries on one day count as the latest, the average or the total. You can link trackers to reminders, so pressing Done on "Morning weigh-in" opens the entry form.
- **Insights.** Completion rate, streaks, a daily or weekly completion chart, a 15-week consistency heatmap, results by weekday, a chart for each tracker, and plain-language observations. Choose 7, 30 or 90 days, or all time.
- **Material 3 design.** Light, dark or follow-the-system themes, with the whole palette generated from a seed color you pick.

## Screenshots

| Today | Schedule | Log | Insights |
|---|---|---|---|
| <img src="screenshots/today-dark.png" width="200" alt="Today, dark" /> | <img src="screenshots/schedule-dark.png" width="200" alt="Schedule, dark" /> | <img src="screenshots/log-dark.png" width="200" alt="Log, dark" /> | <img src="screenshots/insights-dark.png" width="200" alt="Insights, dark" /> |
| <img src="screenshots/today-light.png" width="200" alt="Today, light" /> | <img src="screenshots/settings-light.png" width="200" alt="Settings, light" /> | <img src="screenshots/log-light.png" width="200" alt="Log, light" /> | <img src="screenshots/insights-light.png" width="200" alt="Insights, light" /> |

## Built with

React Native and Expo, with notifications through `expo-notifications`. Material 3 color comes from Google's `material-color-utilities`, and all data is stored on the device.

---

This repository is a showcase only. The app's source code is kept private. © All rights reserved.
