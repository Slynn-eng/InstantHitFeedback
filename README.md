⚡ Instant Hit Feedback

Immediate feedback. Server-authoritative gameplay.

Instant Hit Feedback is an experimental client-side modification for Minecraft Bedrock, designed for LeviLauncher.

The project's goal is to make combat feel more responsive by providing immediate local visual and audio feedback when attacking entities, without waiting for the server's response.

Developed by NOT AVATARS.

---

<div align="center">🚧 CURRENTLY IN DEVELOPMENT 🚧

This project is a Work in Progress. Features are subject to change, and bugs or compatibility issues may occur.

</div>---

📌 Table of Contents

- "About" (#-about)
- "Project Information" (#-project-information)
- "Features" (#-features)
- "How It Works" (#-how-it-works)
- "Configuration" (#-configuration)
- "Technical Overview" (#-technical-overview)
- "Compatibility" (#-compatibility)
- "Installation" (#-installation)
- "Building From Source" (#-building-from-source)
- "Development Roadmap" (#-development-roadmap)
- "Known Limitations" (#-known-limitations)
- "Bug Reports" (#-bug-reports)
- "Contributing" (#-contributing)
- "License" (#-license)
- "Credits" (#-credits)

---

📖 About

Minecraft combat feedback can sometimes feel delayed because the client waits for server confirmation before displaying certain effects.

Instant Hit Feedback aims to improve the perceived responsiveness of combat through client-side prediction.

When the player attacks a valid entity, the mod is designed to display cosmetic feedback immediately.

The server remains responsible for:

- Attack validation.
- Actual damage.
- Entity health.
- Real knockback.
- Combat calculations.

The modification is intended to improve visual responsiveness without replacing server-authoritative gameplay.

---

✨ Features

The following features represent the project's development goals.

🔴 Instant Hurt Effects

Display a local red hurt tint when attacking a valid target.

🔊 Instant Hit Sound

Play the configured hit sound locally without waiting for server confirmation.

💥 Predicted Knockback

Temporarily simulate a small visual movement in the expected knockback direction.

The predicted position should smoothly return to the server-authoritative position.

🎯 Crosshair Feedback

Optionally display an immediate crosshair indicator when an attack is predicted to connect.

🔢 Damage Indicators

An optional visual damage indicator is planned for future development.

These indicators are cosmetic and do not represent confirmed server damage.

⏱️ Prediction Timeout

Predicted effects should only remain active for a configurable period.

The default target timeout is approximately 150 milliseconds.

↩️ Automatic Rollback

If the server does not confirm a predicted hit within the configured time window, the temporary effect should fade out.

⚙️ Custom Configuration

Users will be able to customize available effects and prediction settings.

---

⚙️ How It Works

Instant Hit Feedback is designed around a prediction-and-confirmation system.

1. Attack Detection

The client detects an attack action and identifies the entity under the player's crosshair.

2. Local Prediction

If the target passes the configured validity checks, the mod creates a temporary predicted-hit event.

3. Immediate Feedback

The mod displays the configured cosmetic effects.

4. Server Confirmation

The mod attempts to match the prediction with the corresponding server-authoritative hit information.

5. Confirmation or Rollback

- Confirmed prediction: retain or finish the feedback effect normally.
- Unconfirmed prediction: fade out the temporary effect.

Important: Client-side prediction does not guarantee that an attack will register on the server.

---

🎛️ Configuration

The following configuration options are planned.

Setting| Default| Description
Enabled| "true"| Enables the modification
Hurt Tint| "true"| Enables local hurt visuals
Hit Sound| "true"| Enables local hit audio
Crosshair Indicator| "true"| Enables hit indicators
Damage Numbers| "false"| Enables cosmetic damage indicators
Prediction Timeout| "150"| Prediction timeout in milliseconds
Predicted Knockback| "false"| Enables visual knockback prediction

Actual configuration availability may change during development.

---

🧰 Technical Overview

Component| Technology
Programming Language| C++
Target Platform| Android
Architecture| ARM64
Mod Loader| LeviLauncher Preloader
Package Format| ".levipack"
Target Game| Minecraft Bedrock
Target Launcher| LeviLauncher

Planned Internal Components

- Attack event detection.
- Entity target identification.
- Local cosmetic effects.
- Prediction tracking.
- Confirmation handling.
- Prediction timeout management.
- Configuration management.

Minecraft-specific integration requires verified game-version-compatible hooks.

---

📱 Compatibility

Target Environment

Component| Target
Minecraft Bedrock| 26.60
LeviLauncher| 1.7.1
Operating System| Android
Architecture| ARM64
Language| C++

Compatibility with other Minecraft or LeviLauncher versions is not guaranteed.

---

📦 Installation

Installation instructions will be published when the first functional build is available.

The intended installation format is:

".levipack"

Planned Installation Process

1. Download the release package.
2. Open LeviLauncher.
3. Navigate to the mod management section.
4. Import the package.
5. Enable Instant Hit Feedback.
6. Launch the supported Minecraft version.

Current status: No stable release is available.

---

🔨 Building From Source

Instant Hit Feedback is intended to be built using the Android Native Development Kit.

Planned Build Requirements

- Windows or Linux development environment.
- Android SDK.
- Android NDK.
- CMake.
- Ninja.
- C++20-compatible compiler.
- LeviLauncher Preloader SDK.

Build Process

1. Clone this repository.
2. Obtain the required Preloader SDK dependency.
3. Configure the Android ARM64 build environment.
4. Configure the CMake project.
5. Compile the native library.
6. Package the required files into a ".levipack".
7. Test using the target LeviLauncher environment.

Build instructions will be finalized after SDK integration is verified.

---

🗺️ Development Roadmap

Development is divided into several milestones.

Phase 1 — Project Foundation

- [x] Initialize project.
- [x] Establish project identity.
- [x] Create initial source structure.
- [x] Prepare documentation.
- [ ] Complete SDK integration.
- [ ] Verify native build.

Phase 2 — Attack Detection

- [ ] Implement attack-event detection.
- [ ] Implement crosshair target identification.
- [ ] Validate target selection.
- [ ] Test against Minecraft 26.60.

Phase 3 — Visual Feedback

- [ ] Implement local hurt tint.
- [ ] Implement local hit sound.
- [ ] Implement crosshair indicator.
- [ ] Implement optional damage indicators.

Phase 4 — Prediction System

- [ ] Implement prediction tracking.
- [ ] Implement confirmation matching.
- [ ] Implement configurable timeout.
- [ ] Implement visual rollback.
- [ ] Investigate predicted knockback.

Phase 5 — Configuration

- [ ] Add persistent configuration.
- [ ] Add user-facing settings.
- [ ] Add effect toggles.
- [ ] Add timeout customization.

Phase 6 — Testing & Release

- [ ] Complete Android testing.
- [ ] Investigate crashes and compatibility issues.
- [ ] Optimize performance.
- [ ] Prepare first functional ".levipack".
- [ ] Publish initial release.

---

⚠️ Known Limitations

Instant Hit Feedback is currently experimental.

Potential limitations include:

- Minecraft internal APIs may change between versions.
- Some effects may not work on every entity.
- Server confirmation may not always be immediately identifiable.
- Predicted effects may occasionally be displayed for attacks that the server rejects.
- Performance and compatibility have not yet been fully tested.

The project does not guarantee successful attacks or additional damage.

---

🐛 Bug Reports

Found a bug? Experienced a crash? Have a suggestion?

We appreciate reports from testers and contributors.

Contact

Developer: NOT AVATARS

Email: sjdanv0@gmail.com

What to Include

When reporting an issue, please provide:

1. Minecraft version.
2. LeviLauncher version.
3. Android device information.
4. Description of the issue.
5. Steps to reproduce the issue.
6. Screenshots or crash logs, if available.

Reporting Guidelines

- Check whether the issue has already been reported.
- Describe the problem clearly.
- Avoid including passwords or private information in reports.
- Report security vulnerabilities privately through the contact email.

---

🤝 Contributing

Contributions, suggestions and testing feedback are welcome.

You can contribute by:

- Reporting bugs.
- Suggesting new features.
- Improving documentation.
- Testing compatibility.
- Reviewing code.
- Submitting pull requests.

Please keep contributions relevant to the project's purpose.

---

📜 License

Instant Hit Feedback is distributed under the MIT License.

See the "LICENSE" file for the complete license terms.

---

👤 Credits

Project: Instant Hit Feedback

Developer: NOT AVATARS

Platform: Minecraft Bedrock

Launcher: LeviLauncher

Language: C++

Target Architecture: Android ARM64

---

⭐ Support the Project

If you find this project interesting:

- Star the repository.
- Report bugs.
- Share suggestions.
- Help test future releases.
- Contribute improvements.

Every contribution helps the project grow.

---

<div align="center">NOT AVATARS

Instant Hit Feedback

Immediate feedback. Server-authoritative gameplay.

🚧 Work in Progress 🚧

</div>