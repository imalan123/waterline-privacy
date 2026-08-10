# Privacy Policy — Waterline

**Last updated: 9 August 2026**

Waterline does not collect your data. There is no account, no server, and no analytics.
Everything you log — and everything it reads from Apple Health — stays on your device.

This policy describes what the app does. It is written to be checkable against the app's
behaviour rather than to be broad enough to cover anything we might do later.

## What is stored, and where

Waterline stores the drinks you log, your daily goal, your containers, your unit
preference and your reminder schedule **on your device**, in the app's own container. That
container is included in your device backup (iCloud or local), which is the only way any
of it leaves your device — and it is encrypted and controlled by Apple's backup, not by us.

The app also stores a small record in the device Keychain used to verify your Pro purchase
offline. It contains no personal information.

## What is not collected

- **No account.** There is nothing to sign up for and no way to.
- **No analytics, telemetry, crash reporting or advertising.** The app contains no
  third-party SDKs of any kind.
- **No tracking.** Waterline does not collect data used to track you across apps or
  websites, and shows no ads.
- **No network requests**, except to Apple's own services as described below.

## Apple Health

Waterline can use Apple Health in two separate, independent ways. **Both are optional and
off until you turn them on**, each asks for its own permission, and you can decline either
and keep using the app — nothing about logging drinks, reminders or your goal depends on
Health.

### Writing your drinks to Health

If you turn on **Sync with Health**, Waterline writes each drink you log to Apple Health as
a water (`dietaryWater`) sample, so your water appears alongside the rest of your data.

If you delete a drink in Waterline, the app deletes the matching Health sample. Turning the
sync off stops new samples being written; samples already written stay yours, in Health,
until you remove them there.

### Reading metrics to estimate what you need

If you turn on the hydration estimate, Waterline reads the following from Health to
calculate how much water to suggest:

| Read | Used for |
|---|---|
| Body mass | the size-based part of the estimate |
| Active and resting energy | how active your day has been |
| Workouts, heart rate, walking + running distance | estimating fluid lost to sweat |
| Resting heart rate | context alongside your intake |
| Sleep analysis | a note when you have slept unusually little |
| Date of birth, biological sex | inputs the published estimation equations require |

**What happens to that data:** it is read from Health on your device, used immediately to
compute the numbers you see, and held only in memory. Waterline does **not** copy it into
its own storage, does not include it in the CSV export, and does not retain it after the
app closes. Each time the estimate is shown, it is read fresh.

### Applying to both

- Health data is **never** transmitted off your device — Waterline has no server, makes no
  network requests, and contains no third-party code that could send it anywhere.
- Health data is **never** used for advertising or marketing, **never** shared, and
  **never** sold.
- Waterline does **not** store Health data in iCloud.
- You can change or revoke either permission at any time in the Health app under
  **Sharing → Apps → Waterline**, or turn the features off in Waterline's own Settings.

## Purchases

Waterline Pro is a one-time purchase handled entirely by Apple. The app receives only
whether a purchase exists for your Apple Account. It never sees your name, payment details,
or Apple Account credentials, and no purchase information is sent anywhere by us. Apple's
handling of your purchase is covered by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## Notifications

Reminders are **local notifications**, scheduled on your device by the app. Nothing is sent
to a server and no push service is used. Notification text never contains anything you have
typed. You can turn reminders off in the app, or revoke permission in iOS Settings.

## Export

The CSV export is produced on your device and written only to the location you choose in
the system save dialog. Nothing is uploaded, and the app keeps no copy.

## Children

Waterline collects no personal information from anyone, including children under 13.

## Changes

If this policy changes, the date at the top will change with it, and material changes will
be noted in the app's release notes.

## Contact

Questions about this policy: [developer.cloud26@gmail.com](mailto:developer.cloud26@gmail.com)
