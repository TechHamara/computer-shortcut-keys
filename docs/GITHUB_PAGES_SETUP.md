# GitHub Pages, Play Console & `app-ads.txt` Step-by-Step Guide

Is guide me step-by-step bataya gaya hai ki **Privacy Policy**, **Terms & Conditions**, aur **`app-ads.txt`** ko GitHub Pages par free me host karke **Google Play Console** aur **Google AdMob** ke saath kaise verify karein.

---

## Important Note (`app-ads.txt` ke liye!)

> **Zaroori baat:** Google AdMob `app-ads.txt` file ko sirf aapki **Developer Website ke ROOT domain** par check karta hai.
> - ✅ **Sahi URL:** `https://YOUR-USERNAME.github.io/app-ads.txt`
> - ❌ **Galat URL:** `https://YOUR-USERNAME.github.io/shortcut-key/app-ads.txt` (subfolder me AdMob fail ho sakta hai!)
>
> Isliye sabse best aur 100% safe tareeka hai ki aap ek special GitHub repository banayein jiska naam ho: **`YOUR-USERNAME.github.io`**.

---

## Step 1: GitHub Account & Root Repository Banayein

1. [github.com](https://github.com) par login karein (ya free account banayein).
2. Top-right **`+`** icon → **New repository** par click karein.
3. **Repository name** bilkul exact is format me daalein:
   ```text
   YOUR-USERNAME.github.io
   ```
   *(Example: agar aapka GitHub username `techhamara` hai, to repo name hoga `techhamara.github.io`.)*
4. Visibility: **Public** select karein *(GitHub Pages free plan ke liye Public zaroori hai)*.
5. **Create repository** par click karein.

---

## Step 2: `docs/` Ki Files Upload Karein

Aapke project ke `docs/` folder me ye sabhi files already ready hain:
- `index.html`
- `privacy-policy.html`
- `terms-and-conditions.html`
- `styles.css`
- `logo.jpg`
- `app-ads.txt` *(content: `google.com, pub-7699867824767709, DIRECT, f08c47fec0942fa0`)*

### Option A: Browser Se Seedha Upload (Sabse Aasan)
1. Apni nayi `YOUR-USERNAME.github.io` repository open karein.
2. **uploading an existing file** (ya **Add file → Upload files**) par click karein.
3. Apne project ke `docs/` folder ke andar ki **sabhi files** (`index.html`, `privacy-policy.html`, `terms-and-conditions.html`, `styles.css`, `logo.jpg`, `app-ads.txt`) **directly root me** drag & drop karein.
   *(Note: poora `docs/` folder mat daalein — sirf uske andar ki files seedha root me upload karein taaki `app-ads.txt` root URL par mile!)*
4. Neeche **Commit message** likhein: `Add legal pages and app-ads.txt`
5. **Commit changes** button dabayein.

### Option B: Git CLI Se Push (Developers ke liye)
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
cd YOUR-USERNAME.github.io
cp -r "/path/to/shortcut key/docs/." .
git add .
git commit -m "Add Play Console legal pages and app-ads.txt"
git push origin main
```

---

## Step 3: GitHub Pages Enable & Verify Karein

1. Apni repository me **Settings → Pages** par jayein.
2. **Build and deployment → Source**: `Deploy from a branch` select karein.
3. **Branch**: `main` aur folder: **`/ (root)`** select karke **Save** dabayein.
4. 1–2 minute wait karein, phir browser me ye chaaron URLs open karke test karein:
   - `https://YOUR-USERNAME.github.io/`
   - `https://YOUR-USERNAME.github.io/privacy-policy.html`
   - `https://YOUR-USERNAME.github.io/terms-and-conditions.html`
   - `https://YOUR-USERNAME.github.io/app-ads.txt`

Check karein ki `app-ads.txt` open karne par exact yahi single line dikh rahi ho:
```text
google.com, pub-7699867824767709, DIRECT, f08c47fec0942fa0
```

*(Bonus: Agar aap apna alag main app repo jaise `computer-shortcut-keys` bhi bana rahe hain, to wahan GitHub Pages ko `/docs` folder par bhi chala sakte hain — lekin **`app-ads.txt`** hamesha `YOUR-USERNAME.github.io/app-ads.txt` par zaroor rakhein!)*

---

## Step 4: Google Play Console Me Setup Karein

[Google Play Console](https://play.google.com/console) open karein aur apna app select karein: **`Shortcut Key : for Pc Laptop`** (`com.techhamara.computershortcutkey`).

### 4.1 Developer Website Add Karein (`app-ads.txt` verification ke liye zaroori!)
1. Left menu: **Grow users → Store presence → Store settings**.
2. **Store listing contact details → Website** field me apna root URL daalein:
   ```text
   https://YOUR-USERNAME.github.io/
   ```
3. Email address verify karein: `techhamara91@gmail.com`
4. **Save** par click karein.

### 4.2 Privacy Policy URL Add Karein
1. Left menu: **Policy and programmes → App content → Privacy policy**.
2. URL paste karein:
   ```text
   https://YOUR-USERNAME.github.io/privacy-policy.html
   ```
3. **Save** karein.

### 4.3 Ads Declaration Update Karein
1. **App content → Ads** par jayein.
2. Select karein: **"Yes, my app contains ads"** → **Save**.

### 4.4 Advertising ID Declaration Update Karein
1. **App content → Advertising ID** par jayein.
2. Does your app use advertising ID? → **Yes**.
3. Checkboxes select karein:
   - **Advertising or marketing**
   - **Analytics**
   - **Fraud prevention, security, and compliance**
4. **Save** karein.

### 4.5 Data Safety Form Update Karein (Bahut Zaroori!)
Aapki purani live Play Store listing me *"No data collected"* set hai. AdMob add karne ke baad ise update karna **mandatory** hai, warna policy warning/rejection aa sakta hai:

1. **App content → Data safety → Manage** par jayein.
2. **Does your app collect or share any of the required user data types?** → **Yes**
3. **Is all of the user data collected by your app encrypted in transit?** → **Yes**
4. **Data deletion:** Select appropriate option (app me koi user account nahi hai; users local app data Settings/Uninstall se delete kar sakte hain aur AAID Android Settings se reset/delete kar sakte hain).
5. Neeche diye gaye data types select karein (**Collected & Shared** by Google Mobile Ads SDK, *ephemeral = No*, *processed automatically*):
   - **Location → Approximate location** (Advertising/marketing, Fraud prevention)
   - **App activity → App interactions** (Advertising/marketing, Analytics)
   - **App info and performance → Crash logs & Diagnostics** (App functionality, Analytics, Fraud prevention)
   - **Device or other IDs → Device or other IDs** (Advertising/marketing, Analytics, Fraud prevention)
6. **Review → Save / Submit**.

---

## Step 5: Google AdMob Dashboard Setup & Verification

1. [apps.admob.com](https://apps.admob.com) open karein (Publisher ID: `pub-7699867824767709`).
2. **Apps → View all apps** me apne app ko check karein:
   - Ensure App ID `ca-app-pub-7699867824767709~1933032642` **Google Play Store** (`com.techhamara.computershortcutkey`) se linked hai.
   - Ad units check karein:
     - Banner: `ca-app-pub-7699867824767709/9667694613`
     - Interstitial: `ca-app-pub-7699867824767709/9476122923`
     - Native: `ca-app-pub-7699867824767709/6658387890`
3. **`app-ads.txt` tab** par jayein:
   - Play Store me Website save karne ke baad **24 se 48 ghante** ke andar AdMob crawler aapka `https://YOUR-USERNAME.github.io/app-ads.txt` check karke status **Authorized / Verified** (green tick) dikha dega.
   - Agar 24h baad bhi pending dikhe, to **Check for updates** button dabayein.
4. **Privacy & messaging** (Recommended for EEA/UK/US):
   - AdMob → **Privacy & messaging → GDPR (European regulations)** me ek free consent message publish karein (app me **Google UMP SDK** already integrated hai!).
   - **US state regulations** message bhi publish karna accha rehta hai.

---

## Step 6: App Build & Play Store Release

1. Android Studio me project open karke **Gradle Sync** karein.
2. Debug build chalakar test karein:
   - App icon `logo.jpg` aur pink splash screen check karein.
   - Debug build me **Google Test Ads** (Banner, Native, Interstitial) dikhne chahiye — isse aapka AdMob account safe rahega!
   - Airplane mode (Offline) me check karein ki app bina crash hue aur bina blank ad space ke cleanly kaam kare.
3. Unit tests run karein:
   ```bash
   ./gradlew testDebugUnitTest
   ```
4. Signed Release App Bundle (`.aab`) banayein:
   - Android Studio → **Build → Generate Signed App Bundle / APK → Android App Bundle (AAB)**
   - Version: `2.1.0` (`versionCode = 10`)
   - Release build me automatically aapke **real production AdMob unit IDs** use honge!
5. Play Console → **Production → Create new release** me `.aab` upload karke submit karein.

---

## Quick Troubleshooting

| Problem | Solution |
| --- | --- |
| `app-ads.txt` "Not found" in AdMob | Check URL directly in incognito browser (`https://YOUR-USERNAME.github.io/app-ads.txt`), ensure NO extra spaces/folders, and confirm Play Store Website URL matches the exact domain. |
| Release build me ads show nahi ho rahe | Naye linked apps / ad units ko live fill hone me 24–72 hours lag sakte hain. `app-ads.txt` verify hone ke baad fill rate normal ho jata hai. |
| Debug build me "Test Ad" label aa raha hai | Ye bilkul **NORMAL aur SAFE** hai! Real ads sirf signed Release build me aate hain. |
| Play Console Data Safety warning | Step 4.5 ke according AAID, Approximate Location, App Interactions, Diagnostics & Crash Logs declare karein. |
| Custom domain use karna ho | Agar future me apna domain (`techhamara.com`) lein, to `https://techhamara.com/app-ads.txt` par upload karein aur Play Console Website update kar dein. |

---

Support Email: **techhamara91@gmail.com** | Developer: **DK SBR Store**
