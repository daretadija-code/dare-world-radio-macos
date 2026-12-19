# Dare World Radio for macOS

An accessible worldwide internet radio player for macOS, designed with native **VoiceOver** support, full keyboard navigation, and macOS media integration.

> **Status:** Initial repository setup. Application development is in progress — no releases have been published yet.

## Overview

Dare World Radio brings thousands of internet radio stations from around the world into a clean, fast, and accessible listening experience. This repository hosts the native macOS version of the project.

### Planned Features

- Worldwide internet radio station browsing and search
- Native macOS audio streaming and Now Playing / media key integration
- Full VoiceOver and keyboard shortcut accessibility support
- Menu bar controls and favorites management
- Reliable stream playback and reconnection handling

## Project Structure

```text
dare-world-radio-macos/
├── App/                 # macOS application entry point, menus, and window lifecycle
├── Sources/
│   ├── Core/            # Data models, station directory, and networking
│   ├── Audio/           # Audio streaming and playback engine
│   └── UI/              # SwiftUI / AppKit views and accessibility components
├── Resources/           # Assets, icons, and localization files
├── Tests/               # Unit and UI tests
└── docs/                # Architecture and development documentation
```

## Requirements (Planned)

- Xcode 15 or newer
- macOS 13.0 (Ventura) or newer
- Swift 5.9+

## Related Repositories

- [Dare World Radio (Windows)](https://github.com/daretadija-code/dare-world-radio)
- [Dare World Radio for Android](https://github.com/daretadija-code/dare-world-radio-android)
- [Dare World Radio for iOS](https://github.com/daretadija-code/dare-world-radio-ios)
- [Dare World Radio for Linux](https://github.com/daretadija-code/dare-world-radio-linux)

## Ownership

Copyright © daretadija-code. All rights reserved.
