# JANAPAD Admin

**The admin control panel for the JANAPAD community platform.**

## Overview

JANAPAD Admin (`com.janapad.admin`) is a Kotlin + Jetpack Compose Android app that moderates content for the JANAPAD user app. It shares the same Firebase project (Authentication + Cloud Firestore) and is designed to work safely with existing Firestore security rules. The repository packages the project as a ZIP snapshot.

## Features

- **Role-gated login** — no hardcoded password; access requires `role == "admin"` on `users/{uid}` (or an `admin` custom claim).
- **Live dashboard** — counters for pending posts, pending products, active reports, users, blood donors, news and notices.
- **Moderation** — approve public posts and marketplace ads in one tap, or reject with a reason (the user is notified).
- **News, notices and jobs** publishing, including pinning and urgent notices.
- **Citizen report management** — update status and add an official `adminNote`.
- **Area & emergency-number manager** and one-tap broadcast notifications.
- Directories for users, blood donors and lost-and-found items.

> Feature list as documented by the project's own README; not independently verified by a build in this repository.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Splashscreen |
| Backend | Firebase Authentication, Cloud Firestore |
| Storage | DataStore Preferences |
| Build | Gradle, GitHub Actions |

- Package: `com.janapad.admin`
- Min SDK 26 · Compile SDK 35
- Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`

## Repository contents

- `janapad-admin.zip` — full Android project with `build.yml` workflow.

## Getting started

1. Extract the ZIP.
2. Add your own `google-services.json` from the shared JANAPAD Firebase project.
3. Open in Android Studio (JDK 17, SDK 35) or run the **build** workflow.
4. Sign in with an account whose Firestore document has `role: "admin"`.

## Security notes

- Admin rights are enforced server-side by Firestore rules and the `admin` role field; verify the rules before shipping.
- No Firebase configuration or credentials are committed in this repository.

## Developer

**DIPONGKOR** · App Developer | Web Developer | AI Enthusiast
[GitHub](https://github.com/dipongkorray553-crypto)
