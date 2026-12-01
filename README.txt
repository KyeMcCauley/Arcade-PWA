Run Buddy Arcade (PWA)

Free, unlimited arcade. No server, no accounts, everything is saved in the browser.

Deploy to Cloudflare Pages
  Dashboard: Workers & Pages > Create > Pages > Upload assets, drag this whole folder in.
  Command line: npx wrangler pages deploy . --project-name run-buddy-arcade

Koder: open this folder, then use its preview or upload to your host. index.html is at the folder root.

Installing: open the deployed URL on your phone, then Share > Add to Home Screen (iOS) or Install (Android/Chrome).
Updating: change VERSION at the top of sw.js each time you redeploy so phones pick up the new files.

Shortcuts: on Android, long-press the installed icon for Grand Prix / Claw King / Coin Push / Neon Dash. Any game can be opened directly with index.html?game=racer (ids: racer, claw, push, arc, hop, blocks, merge, bricks, exp, pace).

Moving or backing up progress: PROGRESS tab > BACKUP gives a code; RESTORE pastes it back. Needed because the Home Screen app and Safari keep separate saved data on iPhone.
