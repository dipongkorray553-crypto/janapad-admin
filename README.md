<div align="center">

# JANAPAD Admin

**The admin control panel for the JANAPAD community platform.**

![Developer](https://img.shields.io/badge/Developer-DIPONGKOR-2F6BFF?style=for-the-badge)
![Role](https://img.shields.io/badge/App%20Developer%20%7C%20Web%20Developer%20%7C%20AI%20Enthusiast-3DE0FF?style=flat-square&color=3DE0FF)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## Overview

JANAPAD Admin (`com.janapad.admin`) is a Kotlin + Jetpack Compose Android app that moderates content for the JANAPAD user app. It uses the same Firebase project (Auth + Cloud Firestore) and is designed to work with the existing Firestore security rules. The project is shipped as a ZIP snapshot.

## Features

- **Role-gated login** — no hardcoded password; requires `role == "admin"` on `users/{uid}` or an `admin` custom claim.
- **Live dashboard** — pending posts/products, active reports, users, blood donors, news and notices.
- **Moderation** — approve posts/marketplace ads or reject with a reason (user is notified).
- **Publishing** — news, pinned notices, urgent boards and local job posts.
- **Reports** — update status and add an official `adminNote`.
- **Area & emergency numbers** management and one-tap broadcast notifications.
- Directories for users, blood donors and lost-and-found.

> Feature list follows the project's own README; not independently verified by a build in this repository.

## Technology stack

| Layer | Technology |
|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3, Splashscreen |
| Backend | Firebase Authentication, Cloud Firestore |
| Storage | DataStore Preferences |
| Build | Gradle, GitHub Actions (`build.yml`) |

- Min SDK 26 · Compile SDK 35 · Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`

## Project structure

```
janapad-admin.zip
  app/src/main/java/...   17 Kotlin sources (dashboard, moderation, auth)
  app/src/main/res/       Compose/resources
  .github/workflows/      build.yml
```

## Installation

1. Extract the ZIP.
2. Add your own `google-services.json` from the shared JANAPAD Firebase project.
3. Open in Android Studio (JDK 17, SDK 35) or run the **build** workflow.

## Configuration

| Item | Location |
|---|---|
| Firebase client config | `app/google-services.json` (supply yourself) |
| Admin role | Firestore `users/{uid}.role == "admin"` or custom claim |
| Security rules | Firebase Console / Firestore rules |

No credentials are committed.

## Usage

Sign in with an admin account, review the dashboard, approve/reject content, publish notices and manage areas/emergency numbers.

## Security notes

- Admin rights are enforced by Firestore rules and role data; verify both before release.
- No Firebase configuration is committed in this repository.

## Build and deployment

`.github/workflows/build.yml` produces the debug APK artifact.

## Roadmap

No roadmap is declared in the current source.

## Contributing

Issues and PRs welcome; keep moderation actions auditable.

## Developer

**DIPONGKOR** · App Developer | Web Developer | AI Enthusiast
[GitHub](https://github.com/dipongkorray553-crypto)
