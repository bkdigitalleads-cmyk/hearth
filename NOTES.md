# Hearth change log

Newest first. One entry per commit: date, version/build, what changed and why.

- 2027-01-01: Website only, no app build (app.json still 1.0.8 build 13; branch claude/site-store-link, pull request, merged on Brian's word the same evening). The big button on the front page said "Coming soon to the App Store" and went nowhere; it now says "Download Hearth on the App Store" and opens the app's store page (id 6810864311). Every em dash on the site pages is gone (index.html privacy.html support.html): each one became a comma, a colon, a full stop or a pair of brackets, and the page titles use a bar before the app name. No sentence changed its meaning; the privacy page says exactly what it said.
  - Why: the Jan 1 health check found the site text still carried em dashes (the rule for text other people read is none) and a button that had said Coming soon since before launch.
  - Noticed, not changed: Nothing new.
  - Checked: no em dash or &mdash; left in the changed pages (script count), the page's structured data still parses, tag counts unchanged, the front page rendered at phone width with the new button, npx tsc --noEmit passes. .eas/workflows/deploy.yml does not list these files, so the merge starts no EAS build.
- 2026-12-28: Version 1.0.8 build 13 (from 1.0.7 build 12; branch claude/keyboard-notes-and-name, pull request, NOT merged). One fix from the simulator sweep. The fixes were made and tried in the iPhone simulator on Dec 26 and 27 (scratch copies on Brian's Mac, the patches in ~/AppSim/shots) and are applied here unchanged.
  - Keyboard: on the lesson page the Notes box, and in Settings the name box, were covered by the keyboard. Both ScrollViews now have `automaticallyAdjustKeyboardInsets`; the lesson page's old KeyboardAvoidingView is switched off (`enabled={false}`) so the two do not add up, and the tall Notes box no longer scrolls inside itself, so the page follows the typing. Seen fixed in the simulator with five lines of notes. Nothing typed was ever lost; it could not be seen.
  - app.json: version 1.0.8, ios.buildNumber 13 ("scheme": "hearth" untouched).
  - This build is to be made on Brian's Mac, not in Expo's cloud: `eas build --platform ios --local` with Xcode 26.6, from a fresh clone of this branch, then `eas submit`. When the pull request is merged after that, the merge commit message must carry `[eas skip]`, or the EAS workflow builds the same number a second time and the upload fails.
  - The extra App Store listings for this version are entered in App Store Connect, not here (claude/keyword-review-dec28.md in the project).
  - Noticed, not changed (from the sweep): saving an older lesson clears a running timer; AUDIT.md item 1 (the Face ID lock wipes a lesson being logged) is still open.
  - Checked: npx tsc --noEmit passes with no errors. The repo has no unit tests.

- 2026-11-17: Version 1.0.7 build 12 (from 1.0.6 build 11). Keyword release, no feature or design changes. app.json: version 1.0.7, ios.buildNumber 12 ("scheme": "hearth" kept). store/metadata.md: es-MX keywords are now school,home,teacher,class,schedule,homework,gradebook,kids,learning,report,card,reading,daily,family (100 characters); en-US keywords unchanged; What's New for 1.0.7 is "Small fixes and improvements."; the App Privacy note no longer says "Data Not Collected" and now matches the live label (Purchases, purchase history, not linked to you). Em dashes removed from store/metadata.md. privacy.html already describes RevenueCat receiving purchase history and never says "Data Not Collected", so it is unchanged.
  - Checked: npx tsc --noEmit passes with no errors. The repo has no unit tests and no test that pins the version or build. Keyword string measured at 100 characters with wc -c. npx expo-doctor: 20 of 21 checks pass; the one failure is the existing newArchEnabled schema warning (see below), same as on main. This goes in as a PR; merging it to main touches app.json and starts a paid EAS build and TestFlight upload.
- 2026-11-03: Website only, no app build (app.json still 1.0.6 build 11). Support address on the website changed from the personal Gmail to bkdigitalleads@gmail.com in index.html, privacy.html, support.html. App source, app.json and store/ untouched; the in-app support address changes in the next release.
  - Checked: .eas/workflows/deploy.yml only runs on pushes to main that touch app.json, eas.json, package*.json, App.tsx, index.ts, src/ or assets/, so this commit (website files and NOTES.md only) starts no EAS build or submit. git grep shows no brianwkershner left in the changed files.
- 2026-10-15: Added CLAUDE.md, AUDIT.md (read-only bug check from Cowork) and this log. No app code changed. Live version 1.0.6 build 11.

## Noticed, not changed

- npx expo-doctor flags `newArchEnabled` in app.json as not allowed by the SDK 57 config schema. It was already there in 1.0.6; left alone because removing it is a build config change outside a keyword release.
- privacy.html uses em dashes (`&mdash;`) in five places, including the page title. Left alone because this release does not touch the website.
