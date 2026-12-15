# CPass Privacy Policy

Last updated: 2026-12-12

CPass is a password manager made of the CPass Desktop app and the CPass browser extension. This
policy explains what the CPass extension for Chrome handles and where that data goes.

## What the extension handles

- **Login credentials** (usernames, email addresses, passwords and one-time codes) that you save,
  fill or copy with CPass.
- **The address (origin) of the page you are on**, only to find the logins saved for that site and
  to warn you when a page uses HTTP or a look-alike domain.
- **Extension settings** (language, password suggestions, offer to save), kept in Chrome's local
  extension storage. They contain no secrets.
- **A pairing token** that lets the extension talk to CPass Desktop, kept in Chrome's session
  storage for the browser session.

## Where the data goes

- The extension sends data **only to the CPass Desktop app on the same computer**, through
  Chrome Native Messaging. It makes no network requests of its own, has no analytics and loads no
  remote code.
- Your vault is stored and encrypted by CPass Desktop. When you sync, CPass Desktop sends your
  vault to the CPass server you use **end-to-end encrypted**: the server cannot read your
  passwords. The encryption keys come from your Master Password and Secret Key, which never
  leave your devices.
- The extension reads a login form only when you submit it (to offer saving it) or when you ask
  it to fill one. It does not read other page content and does not record your browsing history.

## What we do not do

- We do not sell or transfer your data to third parties.
- We do not use your data for advertising, profiling or creditworthiness.
- We do not use or transfer your data for any purpose other than the password manager features
  described above.

## Your choices

- You can turn off the offer to save logins and password suggestions in the extension's options.
- You can remove the extension at any time from `chrome://extensions`. Removing it deletes its
  settings and pairing token from Chrome; your vault stays in CPass Desktop.
- You can delete your CPass account and vault from CPass Desktop.

## Contact

Questions about this policy: support@seaworthydev.com