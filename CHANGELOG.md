# J.A.R.V.I.S. — Changelog

All notable changes to J.A.R.V.I.S. are documented here, from the original release to the latest version.

---
# J.A.R.V.I.S. v3.6 — Major Feature Update

## Improvements

- Improved command understanding and handling of follow-up requests.
- Improved existing API-free intelligence features.
- Refined interface animations for smoother transitions.
- Improved microphone recognition feedback and recovery.
- Made performance improvements aimed at lower-powered Chromebooks.
- Improved embedded browser loading feedback.
- Added a fallback message for websites that cannot be displayed inside JARVIS.

## New Features

### Multiple Browser Tabs
- Added support for multiple browser tabs.
- Each tab maintains its own address and navigation history.
- Added the ability to switch between open tabs.

### Weather
- Improved access to weather information and forecasts.
- Made weather information easier to access.

### Customizable Dashboard
- Added a customizable dashboard for useful information and shortcuts.

### Notification System
- Added a notification center.
- Added support for system messages, reminders, and task updates.

## Compatibility and Notes

- Preserved the default browser speech voice.
- Preserved existing microphone and wake-word functionality.
- Preserved existing memory, tasks, and commands.
- No paid API key required for the included improvements.
- Some websites still cannot load inside the embedded browser because they restrict iframe access.

---

**Version:** 3.6  
**Release Date:** December 28, 2026  
**Status:** Feature update
## [3.5] — Browser Voice Restoration

### Changed
- Removed the Kokoro neural voice system.
- Restored the browser's built-in speech synthesis.
- Removed the requirement to download a large neural voice model.
- Updated the voice settings to explain that the available voice depends on the browser and device.
- Added a browser voice test button.
- Simplified voice initialization.

### Purpose
The neural voice system encountered browser worker restrictions and loading problems. This version returns to the more compatible browser-based voice system.

---

## [3.4] — Direct Voice Loading Experiment

### Changed
- Attempted to remove the background voice worker.
- Changed the neural voice loading approach to run directly inside the browser page.
- Attempted to avoid Chrome's background worker restrictions.

### Notes
This experimental approach did not work reliably and was replaced in v3.5.

---

## [3.3] — Voice Diagnostics

### Added
- Visible neural voice loading status in Settings.
- A manual voice loading and retry button.
- More detailed voice failure messages.
- Improved troubleshooting information.

### Changed
- Made it easier to identify why the neural voice was failing to initialize.

---

## [3.2] — Browser and Voice Improvements

### Added
- More detailed neural voice loading and failure handling.
- Support for trying alternative Kokoro module loading sources.
- Improved voice initialization diagnostics.

### Changed
- Updated the Kokoro voice loading implementation.
- Improved handling of neural voice loading failures.
- Kept the British male George voice as the preferred neural voice.
- Prevented automatic Chrome voice fallback in this experimental version.

---

## [3.1] — Integrated Browser and Productivity Tools

### Added

**Built-in Browser**
- Open websites inside the JARVIS interface.
- Built-in address bar.
- Back and forward navigation.
- Refresh control.
- Open websites externally.
- Quick website shortcuts.
- Browser close control.
- Keyboard shortcuts for browser navigation.

**Productivity**
- Focus sessions with customizable durations.
- Ability to stop an active focus session.
- Copy the current browser URL.

### Changed
- Expanded the command system.
- Improved the interface to accommodate the integrated browser.
- Added information explaining why some websites cannot load inside embedded browsers.

---

## [3.0] — Memory and Task Management

### Added
- Local memory system.
- Ability to save information for future conversations.
- Ability to list saved memories.
- Ability to forget saved information.
- Task creation.
- Task listing.
- Task completion.
- Task clearing.
- Conversation recap command.

### Changed
- Replaced the ATLAS identity references with JARVIS.
- Updated assistant settings and interface labels.
- Updated the assistant's internal responses to use the JARVIS identity.
- Added local storage for memories and tasks.

---

## [2.6] — Neural Voice Loading Improvements

### Changed
- Updated the Kokoro module loading URL.
- Added WebGPU and WebAssembly loading options.
- Improved voice download progress reporting.
- Extended the neural voice loading timeout.
- Improved handling of voice initialization failures.

### Preserved
- British male George neural voice.
- Existing microphone functionality.
- Wake-word functionality.
- Existing interface and settings.
- Voice backup behavior.

---

## [2.5] — JARVIS Identity Update

### Changed
- Changed the assistant's wake phrase from "Hey ATLAS" to "Hey JARVIS".
- Updated the saved wake-name setting to preserve the new identity.
- Updated assistant identity references.

---

## [2.4] — Voice Initialization System

### Added
- Startup voice initialization screen.
- Neural voice download progress.
- Startup waiting system while the voice initializes.
- Browser speech fallback.
- British voice preference.
- Voice loading timeout protection.

### Changed
- Improved the startup experience.
- Added better handling for unsuccessful neural voice downloads.

---

## [2.3] — Neural Voice Loader Fix

### Changed
- Replaced the custom neural voice loading approach with the documented Kokoro loading method.
- Improved neural voice initialization.
- Improved voice loading error reporting.
- Retained the British male George voice as the default.

---

## [2.2] — JARVIS Identity and Neural Voice

### Added
- JARVIS identity and assistant presentation.
- Kokoro neural text-to-speech integration.
- British male George voice option.

### Changed
- Improved the assistant's voice experience.
- Updated the assistant's presentation toward the JARVIS concept.

---

## [2.0–2.1] — Intermediate Development

These were intermediate development versions between the original v1 releases and the documented v2.2 release.

Detailed feature-by-feature records for these versions are not currently available.

---

## [1.1] — JARVIS Fixed

### Fixed
- Microphone permission handling.
- Repeated microphone permission prompts.
- Backend connection diagnostics.
- "Failed to fetch" troubleshooting.
- Wake-word listening restart behavior.
- British voice selection and speech settings.

### Changed
- Improved the assistant's JARVIS-inspired personality.
- Improved voice configuration.
- Improved reliability of the original assistant.

---

## [1.0] — Initial Release

The original JARVIS project.

### Features
- Initial browser-based assistant interface.
- HTML, CSS, and JavaScript frontend.
- Python backend.
- AI-powered conversational responses through the OpenAI API.
- Microphone input using browser speech recognition.
- Text-to-speech output.
- British English voice support where available.
- "Hey JARVIS" wake phrase.
- Conversation history during the active session.

### Limitations
- Required a separate Python backend.
- Required an external AI service.
- Did not have persistent personal memory.
- Did not include an integrated browser.
- Did not have the later task management system.

---

## Current Development Status

**Latest Version: 3.5**

JARVIS continues to evolve, with future development focused on improving conversational intelligence, expanding assistant capabilities, enhancing browser functionality, and introducing more useful automation features.

---

*J.A.R.V.I.S. — Just A Rather Very Intelligent System.*
