# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## My Configuration

### TTS
- Primary provider for reply audios: OpenAI TTS (`tts-1`), MP3 output
- Preferred default voice for OpenAI replies: `alloy` unless Eric asks otherwise
- Local fallback: Kokoro TTS with voice `em_alex` (male, warm)
- Local API: http://localhost:8880/v1/audio/speech

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.
