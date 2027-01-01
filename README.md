# CESI AI

**Your Voice. Your Device.**

CESI is an Android voice-assistant project focused on natural voice interaction, device actions, contextual follow-up, Nigerian/Hausa-aware language handling, and a future system-assistant architecture.

## Current engineering baseline

- Kotlin + Jetpack Compose
- Android 16 target baseline (API 36)
- Context-aware task execution and conservative multi-action planning
- Deterministic natural-language fallback and structured execution results
- English speech recognition baseline for launch testing, with Hausa-aware command normalization and candidate recovery
- Device TTS voice selection with quality-aware fallback
- Floating assistant orb and voice-wake service foundation
- Location, calling, contacts, messaging, web search, YouTube/TikTok search, device controls and history foundations
- WhatsApp notification context, text-reply suggestions, quoted-message reply, reaction commands, and user-selected media sharing

## Important product truth

The current APK is a **test prerelease**, not a finished mass-market system assistant.

Some features are conditional on Android special access, app versions, recent notification context, and user confirmation. A recognized command or successful UI click does not prove that WhatsApp delivered a message, synced a reaction, or that a video began playing.

## Current WhatsApp and media boundaries

- WhatsApp reaction requires a recent notification context for the target message, Notification Access, and the separately disclosed CESI Accessibility service. The helper attempts to identify the exact message and requested emoji; ambiguous matches are rejected.
- WhatsApp quoted replies require the user to identify the exact older message and pass the confirmation gate. A Send-button interaction is not proof of server delivery.
- Media sharing uses Android's document picker. The user selects the file and reviews the WhatsApp destination/caption before sending or posting.
- YouTube/TikTok search-and-play is a bounded one-shot attempt: CESI checks that the requested query is visible and then tries to select a plausible first result. App UI differences can prevent selection; a tap is not proof playback started.
- These Accessibility-driven WhatsApp/media flows have not yet been validated on the target physical Android device. Do not describe them as universally working.

## Remaining launch-critical work

1. Real AI provider/gateway integration for open-ended language understanding, with secrets kept off-device and clear privacy/consent controls.
2. Android VoiceInteractionService integration for true default-assistant behavior; current wake service is only a foundation.
3. Complete privacy/security audit, including local conversation retention/deletion, remaining permissions, exported components, and microphone/background restrictions.
4. Physical-device testing on the target Infinix and a broader Android/WhatsApp version matrix.
5. Release signing and Android App Bundle pipeline before production/store distribution.
6. Crash/ANR monitoring, support contact, accurate public privacy policy, installation guidance, and a rollback process.

## Build

Use Android Studio/Gradle 8.9+ with JDK 17.

    gradle testDebugUnitTest
    gradle lintDebug
    gradle assembleDebug

## Architecture direction

Voice Input -> Speech Recognition -> AI / Intent Brain -> Context + Memory -> Task Planner -> Security / Confirmation -> Action Router -> Android Skills -> Verification -> Response + TTS

## Repository and readiness

GitHub is the source of truth for code, CI and release history.

See [the public-preview readiness checklist](docs/2026/PUBLIC_PREVIEW_READINESS.md) for evidence required before external distribution. A public preview must not be treated as a production release.
