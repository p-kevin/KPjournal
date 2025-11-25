# KPjournal

KPjournal is a **single-file, zero-knowledge journal** I built for myself first.

It lives in one HTML file, talks to Firebase over REST, and encrypts everything **in your browser** with AES‑GCM before it ever hits the network.

What I like about it:

- I log in **once per device**, and after that it just opens.
- It’s **free to run** on the usual Firebase + static hosting free tiers.
- I can use it on my phone and my laptop and everything **syncs through the cloud**.
- I keep **full ownership** of the data and can export/import it whenever I want.

I also used AI as a coding assistant while building this. Every decision and final line of code was reviewed by me.

---

## Highlights (why I use this daily)

### 1. Set it once, then it just opens (convenience)

- The first time you open KPjournal on a device, you enter:
  - Your Firebase API key + DB URL.
  - Your Firebase email/password.
  - Your display name.
  - A strong **Master Encryption Password**.
- After that:
  - The app saves your encrypted key (as a JWK) and refresh token in `localStorage`.
  - On future visits, it **auto-logins** and goes straight to your journal.
  - You do **not** have to keep entering passwords every morning.

You can stay signed in on **multiple devices** at once. There’s no “you’ve been logged out because you logged in somewhere else”.

### 2. Free to run (no setup or recurring costs for normal use)

KPjournal is designed to be cheap (basically free) to run:

- Frontend:
  - A single static HTML file → host it on any free static host like Vercel/Netlify.
- Backend:
  - Firebase Realtime Database + Email/Password auth on the **free tier** is usually enough for a personal journal.
  - Journal text is tiny compared to what Firebase’s free tier allows.

For normal personal use, you should not see recurring costs. If you ever hit Firebase quotas because you journal like crazy, you’ll know about it and can upgrade, but that’s not the default expectation.

### 3. One journal, many devices (cross-device, cloud synced)

- KPjournal is built to be used on:
  - Android (Chrome/Brave, etc.).
  - Desktop browsers like Chrome/Brave.
- I personally run it primarily on my phone and sometimes on my laptop.
- When online:
  - I can post on my phone.
  - Walk to my laptop, refresh, and see the same post a moment later.
- There’s a date-picker calendar in the header:
  - It works best on mobile.
  - The core experience (posting, reading, searching, quoting) works cross-device.

The important part: **it’s not tied to one device**. As long as you point both devices at the same Firebase URL and use the same master password, they see the same encrypted journal.

### 4. End-to-end style encryption (online but still private)

KPjournal combines a normal cloud backend with end-to-end-style encryption:

- **AES‑GCM 256-bit, client-side only**  
  Your journal entries are encrypted inside your browser using AES‑GCM.
- **PBKDF2 (SHA‑256, 300k iterations)**  
  The encryption key is derived from your master password using PBKDF2 with 300,000 iterations.  
  This makes brute-force guessing harder while still keeping startup time reasonable on mobile.

The flow is:

1. You type text in your browser.
2. The app compresses it with `CompressionStream('gzip')`.
3. The compressed data is encrypted with AES‑GCM using your derived key.
4. Only the encrypted blob is written to Firebase.

Firebase never sees:

- Your master password.
- Your encryption key.
- Your plaintext journal.

It only sees an encrypted blob plus some metadata (salt + IV).

So you still get the convenience of **online cloud sync**, but the raw text lives only in your browsers.

### 5. Quote + reply threads for reflection and goals

The UI is inspired by Twitter/X, but used as a personal journal:

- **Reply threads**  
  - Every post can be a reply to another.
  - Thread view shows:
    - Ancestors.
    - The focused post.
    - Replies.
- **Quote posts** (“quote retweets”)  
  - Any post can quote another.
  - You can view “all posts that quoted this post”.

This turns out to be **very useful for journaling**:

- Tracking goals over time (“quoted” updates on the same base post).
- Reflecting on life events.
- Holding yourself accountable.

The quote system is one of my favourite parts of using this as a life log.

### 6. Fast rendering even with a big history

To avoid a laggy feed as your journal grows:

- The app loads the **most recent 100 posts** first.
- A “Load more” button lets you pull in older posts.
- This keeps the DOM small and the UI responsive.

Rendering pipeline for each post:

1. Escape HTML.
2. Highlight search matches with `<mark>`.
3. Apply tiny Markdown:
   - `#` / `##` / `###` / `####` → headings
   - `**bold**`
   - `*italics*`

Long posts are truncated after **30 words** with a “Show more / Show less” toggle that keeps formatting intact.

### 7. No backend maintenance

There is no app server here:

- No Node/Express backend.
- No custom API server.
- No scheduled jobs or worker queues.

You:

- Create your Firebase project once.
- Set up one user and one database path.
- Deploy the static HTML file.

After that, there’s basically nothing to maintain unless you choose to tweak the app or your Firebase rules.

### 8. Manual backup and restore (data ownership)

Even though Firebase stores the main encrypted blob, you’re not locked into it:

- In the hidden admin menu, there are buttons to:
  - **Export** a decrypted JSON backup of your entire journal.
  - **Import** a JSON file and overwrite the current dataset.

This means:

- You can back up your data in a human-readable format (be careful; it’s plaintext).
- You’re not permanently tied to Firebase. You could migrate to another backend later using that JSON if you want.

### 9. Bare-metal Firebase auth (no SDK, full control)

Instead of pulling in the Firebase SDK, KPjournal talks to Firebase directly via REST:

- A small `AuthEngine` module:
  - Calls `accounts:signInWithPassword` to log in your Firebase user.
  - Stores `idToken` (short-lived) and `refreshToken`.
  - Calls `securetoken.googleapis.com` to refresh tokens when they expire.
- This:
  - Keeps the bundle tiny (no SDK).
  - Makes the app easy to understand and audit.
  - Lets anyone point it at **their own** Firebase project via the login modal.

---

## How sync and multi-device login work

- Each device:
  - Stores its own copy of the AES key JWK and refresh token in its local browser storage.
  - Can stay logged in **independently** of other devices.
- All devices talk to:
  - The same Firebase path (your chosen `.../kpjournal/data.json`).
  - The same encrypted blob.

When you add a post:

1. It’s added to `appState.posts`.
2. The whole array is encrypted and written back to Firebase.
3. Other devices:
   - On next sync, download the blob.
   - Decrypt it with the same key.
   - See the updated posts.

**Important edge case:**  
If you make edits **offline on two devices simultaneously** and both later sync:

- There is no smart merge.
- **Last writer wins**: the device that syncs last overwrites the blob.

For normal online usage, this is rare. For a personal journal, I’m okay with it.

---

## Things you can customize

You can keep the app exactly as it is, or tweak it a bit:

- **App name**

  In the `<head>` of the HTML:

  ```html
  <title>KPjournal</title>
  ```

  And in the header:

  ```html
  <div id="app-title">KPjournal</div>
  ```

  Change both to your own app name if you fork it.

- **Accent color / theme**

  In the CSS variables:

  ```css
  :root {
    --bg-color: #000000;
    --accent: #1d9bf0;
    /* ... */
  }
  ```

  Adjust these to taste.

- **Attribution**

  At the top of the HTML there’s a comment:

  ```html
  KPjournal v9.0
  ...
  This file was created by Kevin (w/ AI assistance).
  ```

  If you modify and redistribute, please **keep attribution** and add a line like `“Modified by <your name>”`. The license requires it and it’s also just fair.

All the Firebase details (URL, API key, email, etc.) are entered at runtime in the login modal. You don’t have to hard-code them.

---

## Limitations and trade-offs

These are the main ones I’m aware of and accept.

### 1. You still have to trust your host

If someone compromises your Vercel/Netlify project and serves a **modified HTML file** that:

- Steals your master password.
- Sends your JWK to their server.
- Logs decrypted content.

then the privacy guarantees are gone for that deployment.

This is true for pretty much any browser-based encrypted app. My approach is:

- Use strong passwords on hosting providers.
- Treat the built HTML as something that should not silently change.

### 2. Last-writer-wins sync (no conflict resolution)

As mentioned above:

- All posts live in a single encrypted array.
- There is no CRDT or merge algorithm.
- If two devices edit while offline and both push later:
  - The second to sync overwrites the first.

For my personal journaling use, this is fine. If someone wants a smarter merge, they can build it on top of this.

### 3. Browser support for CompressionStream

The code uses:

```js
new CompressionStream('gzip');
new DecompressionStream('gzip');
```

- Works on Chrome/Edge and other modern Chromium-based browsers.
- Safari / iOS and some older browsers may not support it yet.

Right now I don’t own any Apple devices, so I haven’t optimized for them. If someone needs that, they can add a polyfill or fallback.

### 4. Local device / browser profile is a weak point

Because the app stores:

- The AES key JWK (`kp_enc_jwk`).
- The refresh token.

in `localStorage`, anyone who:

- Has access to your unlocked browser profile, or
- Can run malicious code in that context,

can:

- Use the refresh token to talk to Firebase as you.
- Use the JWK to decrypt your journal.

### 5. No “change master encryption password” flow yet

There’s no built-in UI to change your master encryption password.

To do it properly, the app would need to:

1. Decrypt with the old key.
2. Generate a new salt.
3. Derive a new key from the new password.
4. Re-encrypt and upload.
5. Update the stored JWK.

This is doable, just not implemented yet. If I ever really need it, I’ll add it.

---

## How to run KPjournal (quick start)

High level:

1. Create a Firebase project.
2. Enable Realtime Database + Email/Password auth.
3. Create a single Firebase user for yourself.
4. Deploy KPjournal’s HTML file to Vercel/Netlify (or any static host).
5. Fill in the auth modal on first run.

For detailed, step-by-step instructions, see [`FIREBASE_SETUP.md`](./FIREBASE_SETUP.md).

---

## License

KPjournal is released under the **GNU Affero General Public License v3.0** (AGPL‑3.0).

In short:

- You can use, study, and modify the code.
- You can host your own copy.
- If you distribute or host a modified version for others to use, you must:
  - Keep this license.
  - Keep the original copyright and attribution.
  - Provide the source code (including your changes) to users.

See the [`LICENSE`](./LICENSE) file for the full legal text.
