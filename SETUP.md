# Kabu: go-live checklist

Kabu is a live ride-hailing app: riders name a price, nearby drivers send offers, the rider picks one. It uses Firebase (accounts + live data), OpenStreetMap (maps), and GitHub (free hosting + Android APK).

## 1. Firebase (about 10 minutes)
1. Go to console.firebase.google.com, **Add project**, name it Kabu, turn Analytics off.
2. **Build > Authentication > Get started > Email/Password > Enable > Save.**
3. **Build > Firestore Database > Create database** > Production mode > pick the closest region (europe-west) > Enable.
4. In Firestore open the **Rules** tab, delete everything, paste the whole of `firestore.rules`, press **Publish**. (Without this step nobody can sign in or book. Publish again whenever you replace this file.)
5. **Project settings (gear) > Your apps > Web (</>)** > register an app called Kabu > copy the `firebaseConfig` values.

## 2. GitHub
1. Create a new repository (for example `Kabu`), public.
2. Upload everything from the zip (the folders `app` and `docs`, and the other files). Do not upload the zip itself.
3. Add **.github/workflows/apk.yml**: Add file > Create new file, type the name with the slashes, paste the text of `apk.yml.txt`, commit.
4. Open `docs/config.js`, press the pencil, paste your Firebase values between the quotes, commit.
5. **Settings > Pages > Build and deployment > Deploy from a branch > main, folder /docs > Save.** After about two minutes your app is live at `https://YOURNAME.github.io/REPO/`.
6. In Firebase: **Authentication > Settings > Authorized domains > Add domain** > `YOURNAME.github.io`.

## 3. Android app
The Actions tab builds the APK on its own. Open **Releases**, download `kabu.apk`, install it. The APK just opens your website, so changes to `docs/` reach every phone straight away; you only rebuild the APK if you change the `app/` folder. People can also open the web address in Chrome and use Add to Home screen.

## 4. Become admin and approve drivers
1. Open the app and create your account (this will be the owner account).
2. Firebase console > Firestore > `users` > your document > change `admin` to `true` (boolean) and save. This is done by hand on purpose, so nobody can make themselves admin from the app.
3. Reopen the app. An **Admin** tab appears with:
   - **Overview:** users, drivers online, trips, fares and Kabu fees (today and recent).
   - **Drivers:** approve, reject or suspend applications; see each driver's trips and fees owed.
   - **Users:** search people, suspend or restore any rider or driver.
   - **Trips:** latest 60 trips with status, route and fare.
   - **SOS:** safety alerts with a link to the location; mark them resolved.
   - **Pricing:** change base fare, per km, per minute, minimum fare, ride-type multipliers and the Kabu fee. Apps pick it up the next time they open.
You can make more admins the same way (set `admin` to true on their user document).

## 5. Try it with two phones
Phone A: rider account. Phone B: driver account, tap **Driver**, apply, then approve it from Admin. Driver goes online, rider requests a ride, driver sends an offer, rider accepts. The rider reads out the 4-digit code and the driver types it in to start.

## Before you open to the public
- Check the ride-hailing licensing and insurance rules for your state, and add a privacy policy and terms.
- Drivers must keep the app open and the screen on while online (no background tracking or push notifications yet).
- OpenStreetMap search, routing and tiles are free community services. For many users, switch to a paid provider (Mapbox, Google Maps, LocationIQ).
- Firebase free plan limits: about 50,000 reads and 20,000 writes a day. Upgrade to Blaze (pay as you go) when you grow.
- Payments are cash only. The 10% fee is recorded on each trip (Admin > Trips) and collecting it from drivers is up to you.
