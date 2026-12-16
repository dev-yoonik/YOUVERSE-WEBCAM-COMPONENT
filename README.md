![https://yk-website-images.s3.eu-west-1.amazonaws.com/LogoV4_TRANSPARENT.png](https://yk-website-images.s3.eu-west-1.amazonaws.com/LogoV4_TRANSPARENT.png)

# Youverse Webcam Component

[![License](https://img.shields.io/github/license/dev-yoonik/YOUVERSE-WEBCAM-COMPONENT)](https://github.com/dev-yoonik/YOUVERSE-WEBCAM-COMPONENT/blob/master/LICENSE)
[![Version](https://img.shields.io/github/v/release/dev-yoonik/YOUVERSE-WEBCAM-COMPONENT?display_name=tag)](https://github.com/dev-yoonik/YOUVERSE-WEBCAM-COMPONENT)

## Getting Started

```
npm install youverse-webcam-component
```

## How it works

Your **server** holds the API key, gets the license and receives the verdict. Your **page** only shows the component and forwards the sealed capture it hands over, it never sees the selfie or the verdict.

1. Your server gets a license ([License token](#license-token-jwt-setup)).
2. Your page shows the component with that license ([Integration via CDN](#integration-via-cdn)).
3. Your page forwards the sealed capture to Youverse ([Forward the capture (your page)](#forward-the-capture-your-page)).
4. Your server gets the verdict ([Get the verdict (your server)](#get-the-verdict-your-server)).
5. Your server tells your page what to show.

All API paths in this document are relative to the API base `https://web-sdk.youverse.id/strict/`.

## License token (JWT) setup

From your **backend service** (the API key never reaches the browser), get a license for each attempt:

```http
POST https://web-sdk.youverse.id/strict/auth-token
X-Api-Key: <your API key>
Content-Type: application/json

{"customer_bind": "user-48213", "txn": "order-8842-a1"}
```

```json
{"jwt": "eyJ..."}
```

- `txn`: your own new id for this attempt (8 to 128 letters, digits, `.`, `_` or `-`).
- `customer_bind`: the subject the result is tied to, 5 to 50 characters, returned as the result token's `sub`. Use an opaque id (`user-48213`), never personal data such as an email address.
- Get your API key from your Youverse dashboard at [https://www.youverse.id/](https://www.youverse.id/).

The license is valid for **60 seconds** and works **once**. Keep its `jti` (in the JWT payload) with your `txn`, and pass the license to the page as the `license` attribute:

```html
<youverse-webcam license="JWT_TOKEN" ...></youverse-webcam>
```

## Integration via NPM

Install `youverse-webcam-component`:

```
npm i youverse-webcam-component
```

Import `youverseWebcam` from `youverse-webcam-component` into your `.js` file:

```javascript
// If you use module bundler
import { youverseWebcam } from 'youverse-webcam-component';

// If you don't use module bundler
import { youverseWebcam } from './node_modules/youverse-webcam-component/js/dist/youverse-webcam.min.js';
```

> **Note:** Importing the component inside your app bundle lowers the trust of every capture (see [Load order](#load-order)). Prefer a `<script>` tag as the first element of `<head>`, as in [Integration via CDN](#integration-via-cdn); you can serve `js/dist/youverse-webcam.min.js` from your own assets.

Add the component name to the `.html` file.

```html
<youverse-webcam 
    license="JWT_TOKEN"
    cancel-verification="false"
    change-camera="true"
></youverse-webcam>
```

## Integration via CDN

Connect the script in your `.html` file. Here is the CDN link: `https://www.jsdelivr.com/package/npm/:package@:version/:file`

For example:

```html
<script src="https://cdn.jsdelivr.net/npm/youverse-webcam-component@4.0.0/js/dist/youverse-webcam.min.js"
        integrity="sha384-Cwcj7XDlwEUuKBK8GnitWvRIbeFPfCoLfN/9eACIbOHCpQdTxsql/SAGQpBOTZN5"
        crossorigin="anonymous"></script>
```

Then add the component to the page:

```html
<youverse-webcam 
    license="JWT_TOKEN"
    cancel-verification="false"
    change-camera="true"
></youverse-webcam>
```

> **Note:** The `integrity` attribute ensures the script has not been tampered with. Always load a fixed version: the hash only matches the version it was published with, so with `@latest` the script stops loading as soon as a new version is released. Each [release](https://github.com/dev-yoonik/YOUVERSE-WEBCAM-COMPONENT/releases) lists its version and hash. The `crossorigin="anonymous"` attribute is required when loading from a CDN.

### Load order

Place the component's `<script>` as **the first element of `<head>`**, before any other script on the page. When it loads, the component records the browser's native camera APIs and counts the scripts already in the page. If any script ran before it (a theme snippet, analytics, a tag manager, your app bundle), it cannot rule out that the script tampered with those APIs, and the capture is trusted less. If your site uses a Content-Security-Policy with nonces, give the tag the page's nonce.

### Supported browsers

Chrome, Edge, Safari (macOS, iOS and iPadOS) and Chromium-based browsers on Android. **Firefox is not supported** (desktop, Android and iOS): the component shows a "browser not supported" message instead of the camera and emits an `error` event (see [Error event](#error-event)).

### Content-Security-Policy

If your site sets a Content-Security-Policy, it must allow the following, or every capture is blocked:

Directive     | Value                                                         | Why
--------------|---------------------------------------------------------------|---------------------------------------------------------------
`script-src`  | `'wasm-unsafe-eval'`                                          | The capture is protected by a WebAssembly module compiled in the browser
`script-src`  | `blob:`                                                       | The face detection script is verified against its hash and then run from a `blob:` URL
`connect-src` | `https://cdn.jsdelivr.net` `https://raw.githubusercontent.com` | The face detection script and models are fetched from the CDN, with GitHub as fallback
`connect-src` | `https://web-sdk.youverse.id`                                  | The component opens its session and fetches the liveness challenges from the Youverse API

For example:

```
script-src 'self' 'nonce-…' blob: 'wasm-unsafe-eval'; connect-src 'self' https://cdn.jsdelivr.net https://raw.githubusercontent.com https://web-sdk.youverse.id
```

The photo is protected in a background worker started from a `blob:` URL. The `script-src blob:` above already allows it, unless your policy also sets `worker-src` (or `child-src`): then add `blob:` there too. Without it the capture still works, but the same work runs on the page itself, which freezes for about a second at the end of the capture.

### What your users see

1. **Selfie.** The user frames their face in the oval.
2. **A few cued movements.** On-screen instructions such as *turn your head to the left* or *smile*, a few seconds each.
3. **A screen flash.** The whole screen shows a brief sequence of colours.
4. **Hold still.** A moment of recording while the user keeps looking at the camera.

The challenges (movements and flash colours) are chosen by the Youverse service and revealed one at a time during the capture. The check must be finished within 2 minutes.

### One capture per session

Each license allows **one capture**. Once the capture is sent, or retaken, or fails after the challenges started, the component closes the camera and dispatches `YV_SELFIE_SESSION_ENDED` (see [Events](#events)). To try again, start a new attempt: a new license with a new `txn`, and a new `<youverse-webcam>` element.

## Attributes

 **Attribute**           | **Info**                                                                                             | **Data type** | **Default Value**                                       | **Values**       
-------------------------|------------------------------------------------------------------------------------------------------|---------------|---------------------------------------------------------|------------------
 **license**    | JWT license token required to authorize the component | string | - | string (required)
 **face-position-check** | Option for guided face positioning              | boolean       | true                                                    | true, false      
 **cancel-verification** | Option to cancel verification. If true, an option to cancel de verification will appear              | boolean       | true                                                    | true, false      
 **change-camera**       | Option to change camera. If true and if exist multiple cameras, an icon to switch camera will appear | boolean       | false                                                   | true, false      
 **locale**              | The language of the component interface                                                              | string        | en                                                      | en, pt, es, fr, de, it, nl, pl, ru, uk, cs, sk, hu, ro, el, hr, fi, sv, da, no, tr, ar, he, hi, bn, zh, ja, ko, th, vi, id, ms
 **color**               | The color of the component interface                                                                 | string        | #492280                                                 | hex color string 
 **background-color**               | Background color of the component interface                                                                 | string        | #fff                                                 | hex color string 
 **title-text**          | Text for the component title. Translation based on the language selected                             | string        | Take a selfie                                           | string           
 **info-text**           | Text for the component info. Translation based on the language selected                              | string        | Make sure that your face is in the frame and is visible | string                 

## Events

You can subscribe to the component events.

For example:

```javascript
document.addEventListener('YV_SELFIE_NEXT_STEP', (event) => console.log(event.detail));
```

### Type of events:

| **Event**                    | **Description**                                                | **Event Handling**                                           |
|------------------------------|----------------------------------------------------------------|--------------------------------------------------------------|
| **YV_SELFIE_NEXT_STEP**          | Event triggered when a selfie is taken                          | Handled by a designated event listener in the application(listener)    |
| **YV_SELFIE_CANCEL**             | Event triggered when cancellation occurs                       | Handled by a designated event listener in the application(listener)    |
| **YV_SELFIE_BLOCKED_ATTEMPT**    | Event triggered when the component blocks a capture (camera access or capture integrity) | Handled by a designated event listener in the application(listener)    |
| **YV_SELFIE_SESSION_ENDED**      | Event triggered when the session's single capture is over (see [One capture per session](#one-capture-per-session)) | Handled by a designated event listener in the application(listener)    |
| **YV_SELFIE_RESPONSE_NEXT_STEP** | Event to communicate with the component after YV_SELFIE_NEXT_STEP   | Dispatched by the application to signal handling components(dispatch)  |
| **YV_SELFIE_RESPONSE_CANCEL**    | Event to communicate with the component after YV_SELFIE_CANCEL      | Dispatched by the application to signal handling components(dispatch)  |

### Response Events

Type of events:

 **Event**                    | **Response Parameters** | **Usage** | **Description**                                                
------------------------------|-------------|------|----------------------------------------------------------------
 **YV_SELFIE_NEXT_STEP**          | `{ detail: { sid: string, sealed: Uint8Array } }` | `event.detail` | The session id and the capture (selfie, liveness recordings and integrity report), encrypted for Youverse: your page cannot read it. Forward it as described in [Forward the capture](#forward-the-capture-your-page), then dispatch `YV_SELFIE_RESPONSE_NEXT_STEP`. 
 **YV_SELFIE_CANCEL** | `null` | `null` | The user cancelled. Dispatch `YV_SELFIE_RESPONSE_CANCEL`. 
 **YV_SELFIE_BLOCKED_ATTEMPT** | `{ detail: { sid: string, sealed: Uint8Array } }` | `event.detail` | A sealed record of a capture the component blocked itself (camera access, capture integrity, or a session that ended without a capture). Forward it exactly like a capture: the attempt then ends as `reject` at once. 
 **YV_SELFIE_SESSION_ENDED** | `{ detail: { reason: string } }` | `event.detail.reason` | `submitted`: the capture was sent, your server waits for the result. `not_submitted`: no capture was sent (a retake, or a capture that failed); tell your server, and offer a new attempt with a new license and `txn`. Remove the element in both cases. This is not a verdict, and any script on the page could dispatch it. 

### Error event

When the component cannot start in the current browser (for example, Firefox), it dispatches an `error` event on the `<youverse-webcam>` element itself, not on `document`. The error is in `event.detail[0]`:

```javascript
document.querySelector('youverse-webcam')
  .addEventListener('error', (event) => console.error(event.detail[0].message));
```

### Camera error event

When the camera cannot be opened or is rejected, the component dispatches a `camera-error` event on the `<youverse-webcam>` element itself. The error (an `Error` or a `string`) is in `event.detail[0]`. It is informative only: the verdict reaches only your server (see [Get the verdict](#get-the-verdict-your-server)).

## Forward the capture (your page)

The request to `/integrity/attest` is made by your **page**, in the browser. It needs no API key: the capture is sealed for Youverse, so the page can neither read nor change it.

When the component dispatches `YV_SELFIE_NEXT_STEP` (or `YV_SELFIE_BLOCKED_ATTEMPT`), post `sealed` unchanged to `/integrity/attest/{sid}`:

```http
POST https://web-sdk.youverse.id/strict/integrity/attest/c2f1a9e4-7b3d-4e0a-8f55-61d2b7c9e013
Content-Type: application/octet-stream

<the sealed bytes>
```

```json
{"seq": 14, "at": 1796400041512, "status": "received"}
```

The sealed capture is up to **10 MB**. The answer is the same receipt whatever the outcome, it is not a verdict. Then tell your server, through your own API and the user's logged-in session, that the capture is done (for example `{"sid": "c2f1a9e4-..."}`). Never send it the `txn`: your server already knows it.

```javascript
const api = 'https://web-sdk.youverse.id/strict/';

async function forward(event) {
  const { sid, sealed } = event.detail;
  await fetch(api + 'integrity/attest/' + encodeURIComponent(sid), {
    method: 'POST', headers: { 'Content-Type': 'application/octet-stream' }, body: sealed,
  });
  // Here, tell your server the capture is done (your own API).
}

document.addEventListener('YV_SELFIE_NEXT_STEP', async (event) => {
  try { await forward(event); } finally {
    document.dispatchEvent(new CustomEvent('YV_SELFIE_RESPONSE_NEXT_STEP'));
  }
});
document.addEventListener('YV_SELFIE_BLOCKED_ATTEMPT', forward);
document.addEventListener('YV_SELFIE_SESSION_ENDED', (event) => {
  document.querySelector('youverse-webcam').remove();
  // event.detail.reason: 'submitted' or 'not_submitted'. Not a verdict.
});
document.addEventListener('YV_SELFIE_CANCEL', () => {
  document.dispatchEvent(new CustomEvent('YV_SELFIE_RESPONSE_CANCEL'));
});
```

## Get the verdict (your server)

Only your **backend service** receives the verdict, with your API key. Look it up by your `txn`, never by a value the page sends:

```http
GET https://web-sdk.youverse.id/strict/result/order-8842-a1
X-Api-Key: <your API key>
```

```json
202 {"status": "pending"}
200 {"status": "done", "token": "eyJ..."}
```

On `202`, ask again after 1 second. Every transaction is done within about 4 minutes of its license being issued, so you can stop asking after that. Results are kept for 1 hour after the license was issued; after that, `/result` answers `404`. The token is a signed JWT (ES256), valid 5 minutes; get the verification key from `GET /public-keys`. Before trusting it, check:

- the header's `typ` is `yv-result+jwt` and `aud` is `youverse-web-result`;
- `txn` is your `txn`, `sub` your `customer_bind` and `jti` your license's `jti`;
- `exp` has not passed; if your page sent you the `sid`, it matches the token's `sid`.

`verdict` is `accept` or `reject`, with no reasons. There is one verdict per `txn`: a reject (a failed capture, a blocked attempt, a session that ran out of time, or a license that was never used) ends the transaction, and a new try starts again with a new license and a new `txn`.

After an `accept`, fetch the selfie (PNG) and store it. It is deleted 60 seconds after the first fetch: until then you can fetch it again if the first answer was lost, after that you get `404`. Check that its SHA-256 equals the token's `image_sha256`.

```http
GET https://web-sdk.youverse.id/strict/result/order-8842-a1/image
X-Api-Key: <your API key>
```

Then tell your page only what it must show (for example `{"outcome": "verified"}` or `{"outcome": "try_again"}`): never the token, the selfie or the `txn`.

For more information please [contact us](mailto:tech@youverse.id).