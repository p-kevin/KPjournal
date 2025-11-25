# Firebase setup for KPjournal

This is a practical guide to get KPjournal talking to your own Firebase project.

The goal is:

- No custom backend code.
- No recurring costs for normal journaling.
- One journal you can open from multiple devices.

---

## 1. Create a Firebase project

1. Go to the Firebase console.
2. Click **Add project**.
3. Pick a name (e.g. `kpjournal-prod`).
4. You don’t need Firestore, Functions, or anything fancy for this.

---

## 2. Enable Email/Password auth

KPjournal uses a single Firebase user (email + password) to talk to the database.

1. In the Firebase console, go to **Build → Authentication**.
2. If it asks, click **Get started**.
3. In the **Sign-in method** tab:
   - Enable **Email/Password**.
   - Save.
4. In the **Users** tab:
   - Click **Add user**.
   - Enter an email and password you’ll use only for KPjournal.
   - Save.

You’ll use this email/password later in the KPjournal login modal.

---

## 3. Set up Realtime Database

KPjournal uses **Realtime Database**, not Firestore.

1. Go to **Build → Realtime Database**.
2. Click **Create database**.
3. Choose **Locked mode** to start.
4. When it’s created, you’ll see a base URL like:

   ```text
   https://your-project-id-default-rtdb.firebaseio.com/
   ```

KPjournal expects a full path to a JSON node, for example:

```text
https://your-project-id-default-rtdb.firebaseio.com/kpjournal/data.json
```

You can choose any path; the app will store a single encrypted blob there.

### Example security rules

For a simple, single-user setup, you can set rules like:

```json
{
  "rules": {
    "kpjournal": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

Adjust the path to match your structure. This means:

- Only authenticated users can read or write under `/kpjournal/`.

---

## 4. Get your Web API key

The app talks to Firebase Auth over REST and needs your **Web API key**.

1. In the Firebase console, click the gear icon next to **Project Overview**.
2. Go to **Project settings**.
3. Under **General → Your apps**, add a **Web app** if you don’t have one yet.
4. In the config snippet, look for:

   ```js
   apiKey: "YOUR_API_KEY_HERE"
   ```

Copy that `apiKey` string. You’ll paste it into the KPjournal login modal.

---

## 5. First run of KPjournal

Once you have:

- The HTML file (KPjournal) hosted somewhere, or just opened locally in your browser.
- Your Firebase project, database URL, API key, and user.

Open the app. You’ll see an auth modal with these sections:

### Firebase Configuration

- **Database URL**  
  Example:

  ```text
  https://your-project-id-default-rtdb.firebaseio.com/kpjournal/data.json
  ```

- **Web API Key (Identity Toolkit)**  
  The `apiKey` from your Firebase web app config.

### Cloud Login

- **Firebase Email**  
  The email of the Firebase user you created.

- **Firebase Password**  
  The password for that user.

### Journal Settings

- **Display Name**  
  How you want your name to show up in the journal UI (e.g. `Kevin`).

- **Master Encryption Password**  
  A strong password that will be used to derive your AES key using PBKDF2.

When you click **Authenticate & Decrypt**:

- If the database path is empty (`null`):
  - The app:
    - Generates a random salt.
    - Derives an AES key from your master password.
    - Encrypts an empty array of posts.
    - Stores `{salt, iv, data}` at your database URL.
- If there’s already data:
  - The app:
    - Reads the existing `salt`.
    - Derives a key from the password you entered.
    - Tries to decrypt the blob:
      - If it works, you’re in.
      - If not, you’ll get an error (e.g. wrong master password).

On success, KPjournal saves to `localStorage`:

- Your database URL (`kp_cloud_url`).
- API key (`kp_api_key`).
- `idToken` + `refreshToken`.
- The AES key as a JWK (`kp_enc_jwk`).
- The last encrypted blob (`kp_offline_cache`).
- Your display name (`kp_username`).

Next time you visit on the **same device + browser**:

- It will auto-refresh tokens if needed.
- Reuse the stored AES key.
- Skip the modal and go straight to your journal (unless something broke or you cleared storage).

---

## 6. Deploying to Vercel

One way to host KPjournal for free is to put it on Vercel.

1. Create a new GitHub repository and add your KPjournal HTML file.
2. Commit and push to GitHub.
3. Go to Vercel and:
   - Click **New Project**.
   - Import your GitHub repo.
4. In the project settings:
   - Framework preset: **Other**.
   - Build command: *(leave empty)*.
   - Output directory: `.` (root).
5. Deploy.

Vercel will serve your HTML as-is.

---

## 7. Deploying to Netlify (alternative)

Netlify is similar:

1. Go to Netlify.
2. Either:
   - Drag-and-drop the folder containing your HTML file, **or**
   - Connect your GitHub repo.
3. No build command needed.
4. Publish directory: the folder where your HTML file lives (often the root).

Once deployed, open your Netlify URL and go through the first-run modal.

---

## 8. Using multiple devices

To use KPjournal on another device (phone → laptop, etc.):

1. Open the same hosted URL on the new device.
2. Go through the auth modal **once**:
   - Use the same:
     - Database URL.
     - API key.
     - Firebase email/password.
     - Master Encryption Password.
3. After that:
   - The new device will also auto-login on future visits.
   - Posts you add from either device will sync through Firebase.

If both devices are online:

- You’ll usually see new posts from the other device after a sync (or a manual refresh).

The only time you risk overwriting is if:

- Both devices are offline.
- Both make changes.
- Then both come back online and sync.

In that edge case, the last one to sync wins.

---

## 9. Updating or redeploying

If you update the HTML file (bug fixes, new UI, etc.):

- Commit the changes to your repo.
- Let Vercel/Netlify redeploy.

As long as:

- You keep the same Firebase URL and master password,
- And don’t wipe your browser’s storage,

the app will continue to:

- Decrypt the same encrypted blob.
- Show your existing journal.

---

That’s all you need to get KPjournal running on your own Firebase project.
