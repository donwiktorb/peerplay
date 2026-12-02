# Privacy Policy — PeerPlay

**Effective date:** November 25, 2026  
**Applies to:** PeerPlay – Watch YouTube Together (`peerplay@boskie.network`, Firefox & Chrome/Chromium, v1.0.1+)

## Summary

PeerPlay is a serverless, peer-to-peer browser extension for Firefox and Chromium-based browsers (Chrome, Edge, Brave). The developer operates **no backend servers, no databases, no signaling servers, no user accounts, no analytics, and no telemetry**. We never collect, store, sell, or receive any of your personal data.

Because PeerPlay synchronizes playback directly between participants over WebRTC, certain session data is transmitted outside your local browser **only while you explicitly participate in a watch room**.

## Data Transmitted During an Active Watch Party

No network connections are opened and no data leaves your browser until you explicitly click **Create Watch Room** or **Join Room**.

When you are in an active watch party:

1. **Peer-to-Peer Playback State (`browsingActivity` and `websiteActivity`):**
   - **What is shared:** Current YouTube video ID, video title, optional playlist ID/index, playback state (playing/paused/buffering/ended), playback timestamp, playback speed, and your optional local display name.
   - **Who receives it:** Only the other participants connected directly to the same watch room over encrypted WebRTC `RTCDataChannel` connections.
   - **Retention:** Ephemeral in memory only; discarded when the room closes.

2. **Direct Peer-to-Peer Network Routing (WebRTC / STUN / Optional TURN):**
   - Establishing direct WebRTC connections requires ICE/STUN negotiation. By design of WebRTC, other participants in your watch room can observe your public IP address (and network interface candidates permitted by Firefox).
   - Default public STUN servers (`stun.l.google.com`, `stun1.l.google.com`, `stun.cloudflare.com`, configurable in Settings) observe your IP address solely to report your NAT-mapped address.
   - If you configure a custom TURN server in Settings, your credentials are stored strictly locally in `browser.storage.local` and used only with that TURN server.

3. **Encrypted Decentralized Signaling (Public Nostr Relays):**
   - In Automatic signaling mode, WebRTC handshake envelopes (SDP offers, SDP answers, and ICE candidates) are encrypted end-to-end with **AES-256-GCM** using a key derived from the 192-bit room secret via HKDF-SHA256, signed with a random per-session keypair, and published as NIP-01 ephemeral events (`kind: 29333`, never persisted by compliant relays) to configurable public Nostr relays (`wss://nos.lol`, `wss://relay.primal.net`, `wss://relay.snort.social`, `wss://nostr.mom`).
   - **Never sent to relays:** YouTube URLs, video IDs, video titles, playback state, display names, or the raw room secret.
   - **Visible to relay operators:** Standard WebSocket connection metadata (your IP address, connection timing) and an opaque hashed room topic tag.
   - Users who prefer zero third-party signaling relays can use the built-in **Manual Copy-Paste Fallback** mode.

4. **Invitation Links & Local Browser History:**
   - Portable invite links place the room secret in the URL fragment (`https://www.youtube.com/watch?v=<id>#ytt=<secret>`). Browsers do not transmit URL fragments in HTTP requests or `Referer` headers.
   - An early `document_start` script immediately strips `#ytt=...` from `window.location` before YouTube page scripts execute.
   - Note: Opening a clickable invite URL may still cause Firefox to record the initial URL in your local browser history prior to stripping. If you want zero local history trace, copy and paste the `ytt:...` room code into the extension popup instead.

## Local Storage

Your preferences (optional display name, theme, overlay toggle, relay URLs, STUN/TURN servers, and sync thresholds) are stored strictly locally in Firefox's `browser.storage.local` (under key `ytt_user_settings_v1`) and are never synchronized to any developer server.

## Permissions Justification

- `storage`: Stores your local preferences.
- `alarms`: Runs a lightweight 1-minute watchdog while a watch room is active.
- `offscreen` *(Chrome / Chromium build only)*: Creates a hidden `WEB_RTC` offscreen document solely while a watch room is active because Chrome MV3 Service Workers do not expose `RTCPeerConnection`; closed automatically when you leave the room.
- `https://www.youtube.com/*`: Integrates with YouTube's HTML5 video player, strips `#ytt=` invite fragments early, and renders the optional in-page room status pill.

## Third-Party Websites

Each participant streams video and audio directly from YouTube under YouTube's own terms and privacy policy. PeerPlay never blocks, skips, mutes, or modifies YouTube advertisements.

## Contact

For privacy questions or security disclosures, open an issue on the `peerplay` repository linked from the Mozilla Add-ons listing page.
