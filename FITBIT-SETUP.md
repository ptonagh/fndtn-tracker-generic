# Fitbit Setup Guide for Users

**Date**: January 18, 2026
**Purpose**: How to connect your Fitbit device to FNDTN Tracker

---

## Overview

Each user needs to register their own Fitbit Developer app to get OAuth credentials. This is free and takes about 5 minutes.

---

## Step 1: Register Fitbit Developer App (5 minutes)

1. Go to **https://dev.fitbit.com/** and log in with your Fitbit account

2. Click **"Register an App"** (or **"Manage"** → **"Register an Application"**)

3. Fill in the registration form:

   ```
   Application Name: FNDTN Tracker
   Description: Personal performance tracking app
   Application Website: http://localhost
   Organization: [Your name]
   Organization Website: http://localhost

   OAuth 2.0 Application Type: Personal ← IMPORTANT!
   Callback URL: file:///Users/[YourUsername]/Desktop/FNDTN%20Tracker/files/callback.html

   Default Access Type: Read Only
   ```

4. Click **"Save"** or **"Register"**

5. You'll see your credentials:
   - **OAuth 2.0 Client ID** (e.g., `23ABCD`)
   - **Client Secret** (long string)

---

## Step 2: Enter Credentials in FNDTN Tracker (1 minute)

1. Open **index-generic.html** in your browser

2. Go to **Settings** (hamburger menu ☰)

3. Scroll down to **"Device OAuth Credentials"** section

4. Paste your **Client ID** in the first field

5. Paste your **Client Secret** in the second field

6. Credentials save automatically when you click away (onBlur)

---

## Step 3: Connect Fitbit (1 minute)

1. In Settings, scroll up to **"Connected Device"** section

2. Click the **Fitbit** card (cyan border with ⌚ icon)

3. You'll be redirected to Fitbit to authorize the app

4. Log in and click **"Allow"**

5. You'll be redirected back with success message

6. Click **"Sync Now"** to test data sync

---

## Important Notes

### Callback URL

The Callback URL depends on where you're running the app:

- **Local file**: `file:///Users/[YourUsername]/Desktop/FNDTN%20Tracker/files/callback.html`
- **GitHub Pages**: `https://ptonagh.github.io/fndtn-tracker-generic/callback.html`

Make sure this matches exactly in your Fitbit Developer settings!

### Application Type

**MUST be "Personal"** - not "Server" or "Client". Personal apps have fewer restrictions and are perfect for individual use.

### Scopes

The app requests these permissions:
- `activity` - Activity and exercise data
- `heartrate` - Heart rate data
- `sleep` - Sleep tracking data
- `profile` - User profile information

All are needed for recovery score calculation.

### Security

Your credentials are stored in localStorage on your device only. They're never sent to any server except:
- Fitbit API (for OAuth)
- Cloudflare Worker proxy (to exchange tokens securely)

---

## Troubleshooting

### "Invalid client_id" Error

**Cause**: Client ID not entered or incorrect

**Fix**:
1. Check Settings → Device OAuth Credentials
2. Verify Client ID is pasted correctly (no extra spaces)
3. Refresh page and try again

### OAuth Redirect Fails

**Cause**: Callback URL mismatch

**Fix**:
1. Go to dev.fitbit.com → Your Apps → Edit App
2. Update Callback URL to match your file location exactly
3. Check for `%20` (spaces) and correct path

### "Unauthorized" After Connecting

**Cause**: Client Secret incorrect or missing

**Fix**:
1. Go to dev.fitbit.com and copy Client Secret again
2. Paste in Settings → Device OAuth Credentials
3. Disconnect and reconnect Fitbit

### Token Expired After 60 Days

**Cause**: Refresh token has a 60-90 day lifespan (Fitbit limitation)

**Fix**:
1. Click **"Disconnect"** button
2. Click **Fitbit** card again to reconnect
3. Gets fresh 60-day token

---

## What Data Syncs?

When you click "Sync Now", the app fetches:

- **Sleep Performance**: Fitbit efficiency % (time asleep / time in bed)
- **HRV**: Daily RMSSD in milliseconds
- **Sleep Debt**: Calculated from 8-hour target minus actual sleep
- **Sleep Duration**: Total sleep time in hours

All data is normalized to work with the app's recovery formula.

---

## Cost

**Fitbit Developer Account**: FREE
**Fitbit API**: FREE for personal use
**Rate Limit**: 150 API calls per hour (more than enough)

Compare to:
- **Whoop**: $30/month subscription required
- **Fitbit**: One-time device cost ($100-400), no subscription

---

## Privacy

- OAuth credentials stored in browser localStorage (your device only)
- No credentials sent to FNDTN servers (there are none!)
- Data fetched directly from Fitbit API to your browser
- Cloudflare Worker is stateless proxy (doesn't store anything)

---

## Support

If you need help:
1. Check browser console for errors (F12)
2. Verify credentials are correct at dev.fitbit.com
3. Try disconnecting and reconnecting
4. Clear localStorage and start fresh:
   ```javascript
   localStorage.removeItem('fitbit-client-id');
   localStorage.removeItem('fitbit-client-secret');
   localStorage.removeItem('fitbit-access-token');
   localStorage.removeItem('fitbit-refresh-token');
   localStorage.removeItem('connected-device');
   location.reload();
   ```

---

**Ready to Connect!** 🎉

Follow the 3 steps above and you'll have Fitbit auto-sync working in under 10 minutes.
