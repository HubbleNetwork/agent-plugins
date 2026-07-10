# Hubble Mobile SDK - Claude Skill

A Claude Code Agent Skill for integrating the Hubble Gateway SDK for iOS and Android, which turns a mobile app into a passive background BLE gateway on the Hubble Network.

## What It Covers

- iOS integration: SPM install, Info.plist purpose strings, background task registration, permission escalation flow, scan listeners, privacy controls, App Store submission
- Android integration: Gradle dependency, manifest and runtime permissions by API level, Application init, boot receiver
- SDK key handling and production auth patterns

## Installation

```bash
claude plugin install github:HubbleNetwork/agent-plugins/hubble-mobile-sdk-skill
```

## Starter Prompts

```prompt
Add the Hubble Gateway SDK to my iOS app
```
```prompt
Set up background BLE scanning for Hubble in my Android app
```
```prompt
Why is my app not uploading beacon sightings in the background?
```
```prompt
Build a live "devices nearby" screen from Hubble scan results
```

## Structure

```
hubble-mobile-sdk-skill/
├── .claude-plugin/plugin.json
└── skills/hubble-mobile-sdk/
    ├── SKILL.md
    └── references/
        ├── ios-integration.md      # Swift/SPM, Info.plist, BGTasks, permissions, privacy
        └── android-integration.md  # Gradle, manifest/runtime permissions, lifecycle
```

## Resources

- [gateway-sdk-ios](https://github.com/HubbleNetwork/gateway-sdk-ios) and [quickstart-ios](https://github.com/HubbleNetwork/quickstart-ios)
- [gateway-sdk-android](https://github.com/HubbleNetwork/gateway-sdk-android) and [quickstart-android](https://github.com/HubbleNetwork/quickstart-android)
- [Hubble Dashboard](https://dash.hubble.com)

Note: the SDK repositories are currently private. [Contact Hubble](https://hubble.com/contact-us) for access.
