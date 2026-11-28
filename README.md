# Mochi's Number Garden: iOS app project

This folder is a ready-to-build iPhone and iPad app. You can do every step from Windows. The app is built on a cloud Mac (Codemagic) and sent to TestFlight so you can test it on your iPad, then you submit it to the App Store.

**How it earns money:** levels 1–3 of every world are free. One non-consumable in-app purchase, "Unlock everything", opens levels 4–20 everywhere. The purchase sits behind a parental gate, and there is a "Restore purchases" button.

---

## What's in the folder

| Path | What it is |
|---|---|
| `www/` | The game itself (`index.html`, voice audio packs, bundled font). Works fully offline. |
| `ios/` | The Xcode project. App icon and splash screen are already set. |
| `capacitor.config.json` | App ID `com.mysticstechnology.numbergarden`, name on the home screen "Number Garden". |
| `codemagic.yaml` | Cloud build recipe: builds the app and uploads it to TestFlight. |
| `assets/` | Source images for the icon and splash screen. |
| `store/screenshots/` | App Store screenshots: iPad 13" (2752×2064) and iPhone 6.9" (1320×2868). |
| `store/listing.md` | Name, subtitle, description, keywords, review notes and in-app purchase details, ready to paste. |
| `store/privacy-policy.html` | Privacy policy page to upload to your website. |
| `store/iap-review-screenshot.png` | Screenshot of the purchase screen. Apple asks for this when you create the in-app purchase. |

---

## Step 1: Try the app version in your browser (optional, 2 minutes)

The game needs a small local web server, because it loads its audio files.

1. Install Node.js (LTS) from nodejs.org if you don't have it.
2. In this folder, open a terminal and run: `npx serve www`
3. Open the address it prints. Add `#paywall` to the end of the address to test the locked levels, parental gate and purchase screen with a pretend purchase.

In the real app, the pretend purchase is replaced by Apple's App Store. In a normal browser without `#paywall`, everything is unlocked.

## Step 2: Apple Developer Program

1. Enrol at developer.apple.com/programs/enroll. It costs 99 USD a year, charged in local currency.
   - **As Mystics Technology (company):** you need a D-U-N-S number (free, but it can take a few days to arrive) and your website. The store shows "Mystics Technology" as the seller.
   - **As yourself:** this is quicker, and the store shows your own name as the seller.
2. Once you're approved, go to App Store Connect, then **Business**:
   - Accept the **Paid Apps** agreement and add your bank account and tax forms. In-app purchases won't work until you do this.
3. Apply for the **App Store Small Business Program** (developer.apple.com/app-store/small-business-program). It cuts Apple's commission from 30% to 15%.

## Step 3: Register the app with Apple

1. **developer.apple.com → Certificates, IDs & Profiles → Identifiers → +**
   - App IDs → App → Description "Number Garden", Bundle ID (explicit): `com.mysticstechnology.numbergarden`.
   - In-App Purchase is turned on automatically. Save.
2. **App Store Connect → Apps → + → New App**
   - Platform iOS. Name: *Mochi's Number Garden* (if the name is taken, try a variant). Language: English (U.K.). Bundle ID: the one above. SKU: `NUMBERGARDEN01`.
   - Once it's created, open **App Information** and copy the **Apple ID** (a long number). You need it in Step 5.
3. **Create the in-app purchase:** in your app, go to **Monetization → In-App Purchases → +**
   - Type **Non-Consumable**. Product ID **`com.mysticstechnology.numbergarden.unlockall`** must match exactly.
   - Fill in the rest from `store/listing.md`. Upload `store/iap-review-screenshot.png`. Turn on Family Sharing.
   - **Price:** your choice. App Store Connect shows the local price in every country for each price point, and you can change it any time.
4. **App Store Connect API key** (lets Codemagic build and upload for you):
   - **Users and Access → Integrations → App Store Connect API → Team Keys → +**. Name it "Codemagic", role **App Manager**.
   - Download the `.p8` file (you can only download it once). Note the **Issuer ID** and **Key ID**.

## Step 4: Put the project on GitHub (private)

Codemagic builds from a Git repository.

1. Create a free GitHub account if you don't have one, then create a **private** repository, for example `number-garden`.
2. Install Git for Windows. In this folder, run:
   ```
   git init
   git add .
   git commit -m "Number Garden 1.0"
   git branch -M main
   git remote add origin https://github.com/YOUR-NAME/number-garden.git
   git push -u origin main
   ```
   (`node_modules` is left out on purpose. The build installs it.)

## Step 5: Set up Codemagic

1. Sign up at codemagic.io with your GitHub account and add the `number-garden` repository.
2. **Teams → Integrations → Developer Portal → Connect**. Enter the Issuer ID, Key ID and `.p8` file. Name the key exactly **`Number Garden ASC key`** (this name is in `codemagic.yaml`).
3. **Code signing identities:**
   - **iOS certificates → Generate certificate** (type: Apple Distribution) using that key.
   - **iOS provisioning profiles → Fetch profiles**. If nothing appears, create one in the Apple portal: Profiles → + → **App Store Connect** → choose the Number Garden App ID and the certificate Codemagic just generated. Then fetch again.
4. In this folder, open `codemagic.yaml` and replace `0000000000` with the Apple ID number from Step 3.2. Commit and push:
   ```
   git commit -am "Set App Store ID"
   git push
   ```
5. In Codemagic, open the app and choose **Start new build** → workflow **iOS build to TestFlight**.

The build takes about 10–20 minutes. When it finishes, the build appears in App Store Connect under **TestFlight** after Apple processes it, which usually takes another 10–30 minutes.

> If a build step fails, copy the red error lines from the Codemagic log and send them to me. First builds often need one small fix.

## Step 6: Test on your iPad and iPhone

1. Install **TestFlight** from the App Store on your iPad.
2. In App Store Connect → TestFlight → **Internal Testing**, add yourself as a tester. You'll get an invitation to install the app.
3. **Test the purchase without paying:** purchases inside TestFlight builds use Apple's test environment, so you are not charged. In the app, tap Grown-ups → pass the gate → Unlock everything. Check that levels 4–20 open. Then delete and reinstall the app and tap **Restore purchases** to check that the unlock comes back.
   - The in-app purchase must exist in App Store Connect (Step 3.3) for the price to show. If it shows "Unlock everything" with no price, the product isn't set up yet or isn't approved for testing.

## Step 7: Fill in the store page and submit

In App Store Connect, open your app's version **1.0**:

1. **Screenshots:** upload `store/screenshots/iphone-…` to the 6.9" iPhone slot and `store/screenshots/ipad-…` to the 13" iPad slot.
2. **Text:** paste the promotional text, description, keywords and support URL from `store/listing.md`.
3. **Build:** choose the TestFlight build you tested.
4. **In-App Purchases:** add "Unlock Everything" to this version. The first purchase must be submitted together with the app.
5. **App Review Information:** paste the "Notes for App Review" from `store/listing.md`. No sign-in is needed.
6. **App Privacy** (left sidebar): "No, we do not collect data". Privacy Policy URL: upload `store/privacy-policy.html` to your website and paste its address.
7. **Age Rating:** answer None/No throughout, which gives 4+.
8. **Pricing and Availability:** price **Free** (the money comes from the in-app purchase). Choose your countries.
9. **Add for Review → Submit.** Reviews usually take 1–3 days.

**Kids Category note:** the app follows Apple's kids rules (no ads, no analytics, no data collection, parental gate). It is listed under **Education** rather than the Kids Category, because the Kids Category makes you choose a single age band (5 and under, 6–8, or 9–11) and this game covers ages 3–12.

---

## Updating the game later

1. Replace `www/index.html` (and `www/audio/` if the voice changed).
2. Raise the version: in `ios/App/App.xcodeproj/project.pbxproj` change `MARKETING_VERSION = 1.0;` to `1.1` (both places). Codemagic sets the build number by itself.
3. Commit, push, start a Codemagic build, then submit the new version in App Store Connect.

## Technical notes

- Built with Capacitor 8 (Swift Package Manager) and `@capgo/native-purchases`, which talks to Apple's StoreKit directly. No third-party payment service or tracking.
- Purchase state is saved on the device and re-checked with the App Store when the app opens.
- The game makes no network requests of its own. Fonts and audio are bundled.
- Voice: Kokoro TTS (Apache 2.0 licence). Font: Baloo 2 (SIL Open Font Licence). Both allow commercial use.
