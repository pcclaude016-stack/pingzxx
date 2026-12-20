# PingzX Web

A responsive, installable-style browser dashboard for measuring rough response time to public endpoints.

## Run it
- Open `index.html` in a modern browser for basic use.
- For PWA installation/offline shell, serve this folder over HTTPS (or localhost). A simple option is Python's `python -m http.server 8000` from this folder, then open `http://localhost:8000` on the same device.
- To install on Android, host it on an HTTPS website, open it in Chrome, then use Chrome menu > Add to Home screen / Install app (wording varies).

## Limitations
This browser version measures image-request response time, not ICMP ping. Cross-origin, browser cache, endpoint availability, and network routing can affect results. It does not optimize the carrier network. Browsers may throttle background timers, so it cannot provide reliable always-on background monitoring. For persistent background operation, use a native Android foreground service.

No backend, account, or API key is required.
