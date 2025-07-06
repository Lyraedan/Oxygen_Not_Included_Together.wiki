Welcome to the **ONI Multiplayer** Google Drive integration setup page! This guide will help you configure Google Drive so you can upload and share save files with other players.

(Only the host of the session needs to do this)

---

## Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/).  
2. Click **Select project** → **New Project**  
3. Enter a name (e.g. `ONI Multiplayer Saves`)  
4. Click **Create**

---

## Step 2: Enable the Google Drive API

1. Inside the Cloud Console, select your project.  
2. Navigate to: **APIs & Services → Library**

3. Search for **Google Drive API**  
4. Click **Enable**

---

## Step 3: Configure the OAuth Consent Screen

1. Go to:  **APIs & Services → OAuth consent screen**
2. Click **Get started**
3. Fill in:
- **App name**: Oxygen Not Included Multiplayer  
- **User support email**: your email 
- Click: **Next**
- In **Audience**: Select **External**
- Click: **Next**
- Set Contact Information to your email.
- Click: **Next**
- Agree to [Google API Services: User Data Policy.](https://developers.google.com/terms/api-services-user-data-policy)
- Click: **Next**
- Click: **Create**
4. Click on **Audience**
- Go to: **Test users**
- Click "Add users"
- Add your Google account email and hit **Save**
- Ensure your email shows up in "User information"

---

## Step 4: Create OAuth Credentials

1. Go to:  **APIs & Services → Credentials**
2. Click **Create Credentials → OAuth client ID**  
3. Choose **Desktop App**  
4. Name it something like: "ONI Multiplayer Desktop Client"
5. Click **Create**  
6. Click **Download JSON** and save this as: **credentials.json** somewhere you can find it.
  >If you named it something else rename it to **credentials.json**

---

## Step 5: Place credentials.json

Place the downloaded `credentials.json` file in the mod directory.
> The mod directory is the folder to which the mod files are stored

**Optionally:** in the multiplayer settings if you gave your Google Cloud application a unique name you can set it in GoogleDrive section under Host settings
```json
"GoogleDrive": {
    "ApplicationName": "Oxygen Not Included Multiplayer"
  }
```
> The multiplayer_settings.json file is generated in the mod directory when loading the mod for the first time (If it doesn't exist).

If done correctly the game will detect this and automate the setup.

---

## Step 6: Run the Mod and Authorize

1. Launch the mod. (If you already have the game open and the mod loaded, restart the game) 
2. It will automatically open a browser asking you to sign in.
3. Sign in with the Google account you added as a tester and approve Drive permissions.  
4. The mod will then save a token file inside your specified `token` folder.  
5. That’s it — your mod is now ready to upload saves to Google Drive!
6. If everything is done correctly the little cloud icon on the main menu will be green and the "Host Game" button will no longer say "[Setup]"

---

## 🟦 FAQ

1. **What is credentials.json?**  
   → The app’s client ID/secret from your Google Cloud project.

2. **What is token?**  
   → The user’s secure OAuth tokens so you don’t have to sign in every time.

3. **What if I get “Access blocked” or 403 access_denied?**  
   → Make sure you added your Google account to the **Test Users** in the consent screen.

4. **Why do we have to use Google Drive?**  
   → Google Drive is used because otherwise hosts will be limited to a max world size of 10mb. Using Google Drive essentially introduces a middleman between the host and the client to provide the world to users in the session. This completely eradicates the 10mb limit allowing synchronization of worlds of any size.

---

## 🟦 Quick Links

- [Google Cloud Console](https://console.cloud.google.com/)  
- [OAuth Consent Screen](https://console.cloud.google.com/apis/credentials/consent)  
- [API Credentials](https://console.cloud.google.com/apis/credentials)

---