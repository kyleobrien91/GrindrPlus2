# 🚀 Huge Update! What's New in GrindrPlus

This version brings a TON of new features, bug fixes, and quality-of-life improvements! Here’s an ADHD-friendly, comprehensive list of everything new that **you** will experience when using the app.

## 🛠️ App & Interface Tweaks

*   **Log Explorer with Filtering:** The Manager now has an advanced Log Explorer. You can easily filter by category to understand exactly what’s going on behind the scenes!
*   **Better Internet Error Handling:** No more random crashes when you lose internet connection. The Home Screen now gracefully handles offline scenarios.
*   **New Permanent Manual Install Banner:** Need to manually install? There's a clear, permanent banner right on the Install screen to guide you.
*   **Settings Screen Improvements:** The settings menu has been completely reworked with tri-state feature flags, making it more robust and easier to manage options. Plus, your settings automatically refresh on resume to pull your latest Android ID!
*   **Version Spoofing Support:** The app now fully supports remote auto-updates for version spoofing (tricking the servers into thinking you’re on the latest official version), keeping the app working longer.
*   **Notifications & Links:** Removed the Telegram channel link from the Notifications screen for a cleaner look. Also fixed a nasty bug that caused notification loops!

## 📸 Media & Profiles

*   **Free Premium Albums:** Premium (pressie) albums are now unlocked! Plus, annoying paywall screens for albums have been completely suppressed.
*   **Unlimited Everything:** Album viewing has been highly upgraded. The app intercepts checks to let you view unlimited albums without restrictions.

## 🌍 Location & Teleporting

*   **Better Coordinate Fetching:** When using the `/tp` command, the app now uses the native Android Geocoder instead of a slow third-party API. Finding locations is much faster and more reliable!
*   **Teleport Refresh Fixes:** Fixed an issue where teleporting wouldn't immediately refresh your presence on the map.
*   **"Incognito" Teleporting:** When you teleport, the app forces a cascade update silently, making your location spoofing smoother.

## 🛡️ Privacy & Bans

*   **Better Android ID Randomization:** The Ban Management module now generates consistent, 16-character UUIDs. Clicking "Generate" on the Manager screen updates the text field instantly!
*   **No Analytics & Forced Updates:** The app automatically disables tracking and forced updates in the background. (This was already a feature, but it's been updated for better reliability!)

## ⚙️ Under The Hood (Geeky Stuff That Makes It Better)

*   **Tri-State Feature Flags:** Feature flags are now smarter. They can handle "On", "Off", and "Default" states instead of just being toggles.
*   **Task Execution Logging:** You can now see exactly what background tasks (like "Always Online") are doing thanks to detailed logs.
*   **Crash Fixes:** Lots of crash fixes, including fixing a bug when trying to load profiles with the wrong number of arguments, and fixing issues with background tasks.
*   **Improved Connection Logic:** All internet requests the Manager makes have been standardized, which means fewer connection errors and better handling if you're behind a proxy!
