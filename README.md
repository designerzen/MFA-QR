# MFA-QR

**Two-way QR second factor: the phone reads a QR code off the screen, and the computer reads a QR code back off the phone, both at once.**

> Status: design stage. This README is the specification and plan. No code exists yet.

Most second-factor schemes need the phone to be online (push approvals) or need the user to read and type a number (TOTP, SMS, bank "photoTAN" readers). Most computers now have a webcam, so the code can travel back by camera too.

The user holds the phone up with its **screen facing the monitor**, like holding up a mirror:

- The phone's **front (selfie) camera** reads the **challenge QR** on the monitor.
- The phone signs the challenge with a key created on the phone at enrolment, and shows the answer as a **response QR** on its own screen.
- The computer's **webcam**, sitting on the monitor, reads that response QR.

Both directions run continuously. The challenge on the monitor changes every few seconds, and the phone keeps reading the newest one and updating its response. There is no countdown for the user to beat: if a code expires, the next one has already replaced it. The user only holds the phone up until the login completes.

The phone **never needs a network connection**: the two QR codes carry all the data. Enrolment works the same way. The only time the phone must be online is when the app is first installed.

**This is an optional path, not a replacement.** It is a simpler way to complete a second factor, offered next to whatever the site already supports (passkeys, security keys, authenticator codes). Nobody should be required to use it.

---

## Contents

- [Decisions so far](#decisions-so-far)
- [How it works](#how-it-works)
- [Components](#components)
- [Protocol](#protocol)
- [Cryptography](#cryptography)
- [Security model](#security-model)
- [Accessibility and guidance](#accessibility-and-guidance)
- [Camera and QR engineering](#camera-and-qr-engineering)
- [Prior art](#prior-art)
- [Tech stack](#tech-stack)
- [Proposed repository layout](#proposed-repository-layout)
- [Roadmap](#roadmap)
- [Open questions](#open-questions)

---

## Decisions so far

| Question | Decision |
| --- | --- |
| Is this the main login method? | **No.** It is an optional, simpler path alongside the site's other methods. |
| Does the phone need a network? | **No.** The phone works fully offline once the app is installed. Everything passes through the two QR codes. |
| How is the phone held? | **Screen facing the monitor.** The front camera reads the monitor and the webcam reads the phone screen, in one pose. |
| Time limits | **Rolling challenges.** The monitor shows a fresh challenge every few seconds and the phone keeps up, so the user never sees a countdown. |
| What does the computer log into? | **A web app in a desktop browser.** The login page reads the webcam with `getUserMedia`. |
| Stack | **TypeScript throughout.** Node server, browser login client, and an installable **PWA** as the "mobile app". |
| Factor type | Second factor ("something you have"), used after a first factor such as a password. It is not passwordless (yet; see [Roadmap](#roadmap)). |

---

## How it works

### Login

```mermaid
sequenceDiagram
    actor U as User
    participant B as Desktop browser (login page + webcam)
    participant S as Server
    participant P as Phone PWA (offline)

    U->>B: Username + password
    B->>S: POST /login (first factor)
    S-->>B: Login session + first signed challenge
    B->>B: Show challenge QR, webcam preview, start scanner
    U->>P: Unlock phone, open app, tap "Sign in"
    U->>P: Hold phone up, screen facing the monitor
    loop Until signed in
        S-->>B: New signed challenge every few seconds
        B->>B: Replace challenge QR
        P->>B: Front camera reads newest challenge QR
        P->>P: Verify server signature and RP ID,<br/>sign it once (counter++)
        P->>P: Show response QR for that challenge
        B->>B: Webcam reads response QR
        B->>S: POST /login/mfa (response)
    end
    S->>S: Verify signature, nonce issued to this session<br/>and unexpired, counter increased
    S-->>B: Signed in
    B->>B: Show "done" QR, play success sound
    P->>B: Front camera reads "done" QR
    P->>U: Vibrate and say "Signed in to example.com", stop
```

**The monitor is the viewfinder.** The user cannot see the phone screen while holding it up, but the login page shows the webcam preview, so the user sees themselves and the phone like a mirror, with an outline showing where to hold it. Sound and vibration on both devices give the same guidance without needing to look (see [Accessibility and guidance](#accessibility-and-guidance)).

**Consent happens before raising the phone.** Tapping "Sign in" in the app is the approval. The app only reads and signs challenges in the 60 seconds after that tap, or until it sees the "done" code, whichever is first. It never signs in the background. The phone speaks the site name when it first reads a valid challenge ("Signing in to example.com"), so the user hears what is being approved without needing to see the screen.

**The "done" code.** The phone is offline, so it learns that the login worked from the screen: the login page shows a short `MQR1A:` acknowledgement QR. When the phone reads it, the phone stops signing and confirms with a vibration and a spoken message. A fake acknowledgement can only make the phone stop early, so it does not need a signature.

### Enrolment (also offline)

The user must already be signed in, for example with a password plus an existing factor or a recovery code, or during account creation.

```mermaid
sequenceDiagram
    actor U as User
    participant B as Desktop browser
    participant S as Server
    participant P as Phone PWA (offline)

    U->>B: "Add a phone"
    B->>S: POST /devices/enrol
    S->>S: Ephemeral ECDH key, enrolment nonce, expiry
    S-->>B: Enrolment offer (signed)
    B->>B: Show enrolment QR, webcam preview, start scanner
    U->>P: Open app, tap "Add account", hold phone up
    P->>B: Front camera reads enrolment QR
    P->>P: Verify offer, pin server public key + RP ID
    P->>P: Generate non-extractable P-256 signing key<br/>and ECDH key, derive HMAC key for fallback codes
    P->>P: Show enrolment response QR (device public keys + proof of possession)
    B->>B: Webcam reads enrolment response
    B->>S: POST /devices/enrol/complete
    S->>S: Verify proof, derive the same HMAC key, store device
    S-->>B: Device added
    B->>B: Show "done" QR and an 8-digit check code
    P->>U: Vibrate, show the same check code
```

At the end, both screens show the same short check code, derived from the shared secret, so the user can confirm the right phone was enrolled. Enrolment is rare, so the user looks at the phone for this one step.

### Fallback: typed code

If the computer has no webcam, the camera is blocked, or the response QR will not scan, the user can turn the phone round and type an **8-digit code** shown under the response QR.

- The code is an HMAC of the challenge, the same idea as OATH OCRA ([RFC 6287](https://www.rfc-editor.org/rfc/rfc6287)).
- It needs a **symmetric** key that both phone and server hold, because the server cannot recompute a signature. That key comes from the ECDH exchange during enrolment, so it is never shown on screen.
- It is weaker than the signed QR response: only about 26 bits of entropy, and the server has to store a secret. The server must limit attempts strictly, for example 5 per login session and a lockout per account.
- While the user is typing, the login page **pauses rotation**, so the challenge the code belongs to stays valid long enough to type it.

---

## Components

| Component | Runs on | Job |
| --- | --- | --- |
| **Server** (`server/`) | Node | First-factor login, session state, issuing rolling signed challenges, verifying responses, device registry, rate limiting, audit log. |
| **Login client** (`web/`) | Desktop browser | Shows challenge, enrolment and "done" QRs, shows the webcam preview as a viewfinder, runs the scanner, gives sound and screen-reader guidance, offers the typed-code fallback. |
| **Authenticator PWA** (`authenticator/`) | Phone browser, installed to home screen | Reads QRs with the front camera, stores keys, shows response QRs, gives sound and vibration feedback, uses motion sensors to pick sharp frames. Works offline through a service worker. |
| **Protocol library** (`protocol/`) | Shared | Binary payload formats, Base45 encoding, signing input construction, test vectors. Used by all three so they cannot drift apart. |

---

## Protocol

### Encoding

- Payloads use a **fixed binary layout**. Fields are listed below, big-endian.
- Binary is encoded with **Base45** ([RFC 9285](https://www.rfc-editor.org/rfc/rfc9285)) and placed in a QR code in **alphanumeric mode**. Base45 was designed for exactly this case and is used by the EU Digital COVID Certificate. It avoids the trouble that QR *byte* mode causes when scanners return text and guess a charset, which can corrupt raw bytes.
- Every payload starts with a text prefix that names its type and version, so a stray QR code is rejected at once: `MQR1C:` (challenge), `MQR1R:` (response), `MQR1A:` (done), `MQR1E:` (enrolment offer), `MQR1F:` (enrolment response). All of these characters are in the QR alphanumeric set.

### Rolling challenges

- A **login session** lasts as long as the login page is open, up to a server limit (for example 10 minutes).
- Within it, the server issues a new **challenge** every few seconds (for example every 10 seconds), each with its own nonce and a short TTL (for example 20 seconds). The overlap means the response to the previous challenge is still accepted while the next one is on screen.
- The login page fetches new challenges over the browser's normal connection (polling or server-sent events). Only the phone is offline.
- The phone signs **each challenge once** and keeps showing that response until a newer challenge appears, so the counter does not race ahead while the user holds still.
- The server accepts a response for any unexpired challenge issued to *this* login session, and only one success per session.

### Challenge (server → phone)

| Field | Bytes | Notes |
| --- | --- | --- |
| `version` | 1 | `0x01` |
| `serverKeyId` | 2 | Which server signing key; allows key rotation |
| `rpIdHash` | 8 | Truncated SHA-256 of the relying-party ID (`example.com`); the phone matches it against enrolled accounts |
| `accountHandle` | 8 | Random per-enrolment handle, not the username |
| `nonce` | 16 | Random, single-use, tied to the login session |
| `issuedAt` | 4 | Unix seconds |
| `ttl` | 2 | Seconds the challenge is valid for |
| `contextLen` + `context` | 1 + ≤ 48 | UTF-8 text the phone can speak or show: browser, OS, rough location |
| `serverSig` | 64 | ECDSA P-256 (r‖s) over all fields above |

Size is about 154 bytes, or about 231 Base45 characters: roughly a version 9 QR at error-correction level M. That is easy for a phone camera to read off a monitor.

### Response (phone → computer)

| Field | Bytes | Notes |
| --- | --- | --- |
| `version` | 1 | `0x01` |
| `deviceId` | 8 | Set during enrolment |
| `counter` | 4 | Increases with every signature; the server rejects values that do not increase, which shows if a key was cloned |
| `flags` | 1 | Bit 0: user tapped "Sign in". Bit 1: user verified with the app PIN |
| `deviceSig` | 64 | ECDSA P-256 (r‖s); see below |

Size is 78 bytes, or 117 Base45 characters: roughly a **version 5 QR at level M**. It is kept that small on purpose, because a webcam reading a phone screen is the weakest link (see [Camera and QR engineering](#camera-and-qr-engineering)). The nonce is not echoed back; the server tries the session's unexpired challenges, of which there are at most two.

### Done (computer → phone)

| Field | Bytes | Notes |
| --- | --- | --- |
| `version` | 1 | `0x01` |
| `nonceTag` | 8 | First 8 bytes of the nonce that was accepted, so the phone knows it is its own login |

Unsigned on purpose: the only effect is that the phone stops signing.

### Signing input

```
deviceSig = ECDSA-P256-SHA256(deviceKey,
    "MFA-QR v1 login" ‖ 0x00 ‖
    challengeBytes (all fields including serverSig) ‖
    deviceId ‖ counter ‖ flags)
```

The domain-separation string stops a login signature from being reused as any other kind of message, such as an enrolment proof.

### Fallback code

```
code = HOTP-style dynamic truncation of
       HMAC-SHA256(fallbackKey, "MFA-QR v1 code" ‖ 0x00 ‖ nonce ‖ counter)
       mod 10^8
```

The code is 8 digits, shown as `1234 5678`. The server accepts the code for the paused challenge only, and only for counter values in a small look-ahead window.

### Enrolment payloads

- **Offer** (`MQR1E:`): version, server key ID, server signing public key (33 bytes, compressed), RP ID (text, so the phone can speak or show it), account handle, display name (≤ 32 bytes), server ephemeral ECDH public key (33 bytes), enrolment nonce, issued-at, TTL, and a server signature. This is the largest payload, about 230 bytes, so it is shown large on screen.
- **Response** (`MQR1F:`): version, device ID, device signing public key (33 bytes), device ECDH public key (33 bytes), and a proof-of-possession signature over the offer. About 139 bytes, which is close to a version 8 QR at level M.
- `fallbackKey = HKDF-SHA256(ECDH(serverEphemeral, deviceEcdh), salt = enrolmentNonce, info = "MFA-QR v1 fallback")`.

**Trust on first use.** The phone pins the server's public key and RP ID from the offer. This is safe only if the user scans an offer on the genuine site. An attacker who gets the user to enrol on a phishing page enrols the attacker's server, not the real site's, so that attack gains nothing against the real site.

---

## Cryptography

| Purpose | Algorithm | Where the key lives |
| --- | --- | --- |
| Server signs challenges and offers | ECDSA P-256 / SHA-256 | Server KMS or HSM; rotated by `serverKeyId` |
| Phone signs responses | ECDSA P-256 / SHA-256 | WebCrypto key on the phone, `extractable: false`, kept in IndexedDB |
| Fallback-key agreement | ECDH P-256 + HKDF-SHA256 | Ephemeral on the server; non-extractable on the phone |
| Fallback code | HMAC-SHA256 | Non-extractable HMAC `CryptoKey` on the phone; encrypted at rest on the server |

- **P-256 rather than Ed25519.** Ed25519 now works in WebCrypto in all major browsers, but P-256 works on older phones and leaves a path to hardware-backed keys (WebAuthn, secure enclaves), which use P-256. The payload has a version byte, so the algorithm can change later.
- **Non-extractable is not the same as hardware-backed.** A WebCrypto key created with `extractable: false` cannot be read out by JavaScript, including the app's own code or an XSS attack, but the browser stores it in its profile on disk. An attacker with root access to the phone or a forensic image of it could recover it. The response counter makes a cloned key detectable. Native apps or the WebAuthn mode in the [Roadmap](#roadmap) give hardware-backed keys.
- **The app PIN is a user-interface lock, not encryption.** A PWA cannot require a biometric or PIN before using a WebCrypto key. Wrapping the key with a PIN-derived key would make it extractable while it is unwrapped, and a short PIN can be brute-forced offline. The MVP relies on the phone's own screen lock plus an optional app PIN checked in the app. Real user verification comes with WebAuthn mode.
- Signatures are converted between WebCrypto's raw `r‖s` format and DER only where a library needs DER. The wire format is always raw 64-byte `r‖s`.

---

## Security model

### What it protects against

| Threat | Mitigation |
| --- | --- |
| Stolen password alone | The attacker needs the enrolled phone. |
| Replay of a captured response QR (shoulder-surfing, screen recording) | Single-use nonce, short TTL, tied to the login session that requested it, counter must increase. |
| Forged or tampered challenge QR | The phone checks the server signature against the key pinned at enrolment and rejects anything else. |
| Someone pointing a screen at the user's phone | The phone only signs in the 60 seconds after the user taps "Sign in", and says aloud which site it is signing for. |
| Cloned phone key | The counter goes backwards or repeats, so the server flags the device and stops trusting it. |
| SIM swap or SMS interception | Not relevant: no SMS and no network. |
| Push fatigue ("MFA bombing") | There are no pushes. The user has to be at the computer and actively hold up the phone. |
| Server database leak | Device signing keys are public keys and are useless to an attacker. Fallback HMAC keys must be encrypted at rest; a leak of those exposes typed codes only. |

### What it does not protect against

**Real-time phishing relay.** This is the important limit, and it should be stated plainly to anyone who adopts the scheme.

1. The user visits `examp1e.com`, a phishing site, and enters their password.
2. The phishing server logs in to the real `example.com` with that password and receives genuine signed challenges.
3. The phishing page shows those genuine challenge QRs. The phone verifies them (they are genuine) and says "Signing in to example.com".
4. The phishing page reads the response QRs through the user's webcam and passes them on.

The phone cannot tell which site is on the screen, because it only sees pixels. It cannot check the browser's origin the way WebAuthn does. In this respect MFA-QR is as phishable as TOTP or push approvals. These steps reduce the risk but do not remove it:

- Speak or show **context** from the challenge: the browser, OS and rough location the server actually sees. The attacker's session will report the attacker's details, which may sound wrong to the user.
- Require a fresh first factor for each login session, and cap the session length.
- Use risk signals on the server, such as a first factor arriving from an IP that is not the user's.

This is one reason MFA-QR is an **optional** path: where phishing resistance matters, sites should also offer WebAuthn or passkeys.

**Other limits:**

- Malware on the computer can watch the webcam and the screen and ride the authenticated session. This is true of every MFA scheme except those bound to hardware.
- A compromised phone can sign anything.
- Losing the phone, or clearing the browser data on it, loses the keys. Users need recovery codes or a second enrolled device.

### Privacy

- Webcam frames are decoded **in the browser** and are never uploaded. The login page stops the camera as soon as the login completes or is cancelled.
- The challenge carries a random account handle, not the username.

---

## Accessibility and guidance

MFA-QR is meant as a simpler option, and some of its properties suit people who find other methods hard:

- **Nothing to read or type.** No copying digits between devices. This avoids the "cognitive function test" that WCAG 2.2 success criterion 3.3.8, *Accessible Authentication (Minimum)*, asks sites not to depend on.
- **No countdown.** Rolling challenges mean there is never a code that runs out mid-task.
- **Works offline.** No signal or data plan needed on the phone.
- **One pose, one tap.** Tap "Sign in", then hold the phone up facing the monitor until it vibrates.

It will not suit everyone. Aiming a phone is hard for some blind users and some people with limited grip, and some people have no smartphone or webcam. That is why it is an option and not a requirement.

### Sound and vibration guidance

Both devices can tell the user what is happening without the user needing to see anything. It works like a car's parking sensor.

**How each device knows where the code is.** QR decoders report the position of the code they find, not just its contents: `BarcodeDetector.detect()` returns a `boundingBox` and four `cornerPoints` for each code. From those:

- **Left/right and up/down offset** = centre of the box compared with the centre of the camera frame.
- **Distance** = size of the box compared with the frame. Too small means too far away; cut off at the edges means too close.
- **Tilt** = how far the four corners are from a square.

A blurry code often cannot be decoded at all, so it reports no position. To guide the user before the code is readable, each QR is drawn inside a **thick, high-contrast frame** (for example a bright border with solid corner blocks). Finding that frame in a low-resolution image is a simple and fast job (threshold the image, find the largest bright rectangle), and it works even when the QR inside is too blurred to read.

**Turning position into sound** (Web Audio API, `AudioContext` with an `OscillatorNode` and a `StereoPannerNode`):

| Position | Sound |
| --- | --- |
| No code seen | Silence, or a slow soft tick to show the scanner is running |
| Code seen, off-centre | Tone panned left or right toward the side to move to; pitch rises as it gets closer to centre |
| Too far / too close | Beeps that speed up as the distance gets right, like a parking sensor |
| Steady and readable | Continuous tone |
| Signed in | Short rising chime |
| Problem (wrong site, unknown account) | Low double buzz, plus a spoken explanation |

Spoken messages use the browser's built-in text-to-speech (`speechSynthesis.speak()`), for example "Move the phone left", "Hold still", "Signed in to example.com".

**On the computer.** The login page does all of this with the computer's speakers, because its webcam can see the phone. It also writes the same messages to an `aria-live` region, so screen readers announce them, and shows them as large text next to the webcam preview.

**On the phone.**

- **Vibration:** `navigator.vibrate(pattern)`, for example `[40]` for "code found", `[40, 60, 40]` for "hold still" and `[200]` for "signed in". This works in Chrome and other browsers on Android. **iOS Safari does not support the Vibration API**, so on iPhone the phone uses sound only, and the computer's sound guidance does most of the work.
- **Sound:** the same Web Audio tones. Browsers only allow sound after the user has touched the page, so the "Sign in" tap also starts the audio. On iPhone, the ring/silent switch can mute web audio; Safari's `navigator.audioSession.type = "playback"` asks for sound that ignores the switch, where it is supported.

Both devices give feedback because each sees a different code: the phone knows whether it can read the monitor, and the computer knows whether it can read the phone.

### Steadying shaky hands with motion sensors

Tremor (Parkinson's, essential tremor, or simply tired arms) blurs camera frames. The phone's gyroscope and accelerometer can help in three ways:

1. **Read only the sharp frames.** Most tremor is a back-and-forth movement, so it momentarily stops at each end of the swing. The phone watches its rotation speed (`DeviceMotionEvent.rotationRate`, or the `Gyroscope` sensor in Chrome on Android) and tries to decode frames captured when the phone is nearly still. This saves battery and gives cleaner reads. It needs no change to the protocol.
2. **Steady the code on screen (experimental).** The phone shifts the response QR on its own screen in the opposite direction to its movement, as camera image stabilisation does. Sensor delay limits how well this works at tremor speeds (about 4–6 swings a second), so it needs testing with real users before relying on it.
3. **Make the code easier to read.** When the phone detects a lot of movement, it shows the response QR larger and with stronger error correction, and the computer decodes more frames per second and keeps the sharpest ones.

On iPhone, motion sensors need permission (`DeviceMotionEvent.requestPermission()`), which must be asked for during a tap. The "Sign in" tap asks for it.

A **phone stand** also removes shaking entirely: prop the phone facing the monitor, tap "Sign in", and wait for the chime.

---

## Camera and QR engineering

The hard parts here are practical, not cryptographic.

**Phone front camera reading the monitor:**

- Front cameras are fixed-focus at about arm's length, which suits a monitor 30–60 cm away. Show the challenge QR large, at whole-pixel module sizes with `image-rendering: pixelated`.
- Front-camera frames may come out **mirrored** on some devices. A mirrored QR code will not decode with every decoder, so if a frame shows the outline but does not decode, flip it horizontally and try again.
- Request the front camera with `facingMode: "user"`.

**Webcam reading the phone screen (the weaker direction):**

- Laptop webcams are often fixed-focus and only 720p. Keep the response QR **small (version 5 or lower) and as large as the phone screen allows**, with a wide quiet zone.
- Phone screens reflect light and may be dimmed by auto-brightness. A web page **cannot set screen brightness**. Use a white background with black modules, full-screen display, and the Screen Wake Lock API so the screen does not dim. A bright phone screen also lets the webcam use a shorter exposure, which reduces blur from shaking.
- Ask for 1280×720 or higher and decode about 10–15 frames per second in a Web Worker.

**Decoding in the browser:**

- The native [`BarcodeDetector`](https://developer.mozilla.org/docs/Web/API/Barcode_Detection_API) API is available only on some platforms (Chromium on Android, macOS and ChromeOS). It is disabled in Safari and is not reliably present in Chrome on Windows. Feature-detect it and fall back to the [`barcode-detector`](https://www.npmjs.com/package/barcode-detector) polyfill, which wraps ZXing compiled to WebAssembly. **Serve the `.wasm` file yourself** instead of from the default CDN, and check its hash.
- Generate QR codes with a maintained encoder (for example `qrcode` on npm), with the mode set explicitly to alphanumeric.

**PWA on the phone:**

- iOS has had a long run of camera bugs in home-screen web apps. Camera permission is not always remembered, and the stream can freeze or stop when the route changes. Keep the scanner on a **single route** that is never navigated away from, and test on real iPhones every release.
- Home-screen web apps on iOS have storage separate from Safari. Deleting the app deletes the keys. Call `navigator.storage.persist()` on every platform, and make users enrol a second device or save recovery codes.
- The service worker caches the whole app, so after one online install it opens and works in airplane mode.

---

## Prior art

| Scheme | Similar | Different |
| --- | --- | --- |
| **Cronto / photoTAN** (banking) | The phone reads a code off the screen, offline, and signs the transaction details. | The answer is typed back by hand. MFA-QR sends it back by webcam. |
| **OATH OCRA** ([RFC 6287](https://www.rfc-editor.org/rfc/rfc6287)) | Standard offline challenge-response codes. | Used here only for the typed fallback. |
| **WebAuthn hybrid transport** (passkey "use a phone" QR) | Desktop shows a QR, phone scans it. | Uses Bluetooth to prove the phone is nearby and a cloud relay for the data. It is phishing-resistant, but needs Bluetooth and a network. |
| **WhatsApp / Signal desktop linking** | Phone scans a QR on the screen. | Both devices are online. It is linking, not per-login MFA. |
| **SQRL** | The phone scans a QR to log in. | The phone posts to the server, so it must be online. |
| **QRLJacking** (attack) | The known attack on "scan this QR to log in" schemes. | This is the relay attack described above; MFA-QR is exposed to it in the same way. |

As far as this investigation found, using the **webcam as the return channel**, in a single pose with continuously rolling challenges, is not a common pattern. That is the new part of this project.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | TypeScript (strict) everywhere |
| Server | Node LTS with Fastify (or Hono), PostgreSQL for users, devices and sessions |
| Login client | Plain TypeScript and Vite; it is one page, so no framework is needed |
| Authenticator | Vite PWA (`vite-plugin-pwa`) with a service worker, IndexedDB through `idb` |
| Crypto | WebCrypto (`crypto.subtle`) in the browser and on the phone; `node:crypto` WebCrypto on the server, so all three share the same code |
| QR decode | Native `BarcodeDetector`, otherwise the `barcode-detector` polyfill (ZXing WASM) |
| QR encode | `qrcode` |
| Guidance | Web Audio API, `speechSynthesis`, `navigator.vibrate`, `aria-live`, `DeviceMotionEvent` / `Gyroscope` |
| Base45 | A small in-repo implementation (RFC 9285) with test vectors |
| Tests | Vitest for unit tests and protocol test vectors; Playwright with fake-camera video (`--use-file-for-fake-video-capture`) for end-to-end tests |

---

## Proposed repository layout

```
MFA-QR/
├─ protocol/        Shared: payload codecs, Base45, signing input, test vectors
├─ server/          Node API: login, rolling challenges, verification, device registry
├─ web/             Desktop login page: QR display, webcam viewfinder, guidance, fallback input
├─ authenticator/   Phone PWA: scanner, key store, response display, sound/vibration, motion sensors
├─ e2e/             Playwright tests that feed QR frames through a fake camera
└─ docs/            Threat model, payload diagrams, UX and accessibility notes
```

The repository will be an npm or pnpm workspace with one `tsconfig` base.

---

## Roadmap

1. **Protocol library.** Codecs, Base45, signing inputs, fixed test vectors. Testable without any camera.
2. **Loopback demo.** Server, login page and PWA on localhost, with rolling challenges and the single-pose flow. Check that response QRs read reliably on several webcams and phones.
3. **Guidance.** Outline detection, sound and spoken guidance on both devices, vibration on Android, gyro-gated frame selection.
4. **Enrolment.** ECDH, fallback codes, device list, revocation, recovery codes.
5. **Hardening.** Rate limits, audit log, encrypted fallback keys, server key rotation, CSP, self-hosted WASM.
6. **User testing.** Sessions with people with tremor, low vision and cognitive disabilities, before any accessibility claims are made publicly.
7. **WebAuthn mode (optional).** The phone PWA signs the challenge with a platform passkey instead of a WebCrypto key. This gives a hardware-backed key and real biometric or PIN verification, and still works offline. The cost is a larger response QR: a WebAuthn assertion is about 300 bytes, roughly a version 13 QR, because the browser's `clientDataJSON` must be sent as is. Whether webcams can read that reliably has to be tested.
8. **On-screen stabilisation (experimental).** Counter-shifting the response QR using the gyroscope, if testing shows it helps.
9. **Passwordless (optional).** Drop the first factor. Because of the relay attack, this needs careful review first.

---

## Open questions

1. **Consent.** Is tapping "Sign in" before raising the phone, plus the spoken site name, enough approval? Or should an app PIN be required each time?
2. **Who is the relying party?** One site, or a general authenticator that can hold accounts for many sites (like a TOTP app)? The protocol already allows many accounts per phone, but the server side would need a published integration spec.
3. **Recovery.** Recovery codes only, or also an admin reset for organisations?
4. **Typed fallback.** Keep the 8-digit code (it means the server stores a secret), or offer only the site's other login methods when there is no webcam?
5. **Animated QR codes.** If the WebAuthn mode's response is too dense for webcams, should it be split over two or three QR frames shown in turn?
