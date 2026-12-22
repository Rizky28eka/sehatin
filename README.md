<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Sehatin: hospital appointment and chat app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Sehatin is a patient app for a hospital. After splash, login or register, patients see doctors and therapists on the home page, book an appointment, check their schedule, chat with staff and change settings.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample doctors, not a medical service.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Health apps need calm, readable screens for people who may be unwell. This project practises an appointment flow, a message list and a chat screen with custom chat bubbles.

## Features

**Access**
- Splash, login and register.

**Care**
- Home with doctors and therapists.
- Appointment screen and schedule.
- Message list and chat with custom bubbles.
- Settings.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| Interface | intl, Google Fonts, responsive_sizer |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.3 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/sehatin.git
cd sehatin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
