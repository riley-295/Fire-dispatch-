# AI Fire Dispatch

A private, installable progressive web app for fictional fire-radio practice.

## Current features
- Random fictional dispatch calls
- Push-and-hold microphone transmission using browser speech recognition
- Spoken dispatch replies using device text-to-speech
- Transmission indicator, unit selector, repeat and clear controls
- Basic offline shell caching

## Important limitations
This first version uses browser speech recognition and speech synthesis, not a hosted AI voice service. Browser support varies; speech recognition may require an internet connection. Dispatch replies are simple local simulation logic, not a live AI conversation. Do not use this for real emergency communications.

## Run locally
Serve this folder over HTTPS or localhost. Open the site in a supported browser and allow microphone access.

## Install on iPhone
After deployment over HTTPS, open the site in Safari, tap Share, then Add to Home Screen.

## Deploy
Enable GitHub Pages for the repository using the main branch and root folder. No API keys are required for this starter version.
