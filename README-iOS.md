# My Gym — Owner Dashboard — iOS Package

## Option 1: Install on ANY iPhone for FREE (No Mac Needed)
1. Upload this folder to **Netlify** (https://app.netlify.com) or **GitHub + Vercel**.
   - Build command: `npm run build`
   - Publish directory: `dist`
2. Open the HTTPS link in **Safari** on the iPhone (not Chrome).
3. Tap the **Share** button (square with arrow up) -> **Add to Home Screen** -> **Add**.
4. It installs as a full-screen iPhone app with its own icon, notch/Dynamic Island safe areas, and Supabase live sync!

## Option 2: Native Xcode / App Store Build (Requires Mac or Codemagic)
```bash
npm install
npm run ios:init
npm run ios:open
```
In Xcode, select your Apple Team under **Signing & Capabilities** and run on a connected iPhone or archive for TestFlight / App Store.
