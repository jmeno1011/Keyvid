# KeyVid

KeyVid is a Chrome extension for controlling online videos with keyboard shortcuts on sites you choose.

Current version: `1.6.1`

## What It Does

KeyVid adds keyboard controls to HTML5 video players after you register a site from the extension popup. It stays disabled on unregistered sites, so the shortcuts only affect video pages you explicitly allow.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Right Arrow` | Seek forward by the configured number of seconds |
| `Left Arrow` | Seek backward by the configured number of seconds |
| `Up Arrow` | Increase volume by 5% |
| `Down Arrow` | Decrease volume by 5% |
| `Space` | Play or pause when no editable field is focused |
| `F` | Toggle fullscreen |
| `M` | Toggle mute |

## Features

- Site-based activation through the popup
- Add or remove the current site in one click
- Manually add, edit, and delete registered site patterns
- Path-aware site registration, such as `example.com/watch`
- YouTube Shorts-aware current-site registration
- Registered site list with show/hide control
- Configurable seek interval from 1 to 60 seconds
- Configurable on-screen indicator position
- On-screen feedback for playback, seek, volume, mute, and progress
- YouTube player volume and mute synchronization through `youtube-bridge.js`
- Local-only settings stored with `chrome.storage.local`

## Site Registration

Sites can be registered from the popup by using the current page button or by typing a site manually.

Supported examples:

- `youtube.com`
- `vimeo.com`
- `example.com/watch`
- `https://example.com/videos`

KeyVid normalizes URLs before saving them. It removes `www.`, ignores unsupported protocols, trims trailing slashes, and treats a registered path as matching that path and its child paths.

## Popup Settings

The popup manages:

- Current site enabled or disabled state
- Registered site list
- Manual site add/edit form
- Indicator position: center, top-left, top-right, bottom-left, bottom-right
- Seek interval in seconds

## Project Files

| File | Purpose |
| --- | --- |
| `manifest.json` | Chrome Manifest V3 configuration, permissions, popup, icons, content script, and web-accessible YouTube bridge |
| `popup.html` | Popup markup and styling |
| `popup.js` | Popup state, site registration, settings, storage sync, and direct-file preview fallback |
| `content.js` | Video detection, keyboard handling, activation checks, indicator rendering, and setting listeners |
| `youtube-bridge.js` | Injected helper for YouTube player volume and mute synchronization |
| `icon.png` | Extension icon |
| `store-icon.png` | Chrome Web Store icon |
| `screenshot.png` | Store/UI screenshot reference |
| `chrome-extension-register.md` | Chrome Web Store registration and privacy copy |

## Permissions

KeyVid uses the following permissions:

- `activeTab`: reads the current tab URL in the popup so the current site can be added or removed.
- `storage`: saves registered sites and popup settings locally in the browser.

Chrome loads the content script on HTTP and HTTPS pages so KeyVid can check whether each page matches a locally registered site. KeyVid activates video controls only on matching pages. Only `youtube.com`, its subdomains, and `youtu.be` can load the web-accessible YouTube bridge.

## Privacy

KeyVid does not collect analytics, browsing history, personal information, technical identifiers, or usage logs. Registered sites and settings stay in local browser storage and are not sent to external servers.

## Local Installation

1. Open Chrome and go to `chrome://extensions`.
2. Enable `Developer mode`.
3. Click `Load unpacked`.
4. Select this project folder.
5. Pin KeyVid from the extensions menu.
6. Open a video page, add the site from the popup, then use the keyboard shortcuts.

## Development Notes

This is a plain Chrome extension project with no build step. Edit the source files directly, then reload the unpacked extension from `chrome://extensions`.
