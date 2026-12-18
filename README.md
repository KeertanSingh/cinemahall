# Kotan

Watch together by sharing your screen. Create a room, send the code to friends, share a tab or window in up to 1080p, and chat. It runs entirely in the browser, with no backend, so it can be hosted free on GitHub Pages.

## Features

- **Rooms:** create a room and choose Private or Public. Join with a code or an invite link.
- **Public room list:** public rooms show on the home page for everyone. Private rooms never appear there.
- **Screen sharing:** share a screen, window or browser tab at 1080p 30 fps, 1080p 60 fps, or 720p 30 fps. Tab audio is shared when the browser allows it.
- **Chat:** real-time text chat with names and join/leave notices. There is no microphone.
- **Responsive:** works on Android, iPhone, tablets and desktop.
- **Keyboard friendly:** when the phone keyboard opens, the video stays at the top and the message box stays above the keyboard.
- **Video sizing:** the video box follows the real aspect ratio of the shared screen.
- **Themes:** light and dark, with a minimal glass design.

## How it works

Kotan is a single `index.html` file. Browsers connect directly to each other using WebRTC (peer to peer), so video and chat do not pass through a server.

- Peers find each other with Trystero (github.com/dmotz/trystero), using free public Nostr relays. This is only the introduction step.
- The public room list works by having everyone join a shared lobby. People inside public rooms announce them every 8 seconds, and any room not announced for 25 seconds disappears from the list.
- The login is a display name saved in your own browser (localStorage). There are no real accounts or passwords.

## Run it

**Locally:** open `index.html` through a local server (for example, run `python3 -m http.server` in the folder) and visit `http://localhost:8000`.

**On GitHub Pages:**

1. Create a repository and upload `index.html` and this README.
2. Go to Settings, then Pages.
3. Under Build and deployment, choose Deploy from a branch, pick `main` and `/ (root)`, then save.
4. Open `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Use it

1. Enter a display name.
2. Press Launch room (Private or Public), or join with a room code.
3. Press Share screen and pick a tab, window or screen.
4. Use the gear button for quality, invite link, theme and leave. Use the chat button to hide or show the chat.

## Limits

- **Viewers:** the sharer uploads a separate video stream to each viewer. At 1080p, expect about 3 to 5 viewers on a normal home connection.
- **Strict networks:** some networks block direct connections. Those users would need a TURN relay server, which is not included.
- **No history:** chat and rooms are not stored. When everyone leaves, the room is gone.
- **Private means unlisted:** anyone who has the room code can join.
- **Tab audio:** it is only shared in Chromium browsers (Chrome, Edge) when "Share tab audio" is ticked. Firefox and Safari are more limited.
- **Relays:** the free public relays can occasionally be slow or down.

## Customize

Colors are CSS variables at the top of the style section in `index.html`. The `:root` block is light mode and the `[data-theme=dark]` block is dark mode.

The app ID and relay list are near the top of the script, in the lines that start with `const APP` and `const cfg`. Change the app ID to any unique text to keep your rooms separate from other apps that use the same relays.

## Troubleshooting

- **Page is blank or nothing connects:** an ad blocker or VPN may be blocking esm.sh or the relays. Pause it and refresh.
- **Two devices cannot see each other:** one may be on a network that blocks peer-to-peer connections. Try a different network or mobile data.
- **Old version shows after an update:** hard refresh with Ctrl or Cmd + Shift + R.

## Tech

HTML, CSS and vanilla JavaScript. WebRTC through Trystero (Nostr strategy). No build step and nothing to install.
