# YouTube Uploads

PFR Sentinel can upload your completed [Timelapse](Timelapse) videos straight to YouTube. Once it's set up, you can send the latest timelapse to your channel with a single click.

This feature is Windows-only, like PFR Sentinel itself. The YouTube controls live in the **YouTube Uploads** section of the [Timelapse](Timelapse) tab.

---

## Before You Start

A few things to know before diving in:

- **Use a dedicated Google/YouTube account.** Create a separate account just for observatory uploads — don't use your main Google account or anything holding important personal data. This doesn't get around YouTube's rules; it just limits the fallout if Google ever flags the upload account.
- **Start with `Private` uploads.** Confirm that uploading works at all before switching to `Unlisted` or `Public`.
- **Setup takes about 10 minutes** in the Google Cloud Console. You only do it once.

You'll need:

- A Google account with a YouTube channel already created.
- Access to [Google Cloud Console](https://console.cloud.google.com/).
- PFR Sentinel running on the Windows machine that records timelapses.
- At least one finished `.mp4` timelapse to test with.

---

## Setup Overview

The setup has six steps. The first four happen in Google Cloud Console (a one-time process to get permission for the app to upload on your behalf). The last two happen inside PFR Sentinel.

1. Create a Google Cloud project
2. Enable the YouTube Data API
3. Configure the consent screen
4. Create and download a desktop OAuth client file
5. Connect that file to PFR Sentinel and sign in
6. Run a private test upload

---

## Step 1: Create The Google Cloud Project

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Click the **project selector** at the top of the page.
3. Click **New Project**.
4. Give it a clear name, for example `PFR Sentinel YouTube Uploads`.
5. Click **Create**.
6. Make sure the new project is selected before continuing.

---

## Step 2: Enable The YouTube Data API

1. In Google Cloud Console, open **APIs & Services**.
2. Open **Library**.
3. Search for **YouTube Data API v3**.
4. Click it.
5. Click **Enable**.

This is the API PFR Sentinel uses to upload your videos. If you skip it, uploads fail with an "API not enabled" error.

---

## Step 3: Configure The Consent Screen

This is the screen Google shows when you sign in to authorise the app.

1. In Google Cloud Console, open **APIs & Services**.
2. Open **OAuth consent screen** (sometimes shown as **Google Auth Platform**).
3. For most users, choose **External**.
4. Fill in the app name, support email, and developer contact email.
5. Add this scope:

   ```text
   https://www.googleapis.com/auth/youtube.upload
   ```

6. If the app is left in **Testing** mode, you **must** add your dedicated upload account as a **test user** — look for the **Test users** section and click **Add users**, then enter that account's email address.

> If you don't add the account as a test user, sign-in in Step 5 will fail and Google will refuse to let you authenticate. This is the single most common reason the first authentication doesn't work.

### Testing vs. Production — Important

Google offers two modes, and the choice affects how often you'll have to re-authorise:

| Mode | What to expect |
|------|----------------|
| **Testing** | Easiest to set up for a first upload. **But Google expires test-user authorisations 7 days after you consent.** Unattended uploads will start failing with an "authorization expired" message until you re-authenticate in PFR Sentinel. |
| **In production** | Avoids the 7-day expiry. However, the upload permission is "sensitive", so Google may ask you to verify the app before it looks fully trusted. |

Unverified apps can also show a warning screen during sign-in, may hit lower user caps, and may effectively limit uploads to `Private`. If you want hands-off, week-after-week uploads, plan to move the app to **In production**. For a quick trial, **Testing** is fine — just expect to re-authenticate weekly.

> Google's reference: [support.google.com/cloud/answer/15549945](https://support.google.com/cloud/answer/15549945)

---

## Step 4: Create A Desktop OAuth Client

This produces the JSON file that links PFR Sentinel to your Cloud project.

1. In Google Cloud Console, open **APIs & Services** then **Credentials**.
2. Click **Create Credentials**.
3. Choose **OAuth client ID**.
4. Choose application type **Desktop app**.
5. Name it `PFR Sentinel Desktop`.
6. Click **Create**.
7. Click **Download JSON**.
8. Save the JSON somewhere safe that you won't accidentally delete.

> **Treat this file like a password.** Don't paste its contents into Discord, GitHub issues, screenshots, or logs.

---

## Step 5: Connect PFR Sentinel

1. Open PFR Sentinel.
2. Open the [Timelapse](Timelapse) page.
3. Find the **YouTube Uploads** section and click its header to expand it.
4. Turn on **Enable YouTube uploads**.
5. Click **Browse** next to **OAuth JSON**.
6. Select the desktop-client JSON file you downloaded in Step 4.
7. Leave privacy set to **Private** for the first test.
8. Click **Authenticate**.
9. A browser window opens. Sign in with your dedicated upload account.
10. You will likely see a **"Google hasn't verified this app"** warning screen. This is expected for a personal app that hasn't been through Google's verification — it does not mean anything is wrong. Click **Advanced** (or **Continue**) rather than **Back to safety**, then continue to the app to proceed.
11. Accept the YouTube upload permission.
12. Return to PFR Sentinel and confirm the section shows that authentication completed.

> Authentication only happens when **you** click **Authenticate**. PFR Sentinel will never open a browser or ask for Google approval on its own during an automatic timelapse — if no token exists, it simply skips the upload.

---

## Step 6: Test A Private Upload

1. Make sure at least one completed timelapse `.mp4` exists.
2. In the **YouTube Uploads** section, click **Upload latest video**.
3. Wait for the status text to show the result. On success, it shows a clickable link to the uploaded video.
4. Open **YouTube Studio** for the upload account.
5. Confirm the video is there and set to **Private**.

Once that works, decide whether `Unlisted` or `Public` is right for your channel. If Google keeps forcing uploads to `Private`, that's an account/app-verification issue on Google's side — publish and verify the OAuth app before assuming PFR Sentinel is broken.

---

## Where Files Are Stored

PFR Sentinel keeps two YouTube files under `%LOCALAPPDATA%\PFRSentinel`:

| File | Purpose |
|------|---------|
| `youtube_token.json` | The sign-in token for your upload account. |
| `youtube_upload_state.json` | Tracks upload status so interrupted uploads can resume. |

These are kept separate from your main configuration, and they're written carefully so a power cut is unlikely to corrupt them.

---

## Troubleshooting

Upload and sign-in problems are written to the log with a short reason. Check the in-app [Logs](Logs) page, or `%APPDATA%\PFRSentinel\logs\watchdog.log`, for a line like `YouTube upload failed ...` or `YouTube authentication failed ...`.

| Message | What to do |
|---------|------------|
| **OAuth client JSON was not found.** | Select the downloaded desktop-client JSON again. Make sure it's the *Desktop app* file, not a service-account file. |
| **Authenticate YouTube before uploading.** | Click **Authenticate** and approve access in the browser. |
| Sign-in fails with **"access denied"** or **"app is being tested"**. | Your account isn't on the test-user list. Go back to Step 3 and add that exact email address under **Test users**, then try **Authenticate** again. |
| **YouTube authorization expired.** | Click **Authenticate** again. This is expected every 7 days while the Cloud project is still in **Testing** mode (see Step 3). |
| **YouTube rejected the upload...** | Check that the signed-in account owns or manages the channel, that the channel is allowed to upload, and that the project still has quota. |
| **YouTube Data API v3 has not been used...** | The YouTube Data API isn't enabled for your project. Complete Step 2 for that exact project, wait a few minutes, then retry. |
| **No completed timelapse video was found.** | Record and finish a timelapse first. PFR Sentinel ignores the file that's still being written, so a recording in progress won't be uploaded. |
| Uploads stop after about a week. | Your app is in **Testing** mode. Move it to **In production** (and complete any verification), or re-authenticate each week. |

---

## Quota Notes

YouTube limits how much each Google Cloud project can do per day — by default, 10,000 "units", and every request costs at least one unit even if it fails. Uploads are the expensive part, so PFR Sentinel uses resumable uploads and bounded retries to make the most of your quota. For a typical one-timelapse-per-night setup, you won't get anywhere near the limit.

> Google's quota reference: [developers.google.com/youtube/v3/determine_quota_cost](https://developers.google.com/youtube/v3/determine_quota_cost)

---

## Tips

- Keep the first upload **Private** until you've confirmed the whole chain works end to end.
- If you want reliable, unattended nightly uploads, take the time to move your OAuth app to **In production**. The 7-day re-authentication in Testing mode is the most common surprise.
- The dedicated-account advice is worth following — if anything ever goes wrong with the upload account, you'll be glad it wasn't your main Google account.
