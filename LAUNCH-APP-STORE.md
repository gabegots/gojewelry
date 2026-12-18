# GoJewelry: App Store launch from Windows

No Mac needed. Codemagic builds the app on its Macs in the cloud (free plan: 500 build minutes a month; one build takes about 10 minutes).

## 1. Post the privacy page (5 min)
1. Unzip `jewelry-ledger-share.zip`, go to app.netlify.com/drop (make a free account), drag the `share` folder in.
2. Write down your two links:
   - Privacy policy: `https://YOUR-SITE.netlify.app/privacy.html`
   - Terms of use: `https://YOUR-SITE.netlify.app/terms.html`
   - Support: `https://YOUR-SITE.netlify.app`

## 2. Put the project on GitHub (10 min)
1. Make a free account at github.com → **New repository** → name `jewelry-ledger` → **Private** → Create.
2. Click **uploading an existing file**. Unzip `jewelry-ledger-ios.zip`, open the folder, select everything inside it (Ctrl+A) and drag it onto the page. Click **Commit changes**.
   (Make sure `codemagic.yaml` and `package.json` sit at the top level of the repo, not inside another folder.)

## 3. Register the app with Apple (10 min)
1. developer.apple.com → Account → **Certificates, IDs & Profiles** → Identifiers → **+** → App IDs → App.
   Description `GoJewelry`, Bundle ID **Explicit** `com.gojewelry.app` → Register.
   (If it's taken, use e.g. `com.yourshopname.gojewelry` and change it in `capacitor.config.json` and `codemagic.yaml` on GitHub too.)
2. appstoreconnect.apple.com → My Apps → **+ New App** → iOS, name **GoJewelry** (add "P&L" if taken), pick that bundle ID, SKU `gojewelry1`.
3. Make an API key for Codemagic: App Store Connect → **Users and Access → Integrations → App Store Connect API** → **+** → name `Codemagic`, access **App Manager** → Generate.
   Download the `.p8` file (you can only download it once) and copy the **Issuer ID** and **Key ID**.

## 4. Connect Codemagic (15 min)
1. codemagic.io → sign up with GitHub → **Add application** → pick the `jewelry-ledger` repo → choose **codemagic.yaml** setup.
2. **Team settings → Team integrations → Developer Portal → Connect**: name it exactly `AppStoreConnectKey`, paste Issuer ID and Key ID, upload the `.p8`.
3. **Team settings → Code signing identities**:
   - **iOS certificates** → Generate certificate → type **Apple Distribution** → use the `AppStoreConnectKey` key.
   - **iOS provisioning profiles** → **Fetch profiles**. If none shows for `com.gojewelry.app`: on developer.apple.com → Profiles → **+** → **App Store Connect** → pick the app ID and the new certificate → Generate, then Fetch again.
4. Back on the app → **Start new build** → workflow **GoJewelry iOS**. About 10 minutes later the build lands in App Store Connect → TestFlight.

## 5. Test on your iPhone
Install **TestFlight** from the App Store, add yourself as an internal tester in App Store Connect → TestFlight, and open the app. Try: add an item with a photo, sell it, log Save backup.

## 6. Fill in the listing and submit
In App Store Connect → your app → version 1.0:
- **Screenshots:** upload the 4 images from `screenshots.zip` to the 6.9-inch iPhone slot.
- Subtitle, Description, Keywords (below), Support URL, Privacy Policy URL.
- Category **Business**, price Free (or your price), Age rating: all No → 4+.
- **App Privacy:** Data Not Collected.
- **Build:** pick the one Codemagic uploaded.
- Review notes: "All data is stored on the device. No login required. Sample items are included so you can try selling an item, and the daily P&L calendar."
- **Add for Review → Submit.** Apple usually answers in 1–3 days.

## Store text
**Subtitle:** Jewelry inventory and daily profit

**Description:**
GoJewelry is a simple inventory and profit tracker made for jewelers.

- List every piece with a photo, price, what you paid and how many you have
- Tap Sell to record a sale; stock updates automatically
- See your profit or loss for every day on a calendar, plus a running total chart
- Copy your sales into Excel or Google Sheets
- Everything stays on your phone. No account, no ads, no tracking

Terms of Use: https://YOUR-SITE.netlify.app/terms.html

**Keywords:** jewelry,jeweler,inventory,profit,P&L,gold,pawn,shop,sales,tracker

## Protecting yourself (do before launch)
- The app now shows a Terms of Use and disclaimer that users must accept on first open, plus Terms and Privacy links at the bottom of every page.
- In App Store Connect, App Information → License Agreement: keep Apple's **Standard EULA** (it covers you on top of your Terms).
- Put the Terms link at the end of your App Store description (already in the text above).
- Publish under an **LLC** if you can, so your personal assets are separate from the app (needs a free D-U-N-S number for Apple).
- Search "GoJewelry" at tmsearch.uspto.gov before launch to make sure nobody owns the name.
- These steps lower your risk; they don't make you lawsuit-proof. Have a lawyer skim the Terms if you start charging money.

## Updating later
Replace `www/index.html` on GitHub with the new version, then Start new build in Codemagic. In App Store Connect, add a new version (1.1), pick the new build, submit.
